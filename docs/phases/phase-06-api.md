# Phase 6 — API: Accounts and Transactions

> **Being replaced by feature files.** After the foundation (Phases 0–5) the app is built
> one feature at a time — see [`docs/features/README.md`](../features/README.md), which
> lists which feature takes over which step here. Steps already moved: 6.1, 6.2, 6.10, 6.11 → Feature 01.
> Steps not yet moved: build from this file until their feature is written.

**Duration:** 6 evenings · **Week 6** · **11 steps**

The first real API. Validated input, money written inside one database transaction, and integration tests that run against a real PostgreSQL.

**Done when:** You can create accounts and post a balanced transaction over HTTP, an unbalanced one is rejected with a clear 400, and the whole route set has passing integration tests.

**Implements:** FR-1.2, FR-1.4, FR-1.5, FR-2.1 – FR-2.9, FR-3.1, FR-3.3, FR-5.1

**Tools introduced:** Zod validation middleware, Supertest, Testcontainers

---

## 6.1 Put the shared schemas in packages/shared

**Why:** Backend validates with them and the frontend form reuses the same ones in Phase 8. One definition, no drift.

**Learn this:** `z.infer<typeof schema>` turns a Zod schema into a TypeScript type. You write the rules once and get the type free.

**File:** `packages/shared/src/schemas.ts`

```ts
import { z } from "zod";

export const legSchema = z.object({
  accountId: z.uuid(),
  amountMinor: z.int(),
});

/** FR-2.1 to FR-2.7 */
export const createTransactionSchema = z
  .object({
    occurredAt: z.iso.datetime(),
    description: z.string().min(1).max(200),
    kind: z.enum(["expense", "income", "transfer", "adjustment"]),
    categoryId: z.uuid().nullable().default(null),
    note: z.string().max(500).nullable().default(null),
    legs: z.array(legSchema).min(2),
  })
  .refine((t) => t.legs.reduce((s, l) => s + l.amountMinor, 0) === 0, {
    message: "legs must sum to zero",
    path: ["legs"],
  })
  .refine((t) => new Set(t.legs.map((l) => l.accountId)).size === t.legs.length, {
    message: "an account cannot appear twice",
    path: ["legs"],
  });

/** FR-2.9: labels only. .strict() rejects any attempt to send legs. */
export const patchTransactionSchema = z
  .object({
    description: z.string().min(1).max(200).optional(),
    categoryId: z.uuid().nullable().optional(),
    note: z.string().max(500).nullable().optional(),
  })
  .strict();

export const createAccountSchema = z.object({
  name: z.string().min(1).max(60),
  type: z.enum(["asset", "liability", "income", "expense", "equity"]),
  isSavings: z.boolean().default(false),
});

export type CreateTransaction = z.infer<typeof createTransactionSchema>;
export type PatchTransaction = z.infer<typeof patchTransactionSchema>;
export type CreateAccount = z.infer<typeof createAccountSchema>;
```

**Check it works:** A test passing legs that sum to 500 fails the schema with the message "legs must sum to zero"

**Read:** https://zod.dev/

---

## 6.2 Write one validation middleware for everything

**Why:** Every route validates the same way and fails the same way. No route writes its own checking code.

**Learn this:** Validate at the edge. After this middleware, the rest of your code can trust the data completely — that is what lets services be simple.

**File:** `apps/api/src/middleware/validate.ts`

```ts
import type { RequestHandler } from "express";
import type { ZodType } from "zod";
import { AppError } from "../errors.js";

type Where = "body" | "query" | "params";

export const validate =
  (where: Where, schema: ZodType): RequestHandler =>
  (req, _res, next) => {
    const result = schema.safeParse(req[where]);
    if (!result.success) {
      next(new AppError(400, "validation_failed", "Invalid request", result.error.issues));
      return;
    }
    // @ts-expect-error express types req.query as readonly
    req[where] = result.data;
    next();
  };
```

