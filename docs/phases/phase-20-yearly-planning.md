# Phase 20 — Yearly Planning, Pots and Bangla

**Duration:** 8 evenings · **Week 22–23** · **13 steps**

The phase that answers the fourth question: will I have enough for Eid, Qurbani and the insurance bill? Every feature here follows D6 — a plan, pot, budget or schedule stores a _target_ or a _template_, never money. Money stays in accounts, so BR-1 to BR-5 keep working without a single change. The app also learns to speak Bangla.

**Done when:** A ৳50,000 bonus is split across two pots in one transaction, the plan screen says how short each pot will be by its due month, rent shows as due and posts once when confirmed twice, and the whole app reads correctly in Bangla.

**Implements:** FR-4.7, FR-4.8, FR-10.2 – FR-10.5, FR-11.1 – FR-11.7, FR-12.1 – FR-12.3, FR-14.5, NFR-9

> **Built as Feature 12** (`docs/features/README.md`), after Feature 11. This phase is its
> source material: write `docs/features/12-*.md` from it, then build from that.
>
> **What earlier features already did.** Sub-categories (FR-5.5) came in Feature 05. Monthly
> and yearly budgets and carry-forward (FR-5.3, 5.6, 5.7) are now the **monthly plan** of
> Feature 06 (FR-13): a budget is an allocation line of kind *spend*, it carries forward every
> month, and it can go below zero (FR-13.8, 13.9). Saving the language to the profile
> (FR-10.1) came in Feature 09. Months are **calendar months** (FR-4.4). Where this phase
> touches the same thing, FR-13 wins. This phase keeps its own scope: pots, the yearly plan,
> schedules and the Bangla pass. FR-12.4 needs recurring detection (17.5), which now comes
> after this phase, so it moves there.

**Tools introduced:** self-referencing foreign keys, row triggers, `unnest … with ordinality`, jsonb merge, natural idempotency keys, @fontsource

---

## 20.1 Add the planning columns and tables

**Why:** Pots, the year start, plan items, goals and schedules all need somewhere to live. One migration adds them all.

**Learn this:** `account.parent_id` points at another row in the **same table** — a self-referencing foreign key. That is all a pot is: an account whose parent is another account. Every new column is nullable or has a default, so the old app version keeps working during a deploy (step 12.6). `plan_item` and `schedule` hold targets and templates; neither has a money balance (D6).

**File:** `apps/api/migrations/NNN_planning.ts` — `NNN` is the next free number in the folder.
Every feature before this one added migrations, and Kysely refuses a file that sorts before one
that already ran.

```ts
import { Kysely, sql } from "kysely";

export async function up(db: Kysely<any>) {
  await db.schema
    .alterTable("account") // FR-11.1: a pot is a child account
    .addColumn("parent_id", "uuid", (c) => c.references("account.id"))
    .execute();

  await db.schema
    .alterTable("users") // FR-11.7: changes how money is grouped, so a real column (S5)
    .addColumn("year_start_month", "integer", (c) =>
      c.notNull().defaultTo(1).check(sql`year_start_month between 1 and 12`),
    )
    .execute();

  await db.schema
    .createTable("plan_item") // FR-11.3
    .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
    .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
    .addColumn("plan_year", "integer", (c) => c.notNull())
    .addColumn("name", "text", (c) => c.notNull())
    .addColumn("category_id", "uuid", (c) => c.notNull().references("category.id"))
    .addColumn("amount_minor", "bigint", (c) => c.notNull().check(sql`amount_minor > 0`))
    .addColumn("due_month", "date", (c) => c.notNull().check(sql`extract(day from due_month) = 1`))
    .addColumn("pot_account_id", "uuid", (c) => c.references("account.id"))
    .execute();

  await db.schema
    .alterTable("transaction")
    .addColumn("schedule_id", "uuid", (c) => c.references("schedule.id"))
    .addColumn("due_on", "date")
    .execute();
  await db.schema
    .alterTable("transaction") // FR-12.3: confirming twice posts once
    .addUniqueConstraint("transaction_schedule_due_uq", ["user_id", "schedule_id", "due_on"])
    .execute();
}
```

The rest of the same file, written the same way:

```
savings_goal  (id, user_id, name, account_id -> account(id) nullable,          FR-11.6
               plan_line_id -> Feature 06's line table, nullable: the fund line
               (FR-13.12) that holds the money, when it is not in a pot,
               target_minor bigint nullable, target_date date nullable,
               months_of_spending int CHECK 1-24 nullable,
               CHECK exactly one of target_minor, months_of_spending is set)
               Created here, not altered: Phase 17.4 now comes after this phase
schedule      (id, user_id, name, frequency CHECK weekly|monthly|yearly,       FR-12.1
               next_due_on date, template jsonb, is_paused boolean default false)
```

No `budget` or `category` changes: Feature 06 replaced budgets with allocation lines (FR-13),
and Feature 05 added `category.parent_id` (FR-5.5).

`next_due_on` is a `date`: a local day with no time and no zone. `template` is a `CreateTransaction` body. Create `schedule` before the `transaction` columns that point at it, and write `down()` in reverse order.

**Check it works:** `\d account` shows `parent_id` with a foreign key to `account(id)`. `update users set year_start_month = 13` fails with a check-constraint error

---

## 20.2 Make the database refuse a bad pot or a deep category

**Why:** FR-11.1 and FR-5.5 say "one level deep". A `CHECK` constraint can only look at one row, but this rule needs to look at the parent row too.

**Learn this:** A **row trigger** is a small function PostgreSQL runs before each insert or update. It can read other rows and refuse the write by raising an error. Same pattern as step 5.8: the service checks first so the user gets a friendly 400; the trigger is the backstop for bugs and hand-written SQL.

