# Phase 4 — Database

**Duration:** 5 evenings · **Week 4** · **10 steps**

PostgreSQL in Docker, migrations under version control, typed SQL with Kysely, and the one decision you must never revisit: how money is stored.

**Done when:** Migrations run on both your local Docker database and a free hosted one, and a deliberate failure inside a transaction rolls back cleanly.

**Tools introduced:** PostgreSQL 17, Docker Compose, node-postgres, Kysely, Neon

---

## 4.1 Run PostgreSQL with Docker Compose

**Why:** One file, one command, a real database. No installers, and you can wipe it clean whenever you want.

**Learn this:** A volume is storage that survives the container being deleted. Without it, `docker compose down` would erase your data every time.

**File:** `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ledger
      POSTGRES_PASSWORD: ledger
      POSTGRES_DB: ledger
    ports:
      - "5432:5432"
    volumes:
      - ledger-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ledger"]
      interval: 5s
      retries: 10

volumes:
  ledger-data:
```

```bash
# --wait: return only once the healthcheck passes. Without it, psql runs while
# PostgreSQL is still starting and fails with "No such file or directory".
docker compose up -d --wait
docker compose exec db psql -U ledger -d ledger -c "select version();"
```

**Check it works:** psql prints the PostgreSQL version

**Read:** https://hub.docker.com/_/postgres

---

## 4.2 Connect with a connection pool

**Why:** Opening a database connection is slow. A pool opens a few and reuses them for every request.

**Learn this:** Too many connections is a real production failure. Keep the pool small (10 is plenty here) — PostgreSQL itself has a hard limit.

```bash
pnpm --filter @ledger/api add pg
pnpm --filter @ledger/api add -D @types/pg
```

**File:** `apps/api/src/db/pool.ts`

```ts
import { Pool } from "pg";
import { config } from "../config.js";

export const pool = new Pool({
  connectionString: config.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});
```

**Check it works:** add this temporary route to `createApp()` in `apps/api/src/app.ts`, above
the 404 handler, with `import { pool } from "./db/pool.js";` at the top:

```ts
app.get("/db-check", async (_req, res) => {
  const { rows } = await pool.query("select 1 as ok");
  res.json(rows);
});
```

With `pnpm --filter @ledger/api dev` running, `curl localhost:4000/db-check` returns
`[{"ok":1}]`. Then delete the route and the import.

**Read:** https://node-postgres.com/features/pooling

---

## 4.3 Add Kysely for typed SQL

**Why:** You write real SQL and still get autocomplete and type errors. An ORM would hide the SQL — bad while you are learning it.

**Learn this:** Kysely is a query builder, not an ORM. `db.selectFrom("account")` maps almost one-to-one onto `SELECT ... FROM account`.

```bash
pnpm --filter @ledger/api add kysely
```

**File:** `apps/api/src/db/index.ts`

```ts
import { Kysely, PostgresDialect } from "kysely";
import { pool } from "./pool.js";
import type { DB } from "./types.js";

export const db = new Kysely<DB>({
  dialect: new PostgresDialect({ pool }),
});
```

`DB` describes your tables to TypeScript. You write it by hand: one interface per table,
one property per column. `Generated<…>` marks a column the database fills in itself (a
default), so inserts may leave it out. It describes the `users` table that step 4.4 creates.

**File:** `apps/api/src/db/types.ts`

```ts
import type { ColumnType, Generated } from "kysely";

/** Read as a Date, written as a Date or an ISO string. */
type Timestamp = ColumnType<Date, Date | string, Date | string>;

export interface UsersTable {
  id: Generated<string>;
  email: string;
  password_hash: string;
  timezone: Generated<string>;
  budget_cycle_start_day: Generated<number>;
  reporting_currency: Generated<string>;
  settings: Generated<Record<string, unknown>>;
  created_at: Generated<Timestamp>;
}

export interface DB {
  users: UsersTable;
}
```

**Check it works:** `pnpm --filter @ledger/api typecheck` passes, and `db.selectFrom("` autocompletes `users`

**Read:** https://kysely.dev/docs/getting-started

---

## 4.4 Set up migrations and write the first one

**Why:** A migration is version control for your database. Every change is a file, applied in order, on every machine.