**Check it works:** Posting `{}` to any validated route returns 400 with a `details` array naming the missing fields

---

## 6.3 Build the account routes

**Why:** Accounts come first because a transaction cannot exist without them.

**Learn this:** A route handler does three things only: read `userId` and validated input, call a service, send the result. No SQL, no business rules.

**File:** `apps/api/src/http/routes/accounts.ts`

```ts
import { Router } from "express";
import { createAccountSchema } from "@ledger/shared";
import { validate } from "../../middleware/validate.js";
import { accountService } from "../../services/accountService.js";

export const accountRoutes = Router();

accountRoutes.get("/", async (req, res) => {
  const data = await accountService.listWithBalances(req.userId);
  res.json({ data });
});

accountRoutes.post("/", validate("body", createAccountSchema), async (req, res) => {
  const data = await accountService.create(req.userId, req.body);
  res.status(201).json({ data });
});

accountRoutes.patch("/:id", async (req, res) => {
  const data = await accountService.update(req.userId, req.params.id, req.body);
  res.json({ data });
});
```

**Check it works:** `POST /accounts` twice with the same name returns 409 (FR-1.5)

---

## 6.4 Post a transaction inside one database transaction

**Why:** The transaction row and all its legs must be written together or not at all. This is the step the whole project exists to get right.

**Learn this:** `db.transaction().execute()` opens `BEGIN`, runs your code, and `COMMIT`s. If anything throws it `ROLLBACK`s. The deferred trigger from step 5.8 fires at COMMIT, so an unbalanced set fails there even if your code somehow let it through.

**File:** `apps/api/src/services/transactionService.ts`

```ts
import { db } from "../db/index.js";
import { AppError } from "../errors.js";
import { buildTransaction, type CreateTransaction } from "@ledger/shared";

export const transactionService = {
  async create(userId: string, input: CreateTransaction) {
    // BR-1: domain check first, so the error message is ours, not Postgres's
    buildTransaction({
      occurredAt: new Date(input.occurredAt),
      description: input.description,
      legs: input.legs.map((l) => ({ accountId: l.accountId, amount: l.amountMinor as never })),
    });

    return db.transaction().execute(async (trx) => {
      const owned = await trx
        .selectFrom("account")
        .select("id")
        .where("user_id", "=", userId)
        .where(
          "id",
          "in",
          input.legs.map((l) => l.accountId),
        )
        .execute();

      if (owned.length !== input.legs.length) {
        throw new AppError(404, "not_found", "Account not found"); // BR-7
      }

      const tx = await trx
        .insertInto("transaction")
        .values({
          user_id: userId,
          occurred_at: new Date(input.occurredAt),
          description: input.description,
          kind: input.kind,
          category_id: input.categoryId,
          note: input.note,
        })
        .returningAll()
        .executeTakeFirstOrThrow();

      await trx
        .insertInto("ledger_entry")
        .values(
          input.legs.map((l) => ({
            transaction_id: tx.id,
            account_id: l.accountId,
            amount_minor: BigInt(l.amountMinor),
          })),
        )
        .execute();

      return tx;
    });
  },
};
```

**Check it works:** Post a lunch expense — two rows in `ledger_entry`, balances move. Post an unbalanced one — 400, and zero rows written

---

## 6.5 List transactions with filters and cursor pagination

**Why:** After a year you will have thousands of rows. Loading them all is not an option.

**Learn this:** Offset pagination (`LIMIT 20 OFFSET 500`) gets slower the deeper you go and can skip or repeat rows when data changes. A cursor says "give me rows after this exact point" — stable and fast.

**File:** `apps/api/src/repositories/transactionRepo.ts`

