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

```bash
pnpm --filter @ledger/shared add -D vitest
```

**File:** `packages/shared/package.json` — add to `scripts`

```json
"test": "vitest run"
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

**Check it works:** `pnpm --filter @ledger/shared test` runs and reports zero tests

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

**Check it works:** All money tests pass, including the mixed-currency one. Coverage on `money.ts` is 100%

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

**Check it works:** The seed script from step 4.9 now uses this list:
`import { DEFAULT_ACCOUNTS } from "@ledger/shared"`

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

**Check it works:** A test where you withdraw cash proves net worth did **not** change and `spentIn` is zero

---

## 5.6 Write the period helpers

**Why:** "This month" is not obvious. You are in Asia/Dhaka, and your budget month may start on payday, not the 1st.

**Learn this:** Store every timestamp as UTC (`timestamptz`). Convert to the user's timezone only when deciding which day or month something belongs to.

**File:** `packages/shared/src/domain/period.ts`

```ts
export type Range = { from: Date; to: Date };

/** Budget month containing `on`, starting on `startDay` in the user's zone. */
export function budgetMonth(on: Date, startDay: number, timeZone: string): Range {
  // 1. read the local Y/M/D of `on` in timeZone
  // 2. if local day < startDay, the cycle began in the previous month
  // 3. from = that month's startDay at 00:00 local
  // 4. to   = the next cycle's start (exclusive)
  // return both as UTC Dates
}

export function weekRange(on: Date, timeZone: string): Range {
  // Saturday to Friday: the working week in Bangladesh
}
```

**Check it works:** Tests cover: startDay 7, a date on the 3rd (previous cycle), a date on the 7th (new cycle), and a month-end edge like the 31st

**Read:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat

---

## 5.7 Write the ledger migration

**Why:** Now the tables. Note that `ledger_entry` has no balance column anywhere — that is the point.

**Learn this:** `ON DELETE CASCADE` on entries means deleting a transaction removes its legs. You will still almost never delete: corrections are reversals.

**File:** `apps/api/migrations/002_ledger.ts`

```ts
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
```

**Check it works:** Migration runs clean, and `\d ledger_entry` shows no balance column anywhere

---

## 5.8 Enforce the zero-sum rule inside PostgreSQL

**Why:** Your code already checks it. The database checks it too, because a bug, a script, or a future you writing SQL by hand must not be able to break the ledger.

**Learn this:** `DEFERRABLE INITIALLY DEFERRED` means the check runs at COMMIT, not after each row. Without it you could never insert the first leg — a single leg never sums to zero.

**File:** `apps/api/migrations/003_balanced_trigger.ts`

```sql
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
END $$ LANGUAGE plpgsql;

CREATE CONSTRAINT TRIGGER ledger_balanced
  AFTER INSERT OR UPDATE ON ledger_entry
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION check_balanced();
```

**Check it works:** Migration applies without error

**Read:** https://www.postgresql.org/docs/current/sql-createtrigger.html

---

## 5.9 Prove the database refuses bad data

**Why:** A rule you have not seen fail is a rule you do not know works. Watch PostgreSQL reject it with your own eyes.

```sql
-- docker compose exec db psql -U ledger -d ledger
begin;
insert into transaction (user_id, occurred_at, description, kind)
  values ('<a real user id>', now(), 'broken', 'expense')
  returning id;
-- use that id below, and insert only ONE leg:
insert into ledger_entry (transaction_id, account_id, amount_minor)
  values ('<that id>', '<a real account id>', 25000);
commit;   -- this must fail
```

**Check it works:** COMMIT fails with `ERROR: unbalanced transaction`. Add the matching -25000 leg and it commits

**Next:** Write this as an automated test in Feature 01 once Testcontainers is set up.