**Learn this:** Never change a migration that already ran. To fix something, write a new migration. That rule is what makes the history trustworthy.

**File:** `apps/api/migrations/001_users.ts`

```ts
import { Kysely, sql } from "kysely";

// Kysely<unknown>, not Kysely<any>: lint forbids `any`, and a migration needs no table types
export async function up(db: Kysely<unknown>) {
  await db.schema
    .createTable("users")
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("email", "text", (c) => c.notNull().unique())
    .addColumn("password_hash", "text", (c) => c.notNull())
    .addColumn("timezone", "text", (c) => c.notNull().defaultTo("Asia/Dhaka"))
    .addColumn("budget_cycle_start_day", "integer", (c) => c.notNull().defaultTo(1))
    .addColumn("reporting_currency", sql`char(3)`, (c) => c.notNull().defaultTo("BDT"))
    .addColumn("settings", "jsonb", (c) => c.notNull().defaultTo(sql`'{}'::jsonb`))
    .addColumn("created_at", "timestamptz", (c) => c.notNull().defaultTo(sql`now()`))
    .execute();
}

export async function down(db: Kysely<unknown>) {
  await db.schema.dropTable("users").execute();
}
```

**File:** `apps/api/src/db/migrate.ts`

```ts
import { promises as fs } from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import type { Kysely } from "kysely";
import { FileMigrationProvider, Migrator } from "kysely/migration"; // moved here in Kysely 0.29
import type { DB } from "./types.js";

const migrationFolder = fileURLToPath(new URL("../../migrations", import.meta.url));

/** Takes a db instead of reading config, so the tests in Feature 01 can reuse it. */
export async function migrateToLatest(db: Kysely<DB>): Promise<void> {
  const migrator = new Migrator({
    db,
    provider: new FileMigrationProvider({ fs, path, migrationFolder }),
  });
  const { error, results } = await migrator.migrateToLatest();
  for (const r of results ?? []) console.log(`${r.status}: ${r.migrationName}`);
  if (error) throw error;
}
```

**File:** `apps/api/src/db/migrate-cli.ts`

```ts
import { db } from "./index.js";
import { migrateToLatest } from "./migrate.js";

await migrateToLatest(db);
await db.destroy();
```

**File:** `apps/api/package.json` — add to `scripts`

```json
"migrate": "tsx src/db/migrate-cli.ts"
```

```bash
pnpm --filter @ledger/api migrate
```

> **Kysely 0.29:** older guides import `Migrator` from `"kysely"`. That is now a type
> error — it lives in `"kysely/migration"`.

**Check it works:** `\dt` in psql lists `users` and `kysely_migration`

**Read:** https://kysely.dev/docs/migrations

> **Seam S5 — the `settings` column.** See `docs/SEAMS.md`. Preferences go in `settings`
> so you never write a migration for a toggle. Anything that changes _how money is
> calculated_ stays a real typed column — `timezone`, `budget_cycle_start_day` and
> `reporting_currency` are rules, not preferences, so they are columns with constraints.

---

## 4.5 Do a hands-on SQL drill

**Why:** You will read and write SQL for the rest of this project. One hour in psql now saves many hours later.

**Learn this:** Cover these and stop: `CREATE TABLE`, `INSERT`, `SELECT ... WHERE`, `JOIN`, `GROUP BY`, `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CREATE INDEX`.

```sql
-- docker compose exec db psql -U ledger -d ledger
create table demo (id serial primary key, name text not null, amount bigint);
insert into demo (name, amount) values ('a', 100), ('b', 250);
select name, amount from demo where amount > 150;
select sum(amount) from demo;
drop table demo;
```

**Check it works:** You can write those queries without copying them

**Read:** https://www.postgresql.org/docs/current/tutorial.html

---

## 4.6 Fix how money is stored, and write it down

**Why:** Floating point cannot represent 0.1 exactly. Using it for money produces wrong totals that appear months later.

**Learn this:** Store whole numbers of the smallest unit. 250.75 taka becomes `25075` poisha in a `BIGINT`. Convert to a display string only at the very edge of the system.

**File:** `docs/adr/0005-money-representation.md` (the next free number in `docs/adr/`)

