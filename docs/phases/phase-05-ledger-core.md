# Phase 5 — Ledger Core

**Duration:** 5 evenings · **Week 5** · **9 steps**

The most important phase. Pure TypeScript, no HTTP, no framework — just the rules of double-entry bookkeeping, fully tested. Then the same rules enforced inside PostgreSQL.

**Done when:** Every money rule has a passing test, and PostgreSQL itself refuses to store a transaction whose entries do not sum to zero.

**Tools introduced:** Vitest, pure TypeScript, Postgres constraint triggers

---

## 5.1 Set up Vitest in the shared package

**Why:** Same test runner as the frontend. One tool, one config style, less to learn.

**Learn this:** The money domain lives in `packages/shared`, not `apps/api`. The browser
needs the same rules later (Phase 18 checks a transaction offline), and code in `apps/api`
can't be imported by the web app. Putting it here from day one means it never moves.
The rule that makes this work: nothing in `domain/` may import Express, Kysely, or any
Node API.

Coverage is measured by a separate package, `@vitest/coverage-v8`. The threshold below is
only checked when you run with `--coverage`.

```bash
pnpm --filter @ledger/shared add -D vitest @vitest/coverage-v8
```

**File:** `packages/shared/package.json` — add to `scripts`

```json
"test": "vitest run"
```

The api already has a `"test": "vitest run"` script from step 3.1, but no Vitest and no
tests until Feature 01. `pnpm test` runs every package's `test` script, so without this it
fails with `vitest: command not found`:

```bash
pnpm --filter @ledger/api add -D vitest
```

**File:** `apps/api/package.json` — change the `test` script (`--passWithNoTests`: having no tests yet counts as a pass)

```json
"test": "vitest run --passWithNoTests"
```

**File:** `packages/shared/vitest.config.ts`

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    include: ["src/**/*.test.ts"],
    coverage: { include: ["src/domain/**"], thresholds: { lines: 100 } },
  },
});
```

**File:** `packages/shared/src/index.ts` — export each domain file as you write it

```ts
export * from "./domain/money.js";
export * from "./domain/accounts.js";
export * from "./domain/ledger.js";
export * from "./domain/balance.js";
export * from "./domain/period.js";
```

Add each line when its file exists, or typecheck fails.

**File:** `.github/workflows/ci.yml` — add a last step to the `check` job, so tests run on every pull request from now on

```yaml
      - run: pnpm test
```

**Check it works:**

- `pnpm --filter @ledger/shared test` runs and stops with `No test files found` — correct,
  5.2 writes the first one. Push the CI change after 5.2, or CI goes red
- `pnpm --filter @ledger/api test` prints `No test files found, exiting with code 0`

**Read:** https://vitest.dev/guide/

---

## 5.2 Write the Money module, tests first

**Why:** Every taka in the system passes through here. Write the tests before the code so the rules are decided before the implementation.

**Learn this:** An amount is never just a number — it is a number _plus the currency it is in_. If `Money` were a bare number, `add(taka, dollars)` would compile and silently produce a wrong answer. That is the worst kind of bug in a money system: no error, no crash, just a number that looks right.

> **Seam S1 — this is the expensive one.** See `docs/SEAMS.md`. Carrying the currency
> costs about an hour now. Retrofitting it later touches every file that handles an
> amount, with silent wrong-math risk live the whole time. Everything stays BDT for
> years — you are not building multi-currency here, you are building a money type that
> cannot lie to you.

**File:** `packages/shared/src/domain/money.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { fromMajor, toMajor, add, negate, format } from "./money.js";

const bdt = (n: number) => fromMajor(n, "BDT");

