# Phase 9 — Reports

> **Being replaced by feature files.** After the foundation (Phases 0–5) the app is built
> one feature at a time — see [`docs/features/README.md`](../features/README.md), which
> lists which feature takes over which step here. Steps already moved: none yet (→ Features 06, 07).
> Steps not yet moved: build from this file until their feature is written.

**Duration:** 5 evenings · **Week 10** · **8 steps**

Turning a pile of ledger entries into daily, weekly and monthly answers. This is where SQL aggregation becomes a real skill, and where one wrong filter would silently ruin everything.

**Done when:** A ৳3,000 cash withdrawal adds exactly ৳0 to your spending total, proven by a test.

**Implements:** FR-4.1 – FR-4.6, FR-5.3, BR-5, BR-8

**Tools introduced:** GROUP BY aggregation, node-cron, Recharts

---

## 9.1 Write the spend-by-category query

**Why:** The single most important query in the app. Every report uses it.

**Learn this:** BR-5. The filter is `account.type = 'expense'`. It is **not** "money left an account" — that would count every withdrawal, every savings deposit and every card payment as spending. This one line is the difference between a real ledger and a broken one.

**File:** `apps/api/src/repositories/reportRepo.ts`

```ts
export async function spendByCategory(userId: string, range: Range) {
  const rows = await db
    .selectFrom("ledger_entry as e")
    .innerJoin("transaction as t", "t.id", "e.transaction_id")
    .innerJoin("account as a", "a.id", "e.account_id")
    .select([
      "a.id as categoryId",
      "a.name",
      (eb) => eb.fn.sum<string>("e.amount_minor").as("minor"),
    ])
    .where("t.user_id", "=", userId) // BR-7
    .where("a.type", "=", "expense") // BR-5  <- the important line
    .where("t.status", "=", "posted")
    .where("t.occurred_at", ">=", range.from)
    .where("t.occurred_at", "<", range.to)
    .groupBy(["a.id", "a.name"])
    .orderBy("minor", "desc")
    .execute();

  return rows.map((r) => ({ ...r, minor: Number(r.minor) }));
}
```

**Check it works:** Post a withdrawal and an expense on the same day. Only the expense appears in the result

---

## 9.2 Write the income-by-source query

**Why:** Salary, gifts, refunds and freelance income are different things, and the monthly report needs them separated.

**Learn this:** Income entries are stored negative (money comes _from_ the income account). Flip the sign when presenting, so the user sees `+50,000` and not `-50,000`.

```ts
export async function incomeBySource(userId: string, range: Range) {
  const rows = await db
    // ... same joins ...
    .where("a.type", "=", "income")
    .groupBy(["a.id", "a.name"])
    .execute();

  return rows.map((r) => ({ ...r, minor: -Number(r.minor) })); // flip for display
}
```

**Check it works:** A ৳50,000 salary shows as a positive 50,000 in the report

---

## 9.3 Build the three report endpoints

**Why:** Three questions at three time scales. Daily is a nudge, weekly is a trend, monthly is the real picture.

**Learn this:** Reports are read-only and computed on demand. Do not cache them yet — with one user and two years of data, these queries run in milliseconds. Optimise when you can measure a problem.

**File:** `apps/api/src/http/routes/reports.ts`

```ts
reportRoutes.get("/daily", async (req, res) => {
  res.json({ data: await reportService.daily(req.userId, req.query.date) });
});

reportRoutes.get("/weekly", async (req, res) => {
  res.json({ data: await reportService.weekly(req.userId, req.query.weekOf) });
});

reportRoutes.get("/monthly", async (req, res) => {
  res.json({ data: await reportService.monthly(req.userId, req.query.month) });
});
```

The monthly report returns (FR-4.3):

```
currency              rateDate            <- seam S4
incomeBySource        expenseByCategory (with change vs last month)
netSavedMinor         savingsRatePercent
netWorthOpening       netWorthClosing
liquidMinor           savingsMinor
unaccountedMinor      budgets[]
```

> **Seam S4 — every report declares its currency.** See `docs/SEAMS.md`. Today
> `currency` is always `"BDT"` and `rateDate` is always `null`. The UI reads the field
> instead of assuming, which costs ten minutes now and saves a shared-type change
> rippling through every chart, table and test later.

**Check it works:** `income - expense` equals `netWorthClosing - netWorthOpening` for the same period. If not, something is wrong with your queries

---

## 9.4 Respect the user's budget cycle

**Why:** FR-4.4. Most people in Bangladesh budget from salary day, not the 1st. A report on the wrong boundary is a report about nothing.

**Learn this:** BR-8. Timestamps are stored in UTC. The user's timezone decides which day a transaction belongs to. A purchase at 11:58pm on 31 January in Dhaka is 5:58pm UTC on the 31st — but naive UTC handling can put it in February.

**File:** `packages/shared/src/domain/period.ts`