```markdown
# ADR 0005: money is stored as BIGINT minor units

## Decision

Every money column is `amount_minor BIGINT` plus `currency CHAR(3)`.
1 BDT = 100 poisha, so 250.75 BDT is stored as 25075.

## Why

- Floats cannot represent decimal fractions exactly.
- JS numbers are safe up to 9,007,199,254,740,991 poisha. Far beyond need.
- A currency column added later would be a painful migration. Add it now.

## Consequence

Formatting happens only in the UI layer. No arithmetic on formatted strings.
```

**Check it works:** The file is committed. Every money column from here on follows it

**Read:** https://0.30000000000000004.com/

---

## 4.7 Build the repository layer

**Why:** All SQL lives in one layer. Services never write queries, so there is exactly one place to check that every query is scoped to a user.

**Learn this:** Every repository method takes `userId` as its first argument. This is the habit that prevents the most common security bug in solo projects: one user reading another user's data.

**File:** `apps/api/src/repositories/userRepo.ts`

```ts
import { db } from "../db/index.js";

export const userRepo = {
  byId(userId: string) {
    return db
      .selectFrom("users")
      .select(["id", "email", "timezone", "budget_cycle_start_day"])
      .where("id", "=", userId)
      .executeTakeFirst();
  },

  byEmail(email: string) {
    return db.selectFrom("users").selectAll().where("email", "=", email).executeTakeFirst();
  },
};
```

**Check it works:** No SQL exists anywhere outside `src/repositories/`

---

## 4.8 Learn transactions by breaking one on purpose

**Why:** A transaction makes several writes happen all together or not at all. Money code cannot work without it.

**Learn this:** ACID in plain words: all-or-nothing, rules always hold, concurrent work does not mix, and committed data survives a crash. Phase 5 depends entirely on this.

**File:** `apps/api/src/db/txDemo.ts`

```ts
import { db } from "./index.js";

// Insert two rows, then throw. Neither row should survive.
await db.transaction().execute(async (trx) => {
  await trx.insertInto("users").values({ email: "a@x.com", password_hash: "x" }).execute();
  await trx.insertInto("users").values({ email: "b@x.com", password_hash: "x" }).execute();
  throw new Error("boom");
});
```

```bash
pnpm --filter @ledger/api exec tsx src/db/txDemo.ts   # prints "Error: boom"
```

**Check it works:** After the error, `select count(*) from users` is unchanged. Remove this file afterwards

**Read:** https://www.postgresql.org/docs/current/tutorial-transactions.html

---

## 4.9 Write a seed script

**Why:** One command gives you a test user with real-looking accounts, so you are never staring at an empty screen.

**Learn this:** Today the seed creates only the dev user — the `account` table does not
exist yet. Step 5.7 creates it and adds the default chart of accounts to this same file.
Copy the printed id: Features 01–03 use it as `DEV_USER_ID`.

**File:** `apps/api/src/db/seed.ts`

```ts
import { db } from "./index.js";

const DEV_EMAIL = "dev@ledger.local";

// "on conflict do nothing": running the seed twice leaves one user, not two
await db
  .insertInto("users")
  .values({ email: DEV_EMAIL, password_hash: "not-a-real-hash" }) // Feature 04 adds real passwords
  .onConflict((oc) => oc.column("email").doNothing())
  .execute();

const user = await db
  .selectFrom("users")
  .select("id")
  .where("email", "=", DEV_EMAIL)
  .executeTakeFirstOrThrow();

console.log(`dev user id: ${user.id}`);
await db.destroy();
```

**File:** `apps/api/package.json` — add to `scripts`

```json
"seed": "tsx src/db/seed.ts"
```

```bash
pnpm --filter @ledger/api seed
```

**Check it works:** Running seed twice prints the same id, and `select count(*) from users` is 1

---

## 4.10 Create a free hosted database and migrate it

**Why:** Your deployed API in Phase 3 needs a real database. Neon's free tier is enough for this whole project.

**Learn this:** Local and hosted databases must run the same migrations. That is exactly why migrations are files in the repo and not manual SQL you typed once.

```bash
# create a project at neon.tech, copy the connection string, then:
fly secrets set DATABASE_URL="postgres://...?sslmode=require"
DATABASE_URL="postgres://..." pnpm --filter @ledger/api migrate
```

**Check it works:** The `users` table exists on Neon and your deployed `/health` still works

**Read:** https://neon.tech/docs/introduction