```ts
export async function list(userId: string, q: ListQuery): Promise<Page<Transaction>> {
  let query = db
    .selectFrom("transaction as t")
    .selectAll("t")
    .where("t.user_id", "=", userId) // BR-7
    .where("t.status", "=", "posted")
    .orderBy("t.occurred_at", "desc")
    .orderBy("t.id", "desc")
    .limit(q.limit + 1);

  if (q.from) query = query.where("t.occurred_at", ">=", q.from);
  if (q.to) query = query.where("t.occurred_at", "<", q.to);
  if (q.categoryId) query = query.where("t.category_id", "=", q.categoryId);
  if (q.cursor) {
    const [at, id] = decodeCursor(q.cursor);
    query = query.where((eb) =>
      eb.or([
        eb("t.occurred_at", "<", at),
        eb.and([eb("t.occurred_at", "=", at), eb("t.id", "<", id)]),
      ]),
    );
  }

  const rows = await query.execute();
  const hasMore = rows.length > q.limit;
  const items = hasMore ? rows.slice(0, q.limit) : rows;

  return {
    items,
    nextCursor: hasMore ? encodeCursor(items.at(-1)!) : null,
  };
}
```

**Check it works:** Seed 50 transactions, page through with `limit=20` — you see 20, 20, 10 with no repeats

**Read:** https://use-the-index-luke.com/no-offset

---

## 6.6 Return a balance, including a past date

**Why:** "What did I have on 1 March" is a real question, and it is free once balances are derived.

**Learn this:** `SUM` over `bigint` returns a string in `pg`, not a number. Convert it explicitly, or your totals become string concatenation.

**File:** `apps/api/src/repositories/accountRepo.ts`

```ts
export async function balance(userId: string, accountId: string, asOf?: Date) {
  const row = await db
    .selectFrom("ledger_entry as e")
    .innerJoin("transaction as t", "t.id", "e.transaction_id")
    .innerJoin("account as a", "a.id", "e.account_id")
    .select((eb) => eb.fn.sum<string>("e.amount_minor").as("total"))
    .where("a.user_id", "=", userId)
    .where("e.account_id", "=", accountId)
    .where("t.status", "=", "posted")
    .$if(!!asOf, (qb) => qb.where("t.occurred_at", "<=", asOf!))
    .executeTakeFirst();

  return Number(row?.total ?? 0); // FR-3.1, FR-3.3
}
```

**Check it works:** Balance as of yesterday excludes a transaction posted today

---

## 6.7 Allow editing labels, never money

**Why:** BR-4. A wrong amount is fixed with a reversal, so history stays true. A wrong category is just a label — edit it freely.

**Learn this:** `.strict()` on the Zod schema is what does the work. Sending `legs` in a PATCH body is rejected rather than silently ignored — silent ignoring is how people lose trust in a system.

**File:** `apps/api/src/http/routes/transactions.ts`

```ts
transactionRoutes.patch("/:id", validate("body", patchTransactionSchema), async (req, res) => {
  const data = await transactionService.patchMeta(req.userId, req.params.id, req.body);
  res.json({ data });
});
```

**Check it works:** `PATCH` with `{ "legs": [...] }` returns 400 `validation_failed`. `PATCH` with a new `categoryId` succeeds and balances do not move

---

## 6.8 Reverse a transaction

**Why:** The only correct way to undo money. The original stays visible, marked reversed, next to its mirror.

**Learn this:** The mirror has the same legs with every amount negated, so the pair sums to zero overall. Both rows stay in the ledger forever — that is the audit trail.

**File:** `apps/api/src/services/transactionService.ts`

```ts
async reverse(userId: string, id: string) {
  return db.transaction().execute(async (trx) => {
    const original = await getOwnedPosted(trx, userId, id);
    if (original.reversed_by_id) {
      throw new AppError(409, "conflict", "Already reversed");
    }

    const mirror = await insertTransaction(trx, userId, {
      occurredAt: new Date(),
      description: `Reversal of: ${original.description}`,
      kind: original.kind,
      legs: original.legs.map((l) => ({ ...l, amount_minor: -l.amount_minor })),
    });

    await trx.updateTable("transaction")
      .set({ status: "reversed", reversed_by_id: mirror.id })
      .where("id", "=", original.id)
      .execute();

    return mirror;
  });
}
```

