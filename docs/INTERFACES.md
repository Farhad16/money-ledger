# Interface Contract

The exact shapes every part of the system agrees on: types, endpoints, errors, layer
boundaries. Nothing here is implementation — it is the contract the implementation must
satisfy.

An **interface** is a promise about shape: what goes in, what comes out, what it is
called. Agree it once and the frontend, the backend and the tests can be written against
the same promise without waiting for each other.

Rules in `docs/SPEC.md`. Screens in `docs/screens/`.

---

## The three rules that keep this honest

**R1 — Every interface names its requirement.** A type, endpoint or method carries the
`FR` or `BR` id it exists for. If it names none, it probably should not exist.

**R2 — Shared shapes live in one place.** `packages/shared` holds every type and Zod
schema that crosses the network, plus the pure money domain. Backend and frontend both
import from there. Neither redefines a shape.

**R3 — Changing a shape is a deliberate act.** Change it in `packages/shared` first;
TypeScript then shows you every place on both sides that must change. Never patch one
side to match the other. Say what breaks before making the change.

---

## 1. Domain types

Pure TypeScript. No framework, no database, no I/O. Runs on the server and, from Phase
18, in the browser.

```ts
// packages/shared/src/domain/money.ts

/** BR-2: money is an integer count of poisha. 250.75 BDT = 25075. */
export type Minor = number & { readonly __brand: "Minor" };

export type Currency = "BDT";
```

```ts
// packages/shared/src/domain/accounts.ts

/** FR-1.2: the five account types. Nothing else is ever added. */
export type AccountType = "asset" | "liability" | "income" | "expense" | "equity";
```

```ts
// packages/shared/src/domain/ledger.ts

/** FR-2.1 to FR-2.6 */
export type TransactionKind = "expense" | "income" | "transfer" | "adjustment";

/** BR-4: a posted row is never edited, only superseded or reversed. */
export type TransactionStatus = "posted" | "reversed" | "superseded";

/** BR-1: the legs of one transaction always sum to zero. */
export type Leg = {
  accountId: string;
  amount: Minor;
};
```

```ts
// packages/shared/src/types.ts

export type Account = {
  id: string;
  name: string;
  type: AccountType;
  currency: Currency;
  isSavings: boolean; // FR-1.3
  isArchived: boolean; // FR-1.4
  parentId: string | null; // FR-11.1: set only on a pot. Pots are asset accounts, one level deep
  balanceMinor?: number; // present on list endpoints, derived (BR-3). Own entries only
  totalMinor?: number; // FR-11.1: own balance plus all pots. Equals balanceMinor when no pots
};

export type Transaction = {
  id: string;
  occurredAt: string; // ISO 8601, UTC (BR-8)
  description: string;
  kind: TransactionKind;
  status: TransactionStatus;
  categoryId: string | null;
  note: string | null;
  legs: Leg[];
  reversedById: string | null;
  sourceMessageId: string | null; // FR-8.1, null for manual entries
};

export type Category = {
  id: string;
  name: string;
  accountId: string; // every category IS an expense or income account
  parentId: string | null; // FR-5.5: one level deep. A child's parent has no parent
  isArchived: boolean;
};

/** FR-13 replaces per-category budgets: a budget is a plan line of kind "spend".
 *  The plan's types (PlanLine, MonthPlan, PlanMove) are set in Feature 06, Step 2. */

/** FR-11.3. A target, never money (D6). */
export type PlanItem = {
  id: string;
  planYear: number; // the year the plan year STARTS in. July 2026–June 2027 = 2026
  name: string;
  categoryId: string;
  amountMinor: number;
  dueMonth: string; // "2027-06"
  potAccountId: string | null;
};

/** FR-11.5, FR-4.8: derived on read. */
export type PlanItemStatus = PlanItem & {
  spentMinor: number;
  potBalanceMinor: number | null;
  forecastAtDueMinor: number | null; // pot balance at due month at the current saving rate
  shortfallMinor: number; // 0 when on track
};

/** FR-12.1. A template, never money (D6). */
export type Schedule = {
  id: string;
  name: string;
  frequency: "weekly" | "monthly" | "yearly";
  nextDueOn: string; // "2027-01-05", a local date in the user's timezone
  // monthly schedules fall on day 1–28, so "31 Jan + 1 month" never needs guessing
  template: CreateTransaction; // occurredAt is ignored; set at confirm time
  isPaused: boolean;
};

/** FR-10, FR-11.7, S5, S6 */
export type Me = {
  id: string;
  email: string;
  timezone: string; // rule-changing: real column
  budgetCycleStartDay: number; // always 1: months are calendar months (FR-4.4). Kept so a change is a setting, not a migration
  yearStartMonth: number; // 1–12, rule-changing: real column (FR-11.7)
  settings: UserSettings; // display-only: jsonb. settings.locale is "en" | "bn", default "en" (FR-10.1, FR-10.6)
};
```