```ts
// budgetMonth(new Date("2026-03-03"), 7, "Asia/Dhaka")
//   -> from 2026-02-07T00:00 Dhaka, to 2026-03-07T00:00 Dhaka  (as UTC Dates)
//
// budgetMonth(new Date("2026-03-07"), 7, "Asia/Dhaka")
//   -> from 2026-03-07, to 2026-04-07
//
// startDay 31 in February clamps to the last day of the month
```

**Check it works:** Tests cover start day 7 on the 3rd, on the 7th, and a 31st start day in February

---

## 9.5 Add the daily rollup job

**Why:** Yearly reports would otherwise scan every entry you have ever made. One row per account per day makes them instant.

**Learn this:** A rollup is a cache you can always rebuild from the source data. Because the ledger is the truth, a wrong rollup is never a disaster — you delete it and recompute.

```bash
pnpm --filter @ledger/api add node-cron
```

**File:** `apps/api/src/jobs/queue.ts`

```ts
export type JobName = "rollup" | "reprocess" | "import" | "email";

/**
 * Seam S2. Today: runs inline. Later (backlog B2): pg-boss.
 * ONLY THIS FILE CHANGES.
 */
export async function enqueue(job: JobName, payload: unknown): Promise<void> {
  await handlers[job](payload);
}

const handlers: Record<JobName, (payload: any) => Promise<void>> = {
  rollup: ({ userId, from, to }) => rollupRange(userId, from, to),
  reprocess: notImplementedYet,
  import: notImplementedYet,
  email: notImplementedYet,
};
```

**File:** `apps/api/src/jobs/rollup.ts`

```ts
import cron from "node-cron";
import { enqueue } from "./queue.js";

// 00:30 every day, Dhaka time
cron.schedule("30 0 * * *", () => enqueue("rollup", { all: true }), {
  timezone: "Asia/Dhaka",
});

export async function rollupRange(userId: string, from: Date, to: Date) {
  // for each account, closing balance per day
  // upsert into daily_account_balance (account_id, date, closing_minor)
}
```

> **Seam S2 — never call a background task directly.** See `docs/SEAMS.md`. Always go
> through `enqueue()`. Twenty minutes now; without it, adding a real queue later means
> finding and changing every call site in code you wrote months ago.

**Check it works:** After the job runs, `daily_account_balance` has one row per account per day, matching the live balance

---

## 9.6 Recompute when a transaction is backdated

**Why:** You will log yesterday's dinner today. Every rollup from that date onward is now wrong.

**Learn this:** The fix is a rule, not a guess: any write whose `occurredAt` is before today triggers a rollup from that date to now. Cheap, and it means the rollup can never quietly drift.

```ts
// in transactionService.create and .reverse:
if (occurredAt < startOfToday(user.timezone)) {
  // seam S2: always enqueue, never call rollupRange directly
  await enqueue("rollup", { userId, from: occurredAt, to: new Date() });
}
```

**Check it works:** Post a transaction dated last week — last week's net worth chart changes immediately

---

## 9.7 Write the test that protects every report

**Why:** FR-4.5. This is the bug that ruins money apps, and it is invisible until you look for it.

**File:** `apps/api/tests/reports.test.ts`

```ts
describe("FR-4.5 transfers are not spending", () => {
  it("a cash withdrawal adds nothing to the monthly spend", async () => {
    const before = (await monthlyReport(user)).expenseByCategory;

    await postTransaction(user, {
      kind: "transfer",
      description: "ATM withdrawal",
      legs: [
        { accountId: cash, amountMinor: 300000 },
        { accountId: bank, amountMinor: -300000 },
      ],
    });

    const after = (await monthlyReport(user)).expenseByCategory;
    expect(totalOf(after)).toBe(totalOf(before));
  });

  it("moving money to savings is not spending either", async () => {
    /* ... */
  });
  it("paying a credit card bill is not spending either", async () => {
    /* ... */
  });
  it("but a cash-out fee IS spending", async () => {
    /* ... */
  });
});
```

**Check it works:** All four pass. Change the query to filter on "money left an account" and watch three of them fail

---

## 9.8 Add the three charts

**Why:** Numbers show the present; a chart shows direction. Three is enough — more would be decoration.

**Learn this:** Money charts have their own rules. Use tabular numbers on axes, start the Y axis at zero for bars but not necessarily for a net worth line, and make sure the colours work in both light and dark.

```bash
pnpm --filter @ledger/web add recharts
```

| Chart           | Shows                        | Why this one                                             |
| --------------- | ---------------------------- | -------------------------------------------------------- |
| Net worth line  | balance over time            | The single number that says whether things are improving |
| Category bar    | this month vs last month     | Shows _what changed_, not just what was spent            |
| Budget progress | spent vs budget per category | Actionable while the month is still running              |

**Check it works:** Every chart reads correctly in both themes, and each label names a value the chart actually reaches