**Check it works:** Balances return to exactly their previous values, and both rows appear in the list (FR-2.8)

---

## 6.9 Add categories

**Why:** Every expense needs a purpose, and reports group by it.

**Learn this:** Renaming a category must not touch past transactions — they point at an id, not a name. That is why the join is by `category_id` and never by text.

**File:** `apps/api/src/http/routes/categories.ts`

```ts
categoryRoutes.get("/", async (req, res) => {
  res.json({ data: await categoryRepo.list(req.userId) });
});

categoryRoutes.post("/", validate("body", createCategorySchema), async (req, res) => {
  res.status(201).json({ data: await categoryRepo.create(req.userId, req.body) });
});
```

**Check it works:** Rename "Food" to "Eating out" — old transactions show the new name, none are modified (FR-5.1)

---

## 6.10 Make every error come out the same shape

**Why:** The frontend writes one error handler instead of guessing per endpoint.

**Learn this:** Map Zod issues into `details` so the form can highlight the exact field. Everything else collapses into a code the UI can switch on.

**File:** `apps/api/src/middleware/errorHandler.ts`

```ts
// error shape, everywhere, no exceptions:
// { error: { code, message, details? } }
//
// 400 validation_failed   body failed the schema
// 400 unbalanced          BR-1 violated
// 400 amount_immutable    FR-2.9
// 401 unauthenticated
// 404 not_found           missing OR another user's row (BR-7)
// 409 conflict            duplicate name, already reversed
// 429 rate_limited
// 500 internal
```

**Check it works:** Every failing request in Bruno returns a body with `error.code` — none return HTML or a bare string

---

## 6.11 Write integration tests against a real PostgreSQL

**Why:** Mocked database tests would pass while your real SQL is broken. Transactions, constraints and triggers only exist in a real database.

**Learn this:** Testcontainers starts a throwaway PostgreSQL in Docker for the test run and destroys it after. Supertest calls your Express app directly, with no port and no network.

```bash
pnpm --filter @ledger/api add -D supertest @types/supertest @testcontainers/postgresql
```

**File:** `apps/api/tests/setup.ts`

```ts
import { PostgreSqlContainer } from "@testcontainers/postgresql";
import { beforeAll, afterAll } from "vitest";

let container;

beforeAll(async () => {
  container = await new PostgreSqlContainer("postgres:17-alpine").start();
  process.env.DATABASE_URL = container.getConnectionUri();
  await runMigrations();
}, 60_000);

afterAll(async () => {
  await container?.stop();
});
```

**File:** `apps/api/tests/transactions.test.ts`

```ts
import request from "supertest";
import { createApp } from "../src/app.js";

const app = createApp();

describe("FR-2.1 posting an expense", () => {
  it("writes two legs and moves both balances", async () => {
    const res = await request(app)
      .post("/transactions")
      .send({
        occurredAt: "2026-03-01T12:00:00Z",
        description: "Lunch",
        kind: "expense",
        legs: [
          { accountId: food, amountMinor: 25000 },
          { accountId: cash, amountMinor: -25000 },
        ],
      });

    expect(res.status).toBe(201);
    expect(await balanceOf(cash)).toBe(-25000);
  });
});

describe("BR-1 unbalanced legs", () => {
  it("is rejected and writes nothing", async () => {
    const before = await countTransactions();
    const res = await request(app).post("/transactions").send(unbalancedBody);

    expect(res.status).toBe(400);
    expect(res.body.error.code).toBe("validation_failed");
    expect(await countTransactions()).toBe(before);
  });
});
```

**Check it works:** `pnpm --filter @ledger/api test` starts a container, runs every route test, and tears it down

**Read:** https://node.testcontainers.org/modules/postgresql/