> **Note on categories.** A category is not a separate concept from an account — it _is_
> the expense or income account the money moved to. `Category` exists as a friendlier
> name in the UI. This is why BR-5 can filter on `account.type` and get a correct answer.

---

## 2. Request and response envelope

Every endpoint answers in one of exactly two shapes. No endpoint invents its own.

```ts
// packages/shared/src/http.ts

/** Success: the payload is always under `data`. */
export type Ok<T> = { data: T };

/** Failure: always under `error`, always with a machine-readable code. */
export type Err = {
  error: {
    code: ErrorCode;
    message: string; // safe to show a user
    details?: unknown; // field-level validation info
  };
};

/** Cursor paging, used by every list endpoint. */
export type Page<T> = {
  items: T[];
  nextCursor: string | null;
};
```

### Error codes

| Code                | Status | Means                                                                        |
| ------------------- | ------ | ---------------------------------------------------------------------------- |
| `validation_failed` | 400    | Body failed the Zod schema. `details` carries the issues                     |
| `unbalanced`        | 400    | BR-1 violated                                                                |
| `amount_immutable`  | 400    | Tried to change money on a posted transaction (FR-2.9)                       |
| `unauthenticated`   | 401    | No token, or it expired                                                      |
| `forbidden`         | 403    | Authenticated but not allowed — used for origin checks, never for row access |
| `not_found`         | 404    | Missing **or** another user's row (BR-7)                                     |
| `conflict`          | 409    | Duplicate account name, already reversed                                     |
| `rate_limited`      | 429    | Too many requests                                                            |
| `internal`          | 500    | Anything unhandled. Never leaks a stack trace in production                  |

**BR-7 restated:** another user's row returns **404, never 403**. A 403 would confirm
the row exists. "Not yours" and "not there" must be indistinguishable.

---

## 3. API contract

Build them in this order. Every endpoint except `/health`, `/ready` and `/auth/*`
requires a valid access token.