describe("money", () => {
  it("converts major units to minor", () => {
    expect(bdt(250.75).minor).toBe(25075);
    expect(bdt(0.1).minor).toBe(10);
  });

  it("uses the right number of decimals per currency", () => {
    expect(fromMajor(100, "JPY").minor).toBe(100); // JPY has 0 decimals
    expect(fromMajor(100, "BDT").minor).toBe(10000); // BDT has 2
  });

  it("never loses a poisha across a round trip", () => {
    expect(toMajor(bdt(1234.56))).toBe(1234.56);
  });

  it("adds without float error", () => {
    expect(add(bdt(0.1), bdt(0.2))).toEqual(bdt(0.3));
  });

  it("BR-2: refuses to add different currencies", () => {
    expect(() => add(bdt(100), fromMajor(1, "USD"))).toThrow(/different currencies/);
  });

  it("formats for display", () => {
    expect(format(bdt(250.75))).toContain("250.75");
    expect(format(bdt(-250.75))).toContain("-");
  });

  it("rejects a non-integer minor amount", () => {
    expect(() => negate({ minor: 1.5, currency: "BDT" })).toThrow();
  });

  it("refuses to add nothing", () => {
    expect(() => add()).toThrow(/at least one/);
  });
});
```

**File:** `packages/shared/src/domain/money.ts`

```ts
export type Currency = "BDT" | "USD" | "EUR" | "GBP" | "INR" | "JPY";

/** BR-2: an amount is always minor units PLUS the currency they are in. */
export type Money = {
  readonly minor: number;
  readonly currency: Currency;
};

const DECIMALS: Record<Currency, number> = {
  BDT: 2,
  USD: 2,
  EUR: 2,
  GBP: 2,
  INR: 2,
  JPY: 0,
};

const assertValid = (m: Money): Money => {
  if (!Number.isSafeInteger(m.minor)) throw new Error(`not a minor amount: ${m.minor}`);
  return m;
};

export const fromMajor = (amount: number, currency: Currency): Money =>
  assertValid({ minor: Math.round(amount * 10 ** DECIMALS[currency]), currency });

export const toMajor = (m: Money): number => m.minor / 10 ** DECIMALS[m.currency];

export const negate = (m: Money): Money => assertValid({ ...m, minor: -m.minor });

/** Throws on mixed currencies. This is the whole point. */
export const add = (...xs: Money[]): Money => {
  const currency = xs[0]?.currency;
  if (!currency) throw new Error("add() needs at least one amount");
  if (xs.some((x) => x.currency !== currency)) {
    throw new Error("cannot add different currencies");
  }
  return assertValid({ minor: xs.reduce((a, b) => a + b.minor, 0), currency });
};

export const format = (m: Money, locale = "en-BD"): string =>
  new Intl.NumberFormat(locale, {
    style: "currency",
    currency: m.currency,
    minimumFractionDigits: DECIMALS[m.currency],
  }).format(toMajor(m));
```

**File:** `packages/shared/src/index.ts` — add the first export line from 5.1

```ts
export * from "./domain/money.js";
```

```bash
pnpm --filter @ledger/shared test --coverage
```

**Check it works:** All money tests pass, including the mixed-currency one. The coverage summary shows 100% (Vitest lists only files that are _not_ fully covered)

---

## 5.3 Define account types and the default chart of accounts

**Why:** Five account types cover every money movement that will ever happen in this app. Fixing them now keeps reports simple forever.

**Learn this:** Assets and liabilities are real balances you carry. Income and expense only accumulate within a period — that is why "spent this month" and "how much I have" are different questions.

**File:** `packages/shared/src/domain/accounts.ts`

```ts
export type AccountType = "asset" | "liability" | "income" | "expense" | "equity";

export const DEFAULT_ACCOUNTS: { name: string; type: AccountType; isSavings?: boolean }[] = [
  { name: "Cash in pocket", type: "asset" },
  { name: "bKash", type: "asset" },
  { name: "Nagad", type: "asset" },
  { name: "Bank", type: "asset" },
  { name: "Savings", type: "asset", isSavings: true },
  { name: "Credit card", type: "liability" },
  { name: "Salary", type: "income" },
  { name: "Gift", type: "income" },
  { name: "Food", type: "expense" },
  { name: "Transport", type: "expense" },
  { name: "Medical", type: "expense" },
  { name: "Outing", type: "expense" },
  { name: "Shopping", type: "expense" },
  { name: "Bills", type: "expense" },
  { name: "Unaccounted", type: "expense" },
];
```

**File:** `packages/shared/src/domain/accounts.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { DEFAULT_ACCOUNTS } from "./accounts.js";

