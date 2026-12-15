# Seams

Small decisions made now that keep a door open later.

A seam is **only worth paying for when retrofitting would touch many files at once.**
Adding a table later is free. Adding an endpoint later is free. Changing how every
amount in the codebase is represented is not.

There are six. Total cost: **about two and a half hours**, spread across six steps you are
building anyway. Each is already written into its phase file, so building the plan in
order lands them automatically.

---

## The six

| Id     | Seam                                     | Lands in  | Cost now | Cost if skipped                                       |
| ------ | ---------------------------------------- | --------- | -------- | ----------------------------------------------------- |
| **S1** | `Money` carries its currency             | step 5.2  | 1 hour   | 2–3 days, with silent wrong-math risk live throughout |
| **S2** | Background work goes through `enqueue()` | Feature 07 | 20 min   | A refactor across every job call site                 |
| **S3** | Inbound messages have a `source`         | step 16.1 | 1 column | A parallel table and a parallel pipeline per channel  |
| **S4** | Report shapes declare their currency     | Feature 07 | 10 min   | A shared-type change rippling through both sides      |
| **S5** | `settings jsonb` on `users`              | step 4.4  | 1 column | A migration every time you add a preference toggle    |
| **S6** | Every UI string goes through `t()`       | Feature 01 | 1 hour   | Touching every component to add Bangla later          |

---

## S1 · Money carries its currency

**Lands in:** step 5.2 · **Opens:** B6 multi-currency · **Cost: ~1 hour**

### The problem with a bare branded number

```ts
export type Minor = number & { readonly __brand: "Minor" };

add(bdtAmount, usdAmount); // compiles fine. Silently wrong.
```

TypeScript will happily let you add taka to dollars. No error, no crash — just a wrong
number that looks right. That is the worst kind of bug in a money system.

Two smaller problems ride along: `fromTaka` and `format` hardcode `× 100` and `৳`, but
JPY has 0 decimal places and KWD has 3.

### The seam

```ts
// packages/shared/src/domain/money.ts

export type Currency = "BDT" | "USD" | "EUR" | "JPY" | "GBP" | "INR";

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

export const fromMajor = (amount: number, currency: Currency): Money => ({
  minor: Math.round(amount * 10 ** DECIMALS[currency]),
  currency,
});

export const toMajor = (m: Money): number => m.minor / 10 ** DECIMALS[m.currency];

/** Throws on mixed currencies. This is the whole point of the seam. */
export const add = (...xs: Money[]): Money => {
  const currency = xs[0]?.currency;
  if (!currency) throw new Error("add() needs at least one amount");
  if (xs.some((x) => x.currency !== currency)) {
    throw new Error("cannot add different currencies");
  }
  return { minor: xs.reduce((a, b) => a + b.minor, 0), currency };
};

export const format = (m: Money, locale = "en-BD"): string =>
  new Intl.NumberFormat(locale, {
    style: "currency",
    currency: m.currency,
    minimumFractionDigits: DECIMALS[m.currency],
  }).format(toMajor(m));
```

### What this does not commit you to

Everything stays BDT for years. You are not building multi-currency — you are building a
money type that **cannot lie to you**, and which happens to make multi-currency a phase
rather than a rewrite.

### Test that proves the seam works

```ts
it("BR-2: refuses to add different currencies", () => {
  expect(() => add(fromMajor(100, "BDT"), fromMajor(1, "USD"))).toThrow();
});
```

---

## S2 · Background work goes through one function

**Lands in:** Feature 07 (reports) · **Opens:** B2 job queue, B4 imports, B5 email · **Cost: ~20 min**

### The problem

If a route calls `rollupRange()` directly, then swapping to a queue later means finding
and changing every call site, in code you wrote months ago.

### The seam

```ts
// apps/api/src/jobs/queue.ts

export type JobName = "rollup" | "reprocess" | "import" | "email";

/**
 * Today: runs inline, or on a cron schedule.
 * Later (B2): pg-boss. ONLY THIS FILE CHANGES.
 */
export async function enqueue(job: JobName, payload: unknown): Promise<void> {
  await handlers[job](payload);
}

const handlers: Record<JobName, (payload: any) => Promise<void>> = {
  rollup: rollupRange,
  reprocess: reprocessMessages,
  import: notImplementedYet,
  email: notImplementedYet,
};
```

### The rule

**Never call a background task directly from a route or a service.** Always
`enqueue("rollup", { userId, from, to })`.

Backdated transactions (Feature 07) become `enqueue("rollup", …)` rather than an
`await rollupRange(…)`. Same behaviour today, one-file swap tomorrow.

---

## S3 · Inbound messages have a source

**Lands in:** step 16.1 · **Opens:** B3 Telegram, B4 CSV import · **Cost: 1 column**

### The problem

Without it, `raw_message` silently means "SMS". A Telegram bot then needs its own table,
its own dedupe logic, its own review queue and its own reprocess path — a second copy
of a pipeline you already built and tested.

### The seam