| Method & path                    | Body / query                                      | Returns                                              | Serves             |
| -------------------------------- | ------------------------------------------------- | ---------------------------------------------------- | ------------------ |
| `POST /auth/register`            | email, password                                   | User, sets refresh cookie                            | FR-7.1, FR-1.1     |
| `POST /auth/login`               | email, password                                   | `{ accessToken }`, sets cookie                       | FR-7.1             |
| `POST /auth/refresh`             | —                                                 | `{ accessToken }`, rotates cookie                    | FR-7.2             |
| `POST /auth/logout`              | —                                                 | 204                                                  | FR-7.2             |
| `GET /accounts`                  | `?includeArchived`                                | `Account[]` with balances                            | FR-1.2, FR-3.1     |
| `POST /accounts`                 | name, type, isSavings                             | `Account`                                            | FR-1.2, FR-1.5     |
| `PATCH /accounts/:id`            | name, isArchived                                  | `Account`                                            | FR-1.4             |
| `GET /accounts/:id/balance`      | `?asOf`                                           | `{ balanceMinor, asOf }`                             | FR-3.1, FR-3.3     |
| `POST /accounts/:id/count`       | countedMinor                                      | `{ differenceMinor, adjustmentId }`                  | FR-6.1–6.3         |
| `GET /net-worth`                 | `?asOf`                                           | `{ netMinor, liquidMinor, savingsMinor, owedMinor }` | FR-3.2, FR-3.4     |
| `POST /transactions`             | `CreateTransaction`                               | `Transaction`                                        | FR-2.1–2.7         |
| `GET /transactions`              | from, to, accountId, categoryId, q, cursor, limit | `Page<Transaction>`                                  | FR-2.*             |
| `GET /transactions/:id`          | —                                                 | `Transaction`                                        | FR-2.*             |
| `PATCH /transactions/:id`        | description, categoryId, note                     | `Transaction`                                        | FR-2.9             |
| `POST /transactions/:id/reverse` | —                                                 | `Transaction` (the mirror)                           | FR-2.8             |
| `GET /categories`                | —                                                 | `Category[]`                                         | FR-5.1             |
| `POST /categories`               | name, kind, parentId                              | `Category`                                           | FR-5.1             |
| `PATCH /categories/:id`          | name, isArchived                                  | `Category`                                           | FR-5.1             |
| `GET /rules` · `POST /rules`     | pattern, categoryId, priority                     | `Rule[]`                                             | FR-5.2, FR-5.4     |
| `/month-plan`, `/default-plan`, `/month-plan/moves` | monthly plan lines, income lines, moves with a required reason — shapes set in Feature 06, Step 2 | — | FR-13 (replaces FR-5.3, 5.6, 5.7) |
| `/loans`, `/loans/:id/payments` | loans you owe and money you lent — shapes set in Feature 07b, Step 2 | — | FR-14 |
| `GET /me` · `PATCH /me`          | timezone, yearStartMonth, settings                 | `Me`                                                 | FR-10.1, FR-11.7   |
| `GET /reports/daily`             | `?date`                                           | `DailyReport`                                        | FR-4.1             |
| `GET /reports/weekly`            | `?weekOf`                                         | `WeeklyReport`                                       | FR-4.2             |
| `GET /reports/monthly`           | `?month`                                          | `MonthlyReport`                                      | FR-4.3, FR-4.4     |
| `GET /reports/net-worth-series`  | from, to                                          | `{ date, minor }[]`                                  | FR-4.6             |
| `GET /reports/income-history`    | categoryId, from, to                              | `{ month, minor }[]`                                 | FR-4.7             |
| `GET /reports/yearly`            | `?planYear`                                       | `YearlyReport`                                       | FR-4.8             |
| `GET /yearly-plan` · `POST /yearly-plan/items` | `?planYear` · `PlanItem` without id               | `PlanItemStatus[]` · `PlanItem`                      | FR-11.3, FR-11.5   |
| `PATCH /yearly-plan/items/:id` · `DELETE` | name, amountMinor, dueMonth, potAccountId       | `PlanItem` · 204                                     | FR-11.3            |
| `GET /goals` · `POST /goals`     | accountId, name, targetMinor or monthsOfSpending  | `Goal[]` with progress                               | 17.4, FR-11.6      |
| `GET /schedules` · `POST /schedules` | `Schedule` without id                         | `Schedule[]` · `Schedule`                            | FR-12.1            |
| `GET /schedules/due`             | —                                                 | `{ schedule, dueOn }[]`                              | FR-12.2            |
| `POST /schedules/:id/confirm`    | dueOn, amountMinor?, `Idempotency-Key`            | `Transaction`                                        | FR-12.3            |
| `POST /schedules/:id/skip`       | dueOn                                             | `Schedule`                                           | FR-12.3            |
| `GET /export`                    | —                                                 | Full JSON dump                                       | FR-7.4             |
| `DELETE /me`                     | password                                          | 204                                                  | FR-7.5             |
| `POST /ingest`                   | messages[], `Idempotency-Key`                     | `{ received, new, parsed, needsReview }`             | FR-8.1, FR-8.2     |
| `GET /review`                    | —                                                 | `RawMessage[]`                                       | FR-8.4             |
| `POST /review/:id/resolve`       | amount, direction, accountId, categoryId          | `Transaction`                                        | FR-8.4             |
| `POST /reprocess`                | —                                                 | `{ reparsed, stillFailing }`                         | FR-8.5             |
| `GET /health`                    | —                                                 | `{ status, uptime, version }`                        | liveness, no auth  |
| `GET /ready`                     | —                                                 | `{ status }` or 503                                  | readiness, no auth |