describe("FR-1.1", () => {
  it("a new user gets 15 accounts", () => {
    expect(DEFAULT_ACCOUNTS).toHaveLength(15);
  });

  it("FR-1.5: no two default accounts share a name", () => {
    const names = new Set(DEFAULT_ACCOUNTS.map((a) => a.name));
    expect(names.size).toBe(DEFAULT_ACCOUNTS.length);
  });
});
```

**File:** `packages/shared/src/index.ts` — delete the `AccountType` line from step 1.6 if it
is there (it lives in `accounts.ts` now, and one type must have one home), then add:

```ts
export * from "./domain/accounts.js";
```

**Check it works:** `pnpm --filter @ledger/shared test --coverage` still shows 100%, and
`import { DEFAULT_ACCOUNTS } from "@ledger/shared"` resolves inside `apps/api`. The seed
starts using this list in step 5.7, once the `account` table exists

---

## 5.4 Write buildTransaction and its invariant

**Why:** This single function is the heart of the app. If the legs do not sum to zero, money appeared from nowhere, and the function refuses.

**Learn this:** An invariant is a rule that is always true, checked in one place. Withdrawing cash is `Cash +3000, Bank -3000` — a transfer, never an expense. Getting this right is why reports will be correct.

**File:** `packages/shared/src/domain/ledger.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { buildTransaction } from "./ledger.js";
import { fromMajor } from "./money.js";

const leg = (accountId: string, taka: number) => ({
  accountId,
  amount: fromMajor(taka, "BDT"),
});

describe("buildTransaction", () => {
  it("accepts a balanced expense", () => {
    const tx = buildTransaction({
      occurredAt: new Date("2026-03-01T12:00:00Z"),
      description: "Lunch",
      legs: [leg("food", 250), leg("cash", -250)],
    });
    expect(tx.legs).toHaveLength(2);
  });

  it("accepts a three-leg transfer with a fee", () => {
    expect(() =>
      buildTransaction({
        occurredAt: new Date(),
        description: "Cash out",
        legs: [leg("bank", 1000), leg("bkash", -1018.5), leg("fees", 18.5)],
      }),
    ).not.toThrow();
  });

  it("rejects unbalanced legs", () => {
    expect(() =>
      buildTransaction({
        occurredAt: new Date(),
        description: "Bad",
        legs: [leg("food", 250), leg("cash", -200)],
      }),
    ).toThrow(/does not balance/);
  });

  it("rejects fewer than two legs", () => {
    expect(() =>
      buildTransaction({ occurredAt: new Date(), description: "x", legs: [leg("cash", 0)] }),
    ).toThrow(/at least two/);
  });

  it("rejects the same account twice", () => {
    expect(() =>
      buildTransaction({
        occurredAt: new Date(),
        description: "x",
        legs: [leg("cash", 100), leg("cash", -100)],
      }),
    ).toThrow(/same account/);
  });
});
```

**File:** `packages/shared/src/domain/ledger.ts`

```ts
import { add, format, type Money } from "./money.js";

export type Leg = { accountId: string; amount: Money };

export type NewTransaction = {
  occurredAt: Date;
  description: string;
  legs: Leg[];
};

export function buildTransaction(input: NewTransaction): NewTransaction {
  const { legs } = input;

  if (legs.length < 2) throw new Error("a transaction needs at least two legs");

  const ids = new Set(legs.map((l) => l.accountId));
  if (ids.size !== legs.length) throw new Error("a transaction cannot use the same account twice");

  // BR-1, per currency. add() throws if the legs mix currencies, which is
  // correct today and is exactly what multi-currency (B6) will build on.
  const total = add(...legs.map((l) => l.amount));
  if (total.minor !== 0) {
    throw new Error(`transaction does not balance: off by ${format(total)}`);
  }

  return input;
}
```

**Check it works:** All five tests pass. Try to make an unbalanced one pass — you cannot

---

## 5.5 Add balance and net worth calculations

**Why:** A balance is always derived from entries, never stored as an editable number. A stored balance can be wrong; a derived one cannot.

**Learn this:** Liabilities carry a negative balance, meaning you owe that much. So net worth is one plain sum across assets and liabilities.

**File:** `packages/shared/src/domain/balance.ts`

```ts
import { add, negate, fromMajor, type Currency, type Money } from "./money.js";
import type { AccountType } from "./accounts.js";

export type Entry = { accountId: string; accountType: AccountType; amount: Money };