```ts
// apps/api/migrations/NNN_raw_message.ts  (NNN = the next free number)

.addColumn("source", "text", c => c.notNull().defaultTo("sms"))
// 'sms' | 'telegram' | 'csv' | 'manual'
```

And `parser_template` gains the same column, so a Telegram message body is parsed by
Telegram templates rather than being tried against bKash regexes.

### Why it pays

Every inbound channel then shares one pipeline:

```
anything inbound
  -> raw_message (source, sender, body, content_hash)   stored verbatim, deduped
  -> parse by templates for that source
  -> transaction, or the review queue
```

Adding a channel becomes "add templates", not "add a subsystem".

---

## S4 · Report shapes declare their currency

**Lands in:** Feature 07 (reports) · **Opens:** B6 multi-currency · **Cost: ~10 min**

### The problem

A report that returns bare `minor: number` fields is only meaningful if you already know
the currency. Adding it later changes a type in `packages/shared`, which ripples through
every chart, every table and every test on both sides.

### The seam

```ts
// packages/shared/src/reports.ts

export type MonthlyReport = {
  currency: Currency; // what these numbers are in
  rateDate: string | null; // null today. The rate date, once B6 exists
  cycleFrom: string;
  cycleTo: string;
  // ... everything else unchanged
};
```

Today `currency` is always `"BDT"` and `rateDate` is always `null`. The UI reads the
field instead of assuming, which is the entire point.

---

## S5 · A settings column on users

**Lands in:** step 4.4 · **Opens:** B5 email, B10 realtime, and every preference toggle
· **Cost: 1 column**

### The problem

Every new preference — notification choices, default account, chart style, week start —
is otherwise a migration, a type change and a deploy.

### The seam

```ts
// apps/api/migrations/001_users.ts

.addColumn("settings", "jsonb", c => c.notNull().defaultTo(sql`'{}'::jsonb`))
```

```ts
// packages/shared/src/types.ts

export type UserSettings = {
  locale?: "en" | "bn"; // FR-10.1. Missing means "en" (FR-10.6). Display only, so it belongs here
  defaultAccountId?: string;
  weekStartDay?: number; // 6 = Saturday. Bangladesh, not the world
  notifications?: { weeklyEmail?: boolean; budgetAlerts?: boolean };
};
```

### The rule

**Anything that changes a rule stays a real column.** `timezone`,
`budget_cycle_start_day` and `reporting_currency` affect how money is calculated, so
they are typed columns with constraints — not buried in JSON.

`settings` is for preferences only: things that change what the user _sees_, never what
the system _computes_.

---

## S6 · Every UI string goes through `t()`

**Lands in:** Feature 01 · **Opens:** FR-10 Bangla and English · **Cost: ~1 hour**

### The problem

A screen written with hard-coded text — `<button>Save</button>` — must be opened and
edited again to add a second language. By Feature 07 that is every component in the app.
This is exactly the kind of change a seam is for: cheap on day one, a week of tedious
edits later.

### The seam

```ts
// apps/web/src/i18n/index.ts — set up once, before the first real screen
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import en from "./en.json";
import bn from "./bn.json";

i18n.use(initReactI18next).init({
  resources: { en: { translation: en }, bn: { translation: bn } },
  lng: "en",
  fallbackLng: "en",
  interpolation: { escapeValue: false }, // React already escapes
});
```

```tsx
const { t } = useTranslation();
<button>{t("common.save")}</button>;
```

`bn.json` can stay a copy of `en.json` until Phase 20. The seam is the `t()` call, not
the translation.

### The rules

1. **Interface text goes through `t()`. User data never does** (FR-10.5). "Bazar" is the
   user's category name, not a key.
2. **Money and dates never go through `t()`.** They go through the one formatter from
   Feature 01, which takes the locale. `bn-BD` gives ১,০০,০০০.০০৳ with lakh grouping;
   `en-BD` gives BDT 100,000.00 with western grouping — pick deliberately (checked with
   Node 22, 2026-12-11).
3. **The API sends codes, not sentences.** Error `code` values (INTERFACES §2) are
   translated on the client: ``t(`errors.${code}`)``.

---

## What deliberately has no seam

Listed so the question does not get re-asked. These are all free to add later.

| Future item                | Why no seam                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Receipt photos (B7)        | New table, new endpoint. Nothing existing changes                                                                  |
| Full-text search (B8)      | `?q=` exists from Feature 03. Swap the internals, keep the contract                                                  |
| Email and alerts (B5)      | Covered by S5 plus two nullable columns                                                                            |
| Public API, webhooks (B11) | Purely additive                                                                                                    |
| Realtime (B10)             | SSE bolts on beside the existing API                                                                               |
| Household accounts (B9)    | Already covered — every query goes through a repository taking `userId` first, so it becomes a rename in one layer |
| Volume (B1)                | Already covered — cursor pagination from Feature 03                                                                  |
| Caching (B12)              | Should never be built speculatively. Measure first                                                                 |

Seven of twelve need nothing. That is the point: you are not carrying architecture for
features you may never build.