---

## 4. The one request shape that matters most

Everything else is simple. This is the shape that carries BR-1, and it is why transfers
can never be counted as spending.

```ts
// packages/shared/src/schemas.ts
import { z } from "zod";

export const legSchema = z.object({
  accountId: z.uuid(),
  amountMinor: z.int(), // may be negative; 0 is rejected
});

/** FR-2.1 to FR-2.7. The API validates; the domain enforces BR-1. */
export const createTransactionSchema = z
  .object({
    id: z.uuid().optional(), // client-generated when offline (FR-9.3)
    occurredAt: z.iso.datetime(),
    description: z.string().min(1).max(200),
    kind: z.enum(["expense", "income", "transfer", "adjustment"]),
    categoryId: z.uuid().nullable().default(null),
    note: z.string().max(500).nullable().default(null),
    legs: z.array(legSchema).min(2).max(20),
  })
  .refine((t) => t.legs.reduce((s, l) => s + l.amountMinor, 0) === 0, {
    message: "legs must sum to zero", // BR-1
    path: ["legs"],
  })
  .refine((t) => new Set(t.legs.map((l) => l.accountId)).size === t.legs.length, {
    message: "an account cannot appear twice", // BR-6
    path: ["legs"],
  });

/** FR-2.9: labels only. .strict() is what rejects an attempt to send legs. */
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

export const listTransactionsSchema = z.object({
  from: z.iso.datetime().optional(),
  to: z.iso.datetime().optional(),
  accountId: z.uuid().optional(),
  categoryId: z.uuid().optional(),
  q: z.string().max(100).optional(),
  cursor: z.string().max(200).optional(),
  limit: z.coerce.number().int().min(1).max(100).default(20),
});

export type CreateTransaction = z.infer<typeof createTransactionSchema>;
export type PatchTransaction = z.infer<typeof patchTransactionSchema>;
export type CreateAccount = z.infer<typeof createAccountSchema>;
export type ListQuery = z.infer<typeof listTransactionsSchema>;
```

**No endpoint for pots or bonus splits (FR-11.2, FR-11.4).** Filling a pot is a
`transfer`; splitting a bonus is one `income` transaction with a leg per pot. Both go
through `POST /transactions`. The ledger already knows how to do this — a new endpoint
would be a second, untested way to move money.

**Idempotent create (FR-9.3).** When `id` is supplied and already exists for that user,
the server returns the existing transaction rather than erroring. This is what makes the
offline outbox safe to retry forever.

---

## 5. Report shapes

Fixed now so the frontend charts can be written before the SQL exists.

```ts
// packages/shared/src/reports.ts

export type CategoryLine = {
  categoryId: string;
  name: string;
  minor: number;
  deltaVsPrevious: number | null; // FR-4.3
};

export type DailyReport = {
  // FR-4.1
  date: string;
  spentMinor: number;
  byCategory: CategoryLine[];
  cashMinor: number;
  digitalMinor: number;
  monthToDateMinor: number;
  monthPacePercent: number;
};

export type WeeklyReport = {
  // FR-4.2
  from: string;
  to: string; // Saturday to Friday
  spentMinor: number;
  fourWeekAverageMinor: number;
  earnedMinor: number;
  byCategory: CategoryLine[];
  daysWithNoEntries: number;
  cashDriftMinor: number; // FR-6.4
};

export type MonthlyReport = {
  // FR-4.3, FR-4.4
  cycleFrom: string; // first day of the calendar month (FR-4.4)
  cycleTo: string;
  incomeBySource: CategoryLine[];
  expenseByCategory: CategoryLine[];
  netSavedMinor: number;
  savingsRatePercent: number;
  netWorthOpeningMinor: number;
  netWorthClosingMinor: number;
  liquidMinor: number;
  savingsMinor: number;
  unaccountedMinor: number; // FR-6.4
  lines: { lineId: string; allocatedMinor: number; usedMinor: number; availableMinor: number }[]; // FR-13.8
};
```