const sum = (entries: Entry[], currency: Currency): Money =>
  entries.length ? add(...entries.map((e) => e.amount)) : fromMajor(0, currency);

export const balanceOf = (accountId: string, entries: Entry[], currency: Currency): Money =>
  sum(
    entries.filter((e) => e.accountId === accountId),
    currency,
  );

export const netWorth = (entries: Entry[], currency: Currency): Money =>
  sum(
    entries.filter((e) => e.accountType === "asset" || e.accountType === "liability"),
    currency,
  );

/** BR-5: only entries on expense accounts. Never "money left an account". */
export const spentIn = (entries: Entry[], currency: Currency): Money =>
  sum(
    entries.filter((e) => e.accountType === "expense"),
    currency,
  );

export const earnedIn = (entries: Entry[], currency: Currency): Money =>
  negate(
    sum(
      entries.filter((e) => e.accountType === "income"),
      currency,
    ),
  );
```

**File:** `packages/shared/src/domain/balance.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { balanceOf, netWorth, spentIn, earnedIn, type Entry } from "./balance.js";
import { fromMajor } from "./money.js";
import type { AccountType } from "./accounts.js";

const entry = (accountId: string, accountType: AccountType, taka: number): Entry => ({
  accountId,
  accountType,
  amount: fromMajor(taka, "BDT"),
});

const salary = [entry("bank", "asset", 80_000), entry("salary", "income", -80_000)];
const withdrawal = [entry("cash", "asset", 3_000), entry("bank", "asset", -3_000)];
const lunch = [entry("food", "expense", 250), entry("cash", "asset", -250)];
const cardPurchase = [entry("shopping", "expense", 500), entry("card", "liability", -500)];
const all = [...salary, ...withdrawal, ...lunch, ...cardPurchase];

describe("balance", () => {
  it("BR-3: a balance is the sum of that account's entries", () => {
    expect(balanceOf("bank", all, "BDT").minor).toBe(7_700_000);
  });

  it("an account with no entries has a zero balance", () => {
    expect(balanceOf("gift", all, "BDT").minor).toBe(0);
  });

  it("FR-2.4: a withdrawal changes neither net worth nor spending", () => {
    expect(netWorth(withdrawal, "BDT").minor).toBe(0);
    expect(spentIn(withdrawal, "BDT").minor).toBe(0);
  });

  it("FR-2.5: a card purchase makes the card balance negative", () => {
    expect(balanceOf("card", all, "BDT").minor).toBe(-50_000);
  });

  it("BR-5: spending counts only expense accounts", () => {
    expect(spentIn(all, "BDT").minor).toBe(75_000);
  });

  it("income is reported as a positive amount", () => {
    expect(earnedIn(all, "BDT").minor).toBe(8_000_000);
  });

  it("net worth is assets plus (negative) liabilities", () => {
    expect(netWorth(all, "BDT").minor).toBe(8_000_000 - 75_000);
  });
});
```

**Check it works:** The FR-2.4 test proves a cash withdrawal leaves net worth unchanged and `spentIn` at zero. Coverage stays at 100%

---

## 5.6 Write the period helpers

**Why:** "This month" is not obvious. You are in Asia/Dhaka (UTC+6), so a purchase at 11:58 pm on 31 December is already 1 January in UTC — but it belongs to December.

**Learn this:** Store every timestamp as UTC (`timestamptz`). Convert to the user's timezone only when deciding which day or month something belongs to. A month is the calendar month, the 1st to the last day (FR-4.4). The `budget_cycle_start_day` column from 4.4 stays at its default, 1. A `Range` includes `from` and stops just before `to`, so a query reads `occurred_at >= from and occurred_at < to`.

**File:** `packages/shared/src/domain/period.ts`

```ts
/** BR-8: a span of time as UTC instants. `from` is included, `to` is not. */
export type Range = { from: Date; to: Date };

/** The calendar date and clock time that `at` shows on a wall clock in `timeZone`. */
const wallClock = (at: Date, timeZone: string) => {
  const parts = new Intl.DateTimeFormat("en-US", {
    timeZone,
    hourCycle: "h23",
    year: "numeric",
    month: "numeric",
    day: "numeric",
    hour: "numeric",
    minute: "numeric",
    second: "numeric",
  }).formatToParts(at);
  const part = (type: Intl.DateTimeFormatPartTypes) =>
    Number(parts.find((p) => p.type === type)?.value);
  return {
    year: part("year"),
    month: part("month"),
    day: part("day"),
    hour: part("hour"),
    minute: part("minute"),
    second: part("second"),
  };
};