**File:** `apps/api/migrations/NNN_planning_triggers.ts` (the next number after 20.1's; run with `` sql`…`.execute(db) ``)

```sql
CREATE FUNCTION check_pot() RETURNS trigger AS $$
BEGIN
  IF NEW.type <> 'asset' AND EXISTS (SELECT 1 FROM account WHERE parent_id = NEW.id) THEN
    RAISE EXCEPTION 'FR-11.1: an account with pots must stay an asset';
  END IF;
  IF NEW.parent_id IS NULL THEN RETURN NEW; END IF;
  IF NEW.type <> 'asset'
     OR NEW.parent_id = NEW.id
     OR EXISTS (SELECT 1 FROM account WHERE parent_id = NEW.id)      -- it has pots itself
     OR NOT EXISTS (SELECT 1 FROM account p
                    WHERE p.id = NEW.parent_id AND p.user_id = NEW.user_id
                      AND p.type = 'asset' AND p.parent_id IS NULL) THEN
    RAISE EXCEPTION 'FR-11.1: a pot is an asset under a top-level asset of the same user';
  END IF;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER account_pot_rule
  BEFORE INSERT OR UPDATE OF parent_id, type ON account
  FOR EACH ROW EXECUTE FUNCTION check_pot();
```

If Feature 05 did not already add one, write `check_category_depth()` the same way for `category` (no type check), raising `'FR-5.5: …'`.

**Check it works:** In psql, each of these fails: a pot of a pot, a pot under another user's bank, a pot under an expense account, an account that is its own parent, changing a bank with pots to `liability`, and a sub-sub-category

**Read:** https://www.postgresql.org/docs/current/plpgsql-trigger.html

---

## 20.3 Write the date helpers: plan year and next due date

**Why:** FR-11.7 and FR-12.1. "This year" depends on the user's start month, and "next month" for rent must be exact.

**Learn this:** A plan year is named after the year it **starts** in: July 2026–June 2027 is plan year 2026. A due date is a **local date** — `"2027-01-05"`, no time, no zone — so the math is plain calendar math. `Date.UTC` is used only as a calendar calculator. Monthly schedules must fall on day 1–28 (the Zod schema in 20.9 enforces it), so "31 January + 1 month" never has to be guessed.

**File:** `packages/shared/src/domain/period.ts` (add to it)

```ts
const ym = (y: number, m: number) => `${y}-${String(m).padStart(2, "0")}`;

/** FR-11.7: the 12 months of a plan year. planYearMonths(2026, 7) -> "2026-07" … "2027-06" */
export function planYearMonths(planYear: number, startMonth: number): string[] {
  return Array.from({ length: 12 }, (_, i) => {
    const m = startMonth - 1 + i;
    return ym(planYear + Math.floor(m / 12), (m % 12) + 1);
  });
}

/** FR-11.7: planYearOf("2027-03", 7) -> 2026 */
export function planYearOf(month: string, startMonth: number): number {
  const [y, m] = month.split("-").map(Number);
  return m >= startMonth ? y : y - 1;
}
```

**File:** `packages/shared/src/domain/schedule.ts`

```ts
export type Frequency = "weekly" | "monthly" | "yearly"; // FR-12.1

/** FR-12.1, FR-12.3: the due date after `current`. Monthly days are 1–28 by schema. */
export function nextDueOn(current: string, frequency: Frequency): string {
  const [y, m, d] = current.split("-").map(Number);
  const next = new Date(Date.UTC(y, m - 1, d));
  if (frequency === "weekly") next.setUTCDate(d + 7);
  if (frequency === "monthly") next.setUTCMonth(m);
  if (frequency === "yearly") next.setUTCFullYear(y + 1);
  return next.toISOString().slice(0, 10);
}
```

Each of the 12 months then becomes a UTC `Range`: the **calendar** month in the user's timezone (FR-4.4) — `budgetMonth(<any date in that month>, timeZone)` from step 5.6 — so each month here matches the monthly report exactly (BR-8).

**Check it works:** Tests pass for: July start gives `2026-07 … 2027-06`; January start gives one calendar year; `planYearOf("2026-06", 7)` is 2025; `nextDueOn("2026-12-28", "weekly")` is `2027-01-04`; `nextDueOn("2026-12-05", "monthly")` is `2027-01-05`

---

## 20.4 Write the money helpers: Bangla input, forecast, emergency fund

**Why:** Three small calculations the whole phase depends on. Pure functions in `packages/shared`, so the browser runs them offline too (Phase 18), and coverage stays at 100%.

**Learn this:**

- **Bangla digits (FR-10.3).** ০–৯ are just different characters for 0–9. Swap them, then parse the whole and fractional parts as **integers**. `parseFloat("0.1") * 100` is a float bug waiting to happen (BR-2); `"0" * 100 + "10"` is not.
- **Carry-forward is not here.** Feature 06 computes it for every allocation line (FR-13.8), and an overspend carries as a minus (FR-13.9). Do not add a second version.
- **Forecast (FR-11.5)** is balance plus the recent monthly saving rate times the months left. Simple on purpose — it is a nudge, not a promise.

**File:** `packages/shared/src/domain/amount.ts`

```ts
const BANGLA_DIGITS = "০১২৩৪৫৬৭৮৯";

/** FR-10.3, BR-2: "৫০০" -> 50000, "১,০০,০০০.৫" -> 10000050. null if not an amount. */
export function parseAmount(input: string): number | null {
  const latin = input
    .replace(/[০-৯]/g, (d) => String(BANGLA_DIGITS.indexOf(d)))
    .replace(/[\s,৳]/g, "");
  const m = /^(\d+)(?:\.(\d{1,2}))?$/.exec(latin);
  if (!m) return null;
  const minor = Number(m[1]) * 100 + Number((m[2] ?? "").padEnd(2, "0"));
  return Number.isSafeInteger(minor) ? minor : null;
}
```

**File:** `packages/shared/src/domain/yearlyPlan.ts` — not `plan.ts`: that name belongs to Feature 06's monthly plan

```ts
/** monthsBetween("2027-01", "2027-06") -> 5 */
export function monthsBetween(from: string, to: string): number {
  const [[fy, fm], [ty, tm]] = [from, to].map((s) => s.split("-").map(Number));
  return (ty - fy) * 12 + (tm - fm);
}

/** FR-11.5: where the pot will be by the due month at the current rate. */
export function potForecast(p: {
  balanceMinor: number; monthlyRateMinor: number; thisMonth: string; dueMonth: string; targetMinor: number;
}) {
  const forecastAtDueMinor = p.balanceMinor + p.monthlyRateMinor * Math.max(0, monthsBetween(p.thisMonth, p.dueMonth));
  return { forecastAtDueMinor, shortfallMinor: Math.max(0, p.targetMinor - forecastAtDueMinor) };
}

/** FR-11.6: N months of average spending. Uses complete months only. */
export function emergencyFundTarget(monthlySpendingMinor: number[], months = 6): number {
  if (monthlySpendingMinor.length === 0) return 0;
  const total = monthlySpendingMinor.reduce((a, b) => a + b, 0);
  return Math.round(total / monthlySpendingMinor.length) * months;
}
```

Export each new domain file (`amount.ts`, `schedule.ts`, `yearlyPlan.ts`) from `packages/shared/src/index.ts`, as in step 5.1.

**Check it works:** `parseAmount("৫০০")` is `50000`; `"12.345"`, `"-5"` and `""` return `null`. Qurbani: ৳12,000 in the pot in January, saving ৳4,000 a month, ৳40,000 due June → `shortfallMinor` is `800000` (৳8,000)

---

## 20.5 Roll children into their parent's total

**Why:** FR-11.1 and FR-5.5. "Bank ৳80,000, ৳60,000 free" and "Food = Groceries + Eating out" are both the same idea: a parent's total includes its children.

**Feature 07 already rolls sub-categories into their parent** (FR-5.5 says "in every report"). If its report query does, skip `spendByParentCategory` below and keep only the pot part. The query stays here as the pattern.

**Learn this:** `coalesce(parent_id, id)` means "my parent if I have one, otherwise me". Group by that and every child lands in its parent's bucket, while the parent's own entries stay in it too. BR-5 still applies: spending is filtered on `a.type = 'expense'`, and BR-7's `userId` filter comes first.

**File:** `apps/api/src/repositories/reportRepo.ts`

```ts
// FR-5.5: spending by TOP-LEVEL category, children included
export async function spendByParentCategory(userId: string, range: Range) {
  return db
    .selectFrom("ledger_entry as e")
    .innerJoin("transaction as t", "t.id", "e.transaction_id")
    .innerJoin("account as a", "a.id", "e.account_id")
    .innerJoin("category as c", "c.account_id", "a.id")
    .innerJoin("category as p", (j) => j.on((eb) => eb("p.id", "=", eb.fn.coalesce("c.parent_id", "c.id"))))
    .select(["p.id as categoryId", "p.name", (eb) => eb.fn.sum<string>("e.amount_minor").as("minor")])
    .where("t.user_id", "=", userId) // BR-7
    .where("a.type", "=", "expense") // BR-5
    // ...status and date filters exactly as in Feature 07
    .groupBy(["p.id", "p.name"])
    .execute();
}
```

For pots, `accountRepo.list` keeps `balanceMinor` (own entries only) and adds `totalMinor` from the same query grouped by `eb.fn.coalesce("a.parent_id", "a.id")`. Free money is `balanceMinor`; the bank's real total is `totalMinor`.

**Check it works:** Bank ৳60,000 with an Eid pot of ৳20,000 lists Bank as `balanceMinor: 6000000, totalMinor: 8000000` (FR-11.1). A ৳250 grocery purchase appears inside Food in the monthly report

---

## 20.6 Fill a pot and split a bonus — with no new endpoint

**Why:** FR-11.2 and FR-11.4. Moving money is the one thing the ledger already does perfectly. A second way to move money would be a second thing to test and a second place for bugs.

**Learn this:** Filling a pot is a `transfer`, so it never touches an expense account and never counts as spending (BR-5). A bonus split is **one** `income` transaction with many legs. The UI just builds the legs; `POST /transactions` does the rest, and BR-1 still checks the sum.

```jsonc
// FR-11.2: ৳5,000 from Bank into the Eid pot
{ "kind": "transfer", "description": "Fill Eid pot", "occurredAt": "2027-01-10T04:00:00Z",
  "legs": [ { "accountId": "<bank>",    "amountMinor": -500000 },
            { "accountId": "<eid-pot>", "amountMinor":  500000 } ] }

// FR-11.4: a ৳50,000 bonus split in one action
{ "kind": "income", "description": "Eid bonus", "occurredAt": "2027-03-25T04:00:00Z",
  "legs": [ { "accountId": "<bonus-income>", "amountMinor": -5000000 },
            { "accountId": "<eid-pot>",      "amountMinor":  2000000 },
            { "accountId": "<qurbani-pot>",  "amountMinor":  1500000 },
            { "accountId": "<bank>",         "amountMinor":  1500000 } ] }   // sums to 0
```

The split form shows one amount box per pot, fills the bank leg with whatever is left, and disables Save until the remainder is zero or more.

**Check it works:** After the pot fill, monthly spending is unchanged and Bank's `totalMinor` is unchanged — only `balanceMinor` (free money) went down

---

## 20.7 Add income history and the yearly report

**Why:** FR-4.7 shows a raise as a step in the Salary line — no salary table needed, the income entries already hold it. FR-4.8 is the whole year on one screen.

**Learn this:** Twelve months means twelve date ranges. Instead of twelve queries, send all ranges as two arrays and let PostgreSQL turn them into rows with `unnest`. `with ordinality` numbers the rows (1, 2, 3…), so each total knows which month it belongs to. The ranges come from `budgetMonth` (20.3), so each month here equals that month's report exactly.

**File:** `apps/api/src/repositories/reportRepo.ts`

```ts
// FR-4.7, FR-4.8: income and expense per range, in one round trip
export async function totalsByRange(userId: string, ranges: Range[]) {
  const { rows } = await sql<{ i: string; type: "income" | "expense"; minor: string }>`
    select r.i, a.type, sum(e.amount_minor) as minor
    from unnest(${ranges.map((r) => r.from)}::timestamptz[], ${ranges.map((r) => r.to)}::timestamptz[])
         with ordinality as r(from_at, to_at, i)
    join transaction t on t.user_id = ${userId}             -- BR-7
      and t.status = 'posted' and t.occurred_at >= r.from_at and t.occurred_at < r.to_at
    join ledger_entry e on e.transaction_id = t.id
    join account a on a.id = e.account_id
    where a.type in ('income', 'expense')                    -- BR-5: transfers can never appear
    group by r.i, a.type`.execute(db);
  return rows;
}
```

`reportService.yearly(userId, planYear)` builds the 12 ranges, turns rows into `months[]` (flip the income sign as in Feature 07, `savedMinor = income − expense`), and adds `plan` (20.8). Leave out `yearlyBudgets`: yearly budgets are now allocation lines of the monthly plan (FR-13), so drop the field from `YearlyReport` in `INTERFACES.md`. Income history (FR-4.7) runs the same query filtered to one income account, one range per month.

**Check it works:** `GET /reports/yearly?planYear=2026` with a July start returns 12 months from `2026-07` to `2027-06`, and the sum of the 12 `savedMinor` values equals income minus expense over the whole year (FR-4.8)

---

## 20.8 Build the plan and emergency-fund endpoints

**Why:** FR-11.3, FR-11.5, FR-11.6. The plan is a list of targets. Everything interesting about it — spent, pot balance, shortfall — is derived when you read it.

**Learn this:** `GET /plan` returns `PlanItemStatus`, not stored numbers. The service reads the items, then asks the ledger for spent and pot balances, then calls the pure functions from 20.4. The repository only stores what the user typed. Check that `categoryId` and `potAccountId` belong to the user before saving — a foreign key proves the row exists, not that it is **yours** (BR-7, 404).

**Name clash with Feature 06.** The monthly plan (FR-13) is also "the plan". If Feature 06
already uses `/plan`, `qk.plan` or `routes/plan.ts`, name this one `/yearly-plan`,
`qk.yearlyPlan` and `routes/yearlyPlan.ts`, and change `INTERFACES.md` to match.

**Fund lines and pots.** A Qurbani **fund** line in the monthly plan (FR-13.2) and a Qurbani
**pot** save for the same thing. Do not ask for both. A plan item can be paid from a pot, as
below. If it has no pot, show the matching fund line's available (FR-13.8) as "saved so far",
and use that line's monthly allocation as `monthlyRateMinor`.

**File:** `packages/shared/src/schemas.ts`

```ts
export const monthSchema = z.string().regex(/^\d{4}-(0[1-9]|1[0-2])$/); // "2027-06"

/** FR-11.3 */
export const createPlanItemSchema = z.object({
  planYear: z.int().min(2000).max(2100),
  name: z.string().min(1).max(60),
  categoryId: z.uuid(),
  amountMinor: z.int().positive(),
  dueMonth: monthSchema,
  potAccountId: z.uuid().nullable().default(null),
});
```

**File:** `apps/api/src/http/routes/plan.ts` — same three-line handlers as Feature 01: `GET /`, `POST /items`, `PATCH /items/:id`, `DELETE /items/:id` (204). The pot's `monthlyRateMinor` is its net inflow over the last three complete months, divided by 3. Keep one pot per plan item: two items sharing a pot would each look funded by the same money.

FR-11.6: build `GET /goals` and `POST /goals` here (INTERFACES §3); Phase 17.4 comes later and only adds the on-track numbers. `POST /goals` accepts `targetMinor` **or** `monthsOfSpending`. On read, a `monthsOfSpending` goal's target is `emergencyFundTarget(lastSixCompleteMonths, months)`, so it moves when your spending moves. Its progress is the pot's balance (`account_id`), or the fund line's available (`plan_line_id`, FR-13.8).

**Check it works:** A Qurbani item of ৳40,000 due `2027-06` with a pot shows `spentMinor: 0`, the pot balance, and `shortfallMinor: 800000` with the numbers from 20.4

---

## 20.9 Build schedules: due, confirm, skip

**Why:** FR-12. Rent, salary and DPS (the monthly deposit scheme) should not be typed from memory. But a wrong amount posted silently is worse than a missing one, so **nothing is ever posted automatically** (FR-12.2). The app shows it as due; you confirm.

**Learn this:** **Idempotent** means doing it twice has the same effect as doing it once. A double tap, a retry after a timeout, or two open tabs must post rent **once**. The pair `(schedule_id, due_on)` is a natural idempotency key: there is exactly one January rent. The unique constraint from 20.1 is the real guard; `forUpdate()` makes a second request wait for the first instead of racing it. The `Idempotency-Key` header is accepted, but the constraint is what you trust.

**File:** `apps/api/src/services/scheduleService.ts`

```ts
/** FR-12.3: confirming the same due date twice returns the first transaction. */
async confirm(userId: string, id: string, input: { dueOn: string; amountMinor?: number }) {
  return db.transaction().execute(async (trx) => {
    const schedule = await scheduleRepo.byIdForUpdate(trx, userId, id); // row lock
    if (!schedule) throw new AppError(404, "not_found", "Schedule not found"); // BR-7

    const existing = await transactionRepo.byScheduleDue(trx, userId, id, input.dueOn);
    if (existing) return existing; // the second tap lands here

    if (input.dueOn !== schedule.nextDueOn) throw new AppError(409, "conflict", "Not the due date");

    const legs = input.amountMinor ? withAmount(schedule.template.legs, input.amountMinor) : schedule.template.legs;
    const tx = await transactionService.create(userId, { ...schedule.template, legs, occurredAt: new Date().toISOString() },
      { trx, scheduleId: id, dueOn: input.dueOn });

    await scheduleRepo.setNextDue(trx, userId, id, nextDueOn(input.dueOn, schedule.frequency));
    return tx;
  });
}
```

`withAmount` (in `domain/schedule.ts`) changes the amount only on a two-leg template: `+amount` on the positive leg, `−amount` on the negative one. A template with more legs returns 400 if an amount is sent. **Skip** calls `setNextDue` without posting. `GET /schedules/due` returns every unpaused schedule whose `nextDueOn` is on or before today **in the user's timezone** (BR-8). The create schema reuses `createTransactionSchema` for `template` and refines `nextDueOn` to day 1–28 when monthly.

**FR-12.4 — build it in step 17.5, not now:** recurring detection (17.5) comes after this phase. There, add `scheduleFromSeries(series, latestTransaction)` to `domain/schedule.ts`. It copies the latest transaction's legs as the template, maps a 6–8 day gap to `weekly` and 28–32 to `monthly`, and uses `nextExpectedAt` from 17.5. The "Make it a schedule" button posts the result to `POST /schedules` — no new endpoint.

**FR-14.5:** Feature 07b built loans before schedules existed. Now that they do, recording a loan with an EMI amount and due day also creates its schedule (template: the loan payment legs from FR-14.3). Confirming it is the same `confirm` as above.

**Check it works:** Confirm January rent twice — one transaction, the same id both times, `nextDueOn` moved to February once. Before confirming, the ledger has no rent entry at all (FR-12.2)

---

## 20.10 Save the year start to the profile

**Why:** FR-11.7. Feature 09 already saves the language to the profile (FR-10.1) through `PATCH /me`. The year start goes through the same route.

**Learn this:** S5's rule decides where each value goes. `locale` only changes what you **see**, so it goes in `settings jsonb`. `yearStartMonth` changes how money is **grouped**, so it is a real column with a `CHECK`. PostgreSQL's `||` merges two jsonb objects, so saving `locale` keeps every other setting. `budgetCycleStartDay` stays out of the patch: months are calendar months (FR-4.4).

**File:** `packages/shared/src/auth.ts` — next to `meSchema` and `userSettingsSchema` (F04.2). If Feature 09 already wrote `patchMeSchema`, add only the `yearStartMonth` line

```ts
/** FR-10.1, FR-11.7. .strict(): email and password are not changed here. */
export const patchMeSchema = z
  .object({
    timezone: z.string().min(1).optional(),
    yearStartMonth: z.int().min(1).max(12).optional(),
    settings: userSettingsSchema.optional(), // the Zod twin of UserSettings (S5)
  })
  .strict();

// apps/api/src/repositories/userRepo.ts — merge, never replace
.set({ settings: sql`settings || ${JSON.stringify(patch.settings ?? {})}::jsonb` })
```

Add `yearStartMonth` to `Me` and to `userRepo.me` (F04.4.6). The year-start setting calls the `patchMe` mutation, then invalidates `me`, `report` and the yearly plan's key.

**Check it works:** Change the year start to July: the yearly report and plan move to July–June. `PATCH /me {"yearStartMonth": 13}` returns 400

---

## 20.11 Translate the app into Bangla

**Why:** FR-10 and NFR-9. Seam S6 already routed every string through `t()`. Now it is a translation job, not a refactor.

**Learn this:** Three things change with the language, and only one of them is `t()`:

- **Words** come from `bn.json`. User data — "Bazar", "City Bank" — is never translated (FR-10.5).
- **Numbers** come from the money formatter built in Feature 01. `Intl.NumberFormat("bn-BD", { style: "currency", currency: "BDT" }).format(100000.5)` gives `১,০০,০০০.৫০৳` with lakh grouping; `en-BD` gives `BDT 100,000.50` (FR-10.2).
- **Dates** use `Intl.DateTimeFormat` with the same locale, so April 2027 shows `এপ্রিল ২০২৭` (FR-10.4).

Many systems lack a good Bangla font, and the browser's fallback renders conjunct letters badly. Self-host one so it also works offline (Phase 18):

```bash
pnpm --filter @ledger/web add @fontsource/noto-sans-bengali
```

```css
/* apps/web/src/index.css, after importing "@fontsource/noto-sans-bengali" in main.tsx */
:lang(bn) body { font-family: "Noto Sans Bengali", system-ui, sans-serif; }
```

**File:** `apps/web/scripts/check-i18n.mjs` — NFR-9: CI fails when the files differ

```js
import { readFileSync } from "node:fs";

const dir = new URL("../src/i18n/", import.meta.url);
const keysOf = (obj, prefix = "") =>
  Object.entries(obj).flatMap(([k, v]) =>
    typeof v === "object" ? keysOf(v, `${prefix}${k}.`) : [`${prefix}${k}`],
  );
const load = (lng) => new Set(keysOf(JSON.parse(readFileSync(new URL(`${lng}.json`, dir)))));

const [en, bn] = [load("en"), load("bn")];
const oneSideOnly = [...en].filter((k) => !bn.has(k)).concat([...bn].filter((k) => !en.has(k)));
if (oneSideOnly.length) {
  console.error("NFR-9: keys in only one language:", oneSideOnly);
  process.exit(1);
}
```

Add `- run: node apps/web/scripts/check-i18n.mjs` to the `check` job in `.github/workflows/ci.yml` (step 1.12) — skip if Feature 01 already added this check. Then fill `bn.json` screen by screen. Wire every amount input through `parseAmount` (20.4).

**Check it works:** Delete one key from `bn.json` — CI goes red naming it. Typing `৫০০` in quick-add saves `50000` poisha. Switch to Bangla and read every screen: no English word except your own account names

**Read:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat

---

## 20.12 Build the planning screens

**Why:** The numbers exist; now they need to be one glance away.

**Learn this:** Use the fixed query keys from `INTERFACES.md` §7 — `qk.plan(planYear)` (or `qk.yearlyPlan`, see 20.8), `qk.schedules`, `qk.schedulesDue` — and invalidate exactly what its table lists. Confirming a schedule moves money, so it invalidates balances, reports and the plan, just like creating a transaction.

- **Yearly plan screen** (`/plan`, or `/yearly-plan` if Feature 06 took `/plan`): one row per item — name, due month, planned, spent, remaining. A pot line under it: "Qurbani: ৳8,000 short by June at this rate" in warning colour, or "On track". A year switcher.
- **Due card on the dashboard** (Feature 07's first screen): one line per due schedule with the amount and two buttons, Confirm and Skip. Confirm opens the amount pre-filled and editable (FR-12.3). Hidden when nothing is due.
- **Accounts:** pots indented under their parent. The parent shows `totalMinor` large and "৳60,000 free" small (FR-11.1). A "Fill pot" action opens the transfer form with both accounts chosen.
- **Emergency fund** on the dashboard: progress bar toward the N-month target (FR-11.6).

**Check it works:** Confirm rent from the dashboard card — the card disappears, the Bank balance drops, and no page refresh was needed

---

## 20.13 Write the tests that protect this phase

**Why:** Plans are easy to get "nearly right". These tests pin the rules that would silently mislead you.

**Learn this:** Same rules as before: name each test after its requirement, and every new route gets the four tests — happy path, bad input (400), no token (401), another user's row (404). That covers `/plan/items`, `/schedules`, `/schedules/:id/confirm`, `/schedules/:id/skip`, `/me`, `/reports/yearly` and `/reports/income-history`.

**File:** `apps/api/tests/planning.test.ts`

```ts
describe("FR-11.2", () => it("filling a pot adds ৳0 to spending", async () => {
  const before = await monthlySpend(user);
  await postTransaction(user, potFill(bank, eidPot, 500000));
  expect(await monthlySpend(user)).toBe(before);
}));

describe("FR-12.3", () => it("confirming twice posts once", async () => {
  const [a, b] = await Promise.all([confirm(user, rent, "2027-01-05"), confirm(user, rent, "2027-01-05")]);
  expect(a.body.data.id).toBe(b.body.data.id);
  expect(await countTransactions(user, { scheduleId: rent })).toBe(1);
}));

describe("FR-4.8", () => it("twelve monthly values add up to the year", async () => {
  const y = await yearlyReport(user, 2026);
  expect(sum(y.months.map((m) => m.savedMinor))).toBe(await incomeMinusExpense(user, y.from, y.to));
}));
```

Also cover: FR-12.2 (a due schedule writes nothing until confirmed), FR-11.4 (the bonus split is one transaction and sums to zero), FR-11.1 (the trigger refuses a pot of a pot), FR-4.7 (a raise from ৳80,000 to ৳90,000 shows as a step), FR-10.3 (`parseAmount` table test). Domain coverage stays at 100%.

**Check it works:** `pnpm test` is green, and `grep -rn "FR-12.3" .` finds the constraint, the service and the test together

---

## Milestone — plan one real year

Do not start Phase 17 yet.

Set your year start, then enter the real big costs for the next twelve months: both Eids, Qurbani, school fees, insurance, the trip home. Create a pot for each and put this month's money in. Turn rent, salary and DPS into schedules.

Use it for **one month** in Bangla. When the "short by" numbers make you change what you save, the plan is working.