```ts
export type YearlyReport = {
  // FR-4.8
  currency: Currency; // S4
  planYear: number;
  from: string;
  to: string; // respects yearStartMonth (FR-11.7)
  months: { month: string; incomeMinor: number; expenseMinor: number; savedMinor: number }[];
  plan: PlanItemStatus[];
};
```

**Invariant worth testing:** for any period,
`sum(incomeBySource) − sum(expenseByCategory) === netWorthClosing − netWorthOpening`.
If it does not hold, a query is wrong.

---

## 6. Backend layer contracts

Three layers. Each may only talk to the one below it.

From Phase 21 the top layer is NestJS controllers, pipes and guards instead of Express
routes and middleware. Nothing below it changes — that is the test of this design
(`adr/0001`).

```
http/          knows Express (Phase 21: NestJS)
  │            passes userId + validated input, never req or res
  ▼
services/      knows nothing about HTTP
  │            calls repositories, calls domain
  ▼
repositories/  knows Kysely. ALL SQL lives here
  │
  ▼
domain/        pure. knows nothing at all
```

```ts
// apps/api/src/repositories/types.ts

/** BR-7: every method takes userId first. No exceptions, ever. */
export interface TransactionRepo {
  create(userId: string, input: CreateTransaction): Promise<Transaction>;
  byId(userId: string, id: string): Promise<Transaction | undefined>;
  list(userId: string, q: ListQuery): Promise<Page<Transaction>>;
  patchMeta(userId: string, id: string, patch: PatchTransaction): Promise<Transaction>;
  markReversed(userId: string, id: string, mirrorId: string): Promise<void>;
}

export interface AccountRepo {
  create(userId: string, input: CreateAccount): Promise<Account>;
  list(userId: string, opts: { includeArchived: boolean }): Promise<Account[]>;
  balance(userId: string, accountId: string, asOf?: Date): Promise<number>;
  balances(userId: string, asOf?: Date): Promise<Record<string, number>>;
}

export interface ReportRepo {
  spendByCategory(userId: string, range: Range): Promise<CategoryLine[]>;
  incomeBySource(userId: string, range: Range): Promise<CategoryLine[]>;
  netWorthSeries(userId: string, range: Range): Promise<{ date: string; minor: number }[]>;
}
```

> **BR-5, restated where it gets broken.** `spendByCategory` filters on
> `account.type = 'expense'`. It must **never** filter on "money left an account" — that
> would count every withdrawal, savings deposit and card payment as spending. This is the
> single bug that ruins money apps.

---

## 7. Frontend data contract

Fixed query keys, so caching and invalidation stay predictable as the app grows.

```ts
// apps/web/src/api/keys.ts

export const qk = {
  me: ["me"] as const,
  accounts: ["accounts"] as const,
  netWorth: (asOf?: string) => ["net-worth", asOf ?? "now"] as const,
  transactions: (f: ListFilters) => ["transactions", f] as const,
  transaction: (id: string) => ["transaction", id] as const,
  categories: ["categories"] as const,
  monthPlan: (month: string) => ["monthPlan", month] as const, // FR-13
  report: (kind: "daily" | "weekly" | "monthly", at: string) => ["report", kind, at] as const,
  review: ["review"] as const,
  yearlyPlan: (planYear: number) => ["yearlyPlan", planYear] as const,
  goals: ["goals"] as const,
  schedules: ["schedules"] as const,
  schedulesDue: ["schedules", "due"] as const,
};
```

After a write, invalidate exactly these:

| Action               | Invalidate                               |
| -------------------- | ---------------------------------------- |
| `createTransaction`  | accounts, netWorth, transactions, report |
| `reverseTransaction` | accounts, netWorth, transactions, report |
| `patchTransaction`   | transactions, transaction(id), report    |
| `createAccount`      | accounts                                 |
| `countCash`          | accounts, netWorth, transactions, report |
| `resolveReview`      | review, transactions, accounts, netWorth |
| `confirmSchedule`    | schedulesDue, schedules, accounts, netWorth, transactions, report, monthPlan, yearlyPlan |
| `savePlanItem`       | yearlyPlan                               |
| `patchMe`            | me, report, yearlyPlan (year start may have moved) |

`patchTransaction` deliberately does not invalidate balances: BR-4 means money cannot
have changed.

---

## 8. Offline contract

From Phase 18. The client writes locally first, then drains a queue.

```ts
// apps/web/src/offline/types.ts

export type SyncState = "pending" | "synced" | "rejected";

export type LocalTransaction = Transaction & {
  syncState: SyncState;
  error?: string; // set when rejected, shown to the user (FR-9.4)
};

export type OutboxItem = {
  id: string; // the transaction id — client generated (FR-9.3)
  method: "POST" | "PATCH";
  path: string;
  body: unknown;
  createdAt: number;
  attempts: number;
};
```

Three rules the sync engine must follow:

1. **Send in order.** A transaction may reference an account created a minute earlier.
2. **A 4xx is permanent.** Mark it `rejected`, drop it from the outbox, tell the user.
   Retrying a rejected body forever just burns battery.
3. **A 5xx or network failure is temporary.** Leave it queued, increment `attempts`,
   and stop processing so order is preserved.

`pending` entries **are** included in displayed balances, and the UI says so
(FR-9.4). Never show a pending entry as confirmed.

---

## 9. Database shape

Full column lists live in the migrations. This is the relationship map.

```
users ──┬── account ──── ledger_entry ──── transaction
        │                                       │
        ├── category ───────────────────────────┤
        ├── plan_line / month_plan / plan_move   │  (FR-13, Feature 06)
        ├── categorization_rule                  │
        ├── refresh_token                        │
        ├── device_token ─── raw_message ────────┘  (source_message_id)
        ├── balance_assertion
        ├── savings_goal
        ├── plan_item          FR-11.3
        └── schedule           FR-12.1

account.parent_id → account     FR-11.1 pots, one level deep

daily_account_balance    rollup, rebuildable from ledger_entry
parser_template          data, not code — versioned regexes
```

Constraints that carry a rule:

| Constraint                                           | Enforces                            |
| ---------------------------------------------------- | ----------------------------------- |
| deferred trigger `ledger_balanced` on `ledger_entry` | BR-1, checked at COMMIT             |
| `UNIQUE(account.user_id, name)`                      | FR-1.5                              |
| `UNIQUE(transaction.source_message_id)`              | FR-8.2, and makes reprocessing safe |
| `UNIQUE(raw_message.user_id, content_hash)`          | FR-8.2                              |
| `UNIQUE(transaction.user_id, provider_txn_id)`       | FR-8.2                              |
| every FK to `users.id` is `ON DELETE CASCADE`        | FR-7.5                              |
| `CHECK (year_start_month BETWEEN 1 AND 12)` on users | FR-11.7                             |
| trigger: a pot's parent is an asset with no parent, same user | FR-11.1                    |
| `UNIQUE(transaction.user_id, schedule_id, due_on)`   | FR-12.3 — confirming twice posts once |

---

## 10. Changing an interface

1. Change it in `packages/shared` first.
2. Run `pnpm typecheck` — the errors are your checklist of every place affected.
3. If it changes the wire format, it needs a migration path: the old app version is
   still running for a few seconds during a deploy. Add, never rename in place. See
   `docs/phases/phase-12-ci-cd.md` step 12.6 and `phase-15-production.md` step 15.5.
4. Update this file in the same commit.

A shape change that is not in this file is a shape change somebody will get wrong.