/** How far the zone's clock is ahead of UTC at `at`, in milliseconds. Dhaka: 6 hours. */
const offsetMs = (at: Date, timeZone: string): number => {
  const w = wallClock(at, timeZone);
  const wallAsUtc = Date.UTC(w.year, w.month - 1, w.day, w.hour, w.minute, w.second);
  return wallAsUtc - (at.getTime() - at.getUTCMilliseconds());
};

/**
 * 00:00 local time on a calendar day, as a UTC instant. Date.UTC rolls day 0 or day 32
 * into the next or previous month. The offset is read twice because it can change on
 * that day (daylight saving time; not in Dhaka, but in other zones).
 */
const startOfDay = (year: number, month: number, day: number, timeZone: string): Date => {
  const asUtc = Date.UTC(year, month - 1, day);
  const firstGuess = asUtc - offsetMs(new Date(asUtc), timeZone);
  return new Date(asUtc - offsetMs(new Date(firstGuess), timeZone));
};

/** FR-4.4, BR-8: the calendar month containing `on`, 1st to last day, in the user's zone. */
export function budgetMonth(on: Date, timeZone: string): Range {
  const { year, month } = wallClock(on, timeZone);
  return {
    from: startOfDay(year, month, 1, timeZone),
    to: startOfDay(year, month + 1, 1, timeZone),
  };
}

/** FR-4.2: Saturday to Friday, the working week in Bangladesh. */
export function weekRange(on: Date, timeZone: string): Range {
  const { year, month, day } = wallClock(on, timeZone);
  const weekday = new Date(Date.UTC(year, month - 1, day)).getUTCDay(); // 0 Sunday … 6 Saturday
  const saturday = day - ((weekday + 1) % 7);
  return {
    from: startOfDay(year, month, saturday, timeZone),
    to: startOfDay(year, month, saturday + 7, timeZone),
  };
}
```

**File:** `packages/shared/src/domain/period.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { budgetMonth, weekRange } from "./period.js";

const DHAKA = "Asia/Dhaka"; // UTC+6, no daylight saving

describe("FR-4.4", () => {
  it("a purchase at 11:58 pm on 31 December in Dhaka belongs to December", () => {
    const on = new Date("2026-12-31T17:58:00Z"); // 23:58 in Dhaka
    expect(budgetMonth(on, DHAKA)).toEqual({
      from: new Date("2026-11-30T18:00:00Z"), // 1 December, 00:00 in Dhaka
      to: new Date("2026-12-31T18:00:00Z"), // 1 January, 00:00 in Dhaka
    });
  });

  it("00:30 on 1 January in Dhaka belongs to January", () => {
    const on = new Date("2026-12-31T18:30:00Z");
    expect(budgetMonth(on, DHAKA).from).toEqual(new Date("2026-12-31T18:00:00Z"));
  });

  it("February 2028 has 29 days", () => {
    const { from, to } = budgetMonth(new Date("2028-02-15T06:00:00Z"), DHAKA);
    expect((to.getTime() - from.getTime()) / 86_400_000).toBe(29);
  });

  it("follows a daylight-saving change in other zones", () => {
    const { from, to } = budgetMonth(new Date("2026-03-15T12:00:00Z"), "America/New_York");
    expect(from).toEqual(new Date("2026-03-01T05:00:00Z")); // EST, UTC-5
    expect(to).toEqual(new Date("2026-04-01T04:00:00Z")); // EDT, UTC-4
  });
});

describe("FR-4.2", () => {
  const week = {
    from: new Date("2026-12-11T18:00:00Z"), // Saturday 12 December, 00:00 in Dhaka
    to: new Date("2026-12-18T18:00:00Z"), // Saturday 19 December, 00:00 in Dhaka
  };

  it("a week runs Saturday to Friday", () => {
    expect(weekRange(new Date("2026-12-16T06:00:00Z"), DHAKA)).toEqual(week); // Wednesday
  });

  it("Saturday starts the week and Friday 23:59 still ends it", () => {
    expect(weekRange(new Date("2026-12-11T18:00:00Z"), DHAKA)).toEqual(week);
    expect(weekRange(new Date("2026-12-18T17:59:00Z"), DHAKA)).toEqual(week);
  });
});
```

**Check it works:** All period tests pass, including 11:58 pm on 31 December, February in a leap year, and Saturday-to-Friday weeks. Coverage stays at 100%

**Read:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat

---

## 5.7 Write the ledger migration

**Why:** Now the tables. Note that `ledger_entry` has no balance column anywhere — that is the point.

**Learn this:** `ON DELETE CASCADE` on entries means deleting a transaction removes its legs. You will still almost never delete: corrections are reversals.

**File:** `apps/api/migrations/002_ledger.ts`

```ts
import { Kysely, sql } from "kysely";

export async function up(db: Kysely<unknown>) {
  await db.schema
    .createTable("account")
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
    .addColumn("name", "text", (c) => c.notNull())
    .addColumn("type", "text", (c) => c.notNull())
    .addColumn("currency", sql`char(3)`, (c) => c.notNull().defaultTo("BDT"))
    .addColumn("is_savings", "boolean", (c) => c.notNull().defaultTo(false))
    .addColumn("is_archived", "boolean", (c) => c.notNull().defaultTo(false))
    .addUniqueConstraint("account_user_name_uq", ["user_id", "name"])
    .execute();

  await db.schema
    .createTable("transaction")
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
    .addColumn("occurred_at", "timestamptz", (c) => c.notNull())
    .addColumn("description", "text", (c) => c.notNull())
    .addColumn("kind", "text", (c) => c.notNull()) // expense | income | transfer | adjustment
    .addColumn("status", "text", (c) => c.notNull().defaultTo("posted"))
    .addColumn("reversed_by_id", "uuid")
    .addColumn("created_at", "timestamptz", (c) => c.notNull().defaultTo(sql`now()`))
    .execute();

  await db.schema
    .createTable("ledger_entry")
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("transaction_id", "uuid", (c) =>
      c.notNull().references("transaction.id").onDelete("cascade"),
    )
    .addColumn("account_id", "uuid", (c) => c.notNull().references("account.id"))
    .addColumn("amount_minor", "bigint", (c) => c.notNull())
    .addColumn("currency", sql`char(3)`, (c) => c.notNull().defaultTo("BDT"))
    .execute();

  await db.schema
    .createIndex("ledger_entry_account_idx")
    .on("ledger_entry")
    .columns(["account_id", "transaction_id"])
    .execute();
  await db.schema
    .createIndex("transaction_user_time_idx")
    .on("transaction")
    .columns(["user_id", "occurred_at desc"])
    .execute();
}

export async function down(db: Kysely<unknown>) {
  await db.schema.dropTable("ledger_entry").execute();
  await db.schema.dropTable("transaction").execute();
  await db.schema.dropTable("account").execute();
}
```

`down` drops the tables in reverse order: `ledger_entry` points at the other two, so it goes first.

Tell TypeScript about the three new tables. `amount_minor` is read as a `string`: `pg` returns
`BIGINT` as a string, because a JS number cannot hold every `BIGINT` exactly (BR-2).

**File:** `apps/api/src/db/types.ts` (replace the whole file)

```ts
import type { ColumnType, Generated } from "kysely";
import type { AccountType } from "@ledger/shared";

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

export interface AccountTable {
  id: Generated<string>;
  user_id: string;
  name: string;
  type: AccountType;
  currency: Generated<string>;
  is_savings: Generated<boolean>;
  is_archived: Generated<boolean>;
}

export interface TransactionTable {
  id: Generated<string>;
  user_id: string;
  occurred_at: Timestamp;
  description: string;
  kind: "expense" | "income" | "transfer" | "adjustment";
  status: Generated<string>;
  reversed_by_id: string | null;
  created_at: Generated<Timestamp>;
}

export interface LedgerEntryTable {
  id: Generated<string>;
  transaction_id: string;
  account_id: string;
  /** BR-2: pg reads BIGINT as a string. BR-4: never updated, so the update type is `never`. */
  amount_minor: ColumnType<string, number | bigint | string, never>;
  currency: Generated<string>;
}

export interface DB {
  users: UsersTable;
  account: AccountTable;
  transaction: TransactionTable;
  ledger_entry: LedgerEntryTable;
}
```

Now the seed from 4.9 can create the default chart of accounts too.

**File:** `apps/api/src/db/seed.ts` (replace the whole file)

```ts
import { DEFAULT_ACCOUNTS } from "@ledger/shared";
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

await db
  .insertInto("account")
  .values(
    DEFAULT_ACCOUNTS.map((a) => ({
      user_id: user.id,
      name: a.name,
      type: a.type,
      is_savings: a.isSavings ?? false,
    })),
  )
  .onConflict((oc) => oc.columns(["user_id", "name"]).doNothing())
  .execute();

console.log(`dev user id: ${user.id}`);
await db.destroy();
```

```bash
pnpm --filter @ledger/api migrate
pnpm --filter @ledger/api seed
```

**Check it works:** Migration runs clean, `\d ledger_entry` shows no balance column anywhere, and
`select count(*) from account;` is 15 — still 15 after running the seed a second time

---

## 5.8 Enforce the zero-sum rule inside PostgreSQL

**Why:** Your code already checks it. The database checks it too, because a bug, a script, or a future you writing SQL by hand must not be able to break the ledger.

**Learn this:** `DEFERRABLE INITIALLY DEFERRED` means the check runs at COMMIT, not after each row. Without it you could never insert the first leg — a single leg never sums to zero.

**File:** `apps/api/migrations/003_balanced_trigger.ts`

Kysely has no builder for functions or triggers, so the migration runs plain SQL with `sql`.

```ts
import { Kysely, sql } from "kysely";

export async function up(db: Kysely<unknown>) {
  await sql`
    CREATE OR REPLACE FUNCTION check_balanced() RETURNS trigger AS $$
    BEGIN
      IF EXISTS (
        SELECT 1 FROM ledger_entry
        WHERE transaction_id = NEW.transaction_id
        GROUP BY transaction_id, currency
        HAVING SUM(amount_minor) <> 0
      ) THEN
        RAISE EXCEPTION 'unbalanced transaction %', NEW.transaction_id;
      END IF;
      RETURN NULL;
    END $$ LANGUAGE plpgsql
  `.execute(db);

  await sql`
    CREATE CONSTRAINT TRIGGER ledger_balanced
      AFTER INSERT OR UPDATE ON ledger_entry
      DEFERRABLE INITIALLY DEFERRED
      FOR EACH ROW EXECUTE FUNCTION check_balanced()
  `.execute(db);
}

export async function down(db: Kysely<unknown>) {
  await sql`DROP TRIGGER ledger_balanced ON ledger_entry`.execute(db);
  await sql`DROP FUNCTION check_balanced()`.execute(db);
}
```

```bash
pnpm --filter @ledger/api migrate
```

**Check it works:** Migration applies without error

**Read:** https://www.postgresql.org/docs/current/sql-createtrigger.html

---

## 5.9 Prove the database refuses bad data

**Why:** A rule you have not seen fail is a rule you do not know works. Watch PostgreSQL reject it with your own eyes.

```sql
-- docker compose exec db psql -U ledger -d ledger
-- first find the ids to use: the seeded user (4.9) and two of its accounts (5.7)
select id from users;
select id, name from account where name in ('Food', 'Cash in pocket');

begin;
insert into transaction (user_id, occurred_at, description, kind)
  values ('<the user id>', now(), 'broken', 'expense')
  returning id;
-- use that id below, and insert only ONE leg:
insert into ledger_entry (transaction_id, account_id, amount_minor)
  values ('<that id>', '<the Food id>', 25000);
commit;   -- this must fail
```

A failed COMMIT rolls the whole transaction back, so nothing was saved. To see the good
case, run the same `begin` and both inserts again (with the new transaction id), add the
matching leg before `commit`, and it commits:

```sql
insert into ledger_entry (transaction_id, account_id, amount_minor)
  values ('<the new id>', '<the Cash in pocket id>', -25000);
commit;   -- this succeeds
```

**Check it works:** The first COMMIT fails with `ERROR: unbalanced transaction`. The balanced one commits

**Next:** Write this as an automated test in Feature 01 once Testcontainers is set up.
