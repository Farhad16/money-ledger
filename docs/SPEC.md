# Money Ledger — Specification

The rules this software must follow. Every id here is referenced by code, tests and
commit messages, so `grep -r "FR-2.4" .` finds the rule, the implementation and the
test together.

**Id types:** `BR` business rule — a law the data always obeys, everywhere.
`FR` functional requirement — something the app does. `NFR` non-functional
requirement — a quality, not a feature.

---

## 1. What this is

A personal double-entry money ledger for Bangladesh. Money is scattered across bKash,
Nagad, a bank account, a card and cash in a pocket, and no app shows the whole picture.
Cash shows nothing at all.

It answers three questions correctly:

- How much money do I have in total, right now?
- Where did it go last month, by purpose?
- Am I actually saving, or just moving money between my own pockets?

Most apps get the third one wrong: they count a cash withdrawal as spending, so their
reports are simply false.

**Who it is for:** one person — you. Later, possibly a family member with their own
private data. It is not a household budget app, not business accounting, and not a
product with customers.

---

## 2. Non-goals

Saying no early is what keeps a solo project finishable. **Re-read this before adding
anything.**

- No investment tracking, stock prices, or loan amortisation schedules.
- No bank API integration. Bangladesh has no open banking; SMS is the only real input.
- No multi-currency. BDT only — though the currency column exists so it stays possible.
- No shared or family accounts in the first year.
- No AI categorisation. Rules plus your own corrections are enough and cost nothing to run.
- No native mobile rewrite. A PWA, optionally wrapped in Capacitor, is enough.
- No social features, no sharing, no leaderboards, no streak gamification.

---

## 3. The five decisions

These explain *why* the rules in section 4 exist. Do not "simplify" a rule without
reading the decision behind it.

**D1 — Double-entry, always.** Every transaction moves money between two or more
accounts and the legs sum to zero. This is why a withdrawal can never be counted as
spending, and why the books can be checked: the sum of every entry in the system is
always exactly zero.

**D2 — Balances are derived, never stored.** A balance is the sum of its entries. A
stored number can silently be wrong and you would never know. A computed one cannot be
wrong if the entries are right.

**D3 — Financial records are append-only.** You never edit an amount. A mistake is
corrected with a reversing transaction, so history stays true and auditable. Category
and note can be edited freely — those are labels, not money.

**D4 — Unaccounted money is shown, not hidden.** When counted cash disagrees with the
ledger, the difference is posted to a visible "Unaccounted" expense account and appears
in reports. An honest gap beats a pretty lie: if it is ৳300 you are tracking well, and
if it is ৳6,000 you need to know that.

**D5 — SMS is an accelerator, not the foundation.** Manual entry works completely on
its own. SMS parsing is added later and can fail without breaking anything.

---

## 4. Business rules

These never bend. Breaking one silently corrupts financial data.

| Id | Rule | Enforced where |
| --- | --- | --- |
| **BR-1** | Every transaction has at least two legs, and their amounts sum to exactly zero. | `domain/ledger.ts` **and** a deferred constraint trigger in PostgreSQL |
| **BR-2** | Money is stored as an integer of minor units (poisha) with a currency code. Never a float. | Schema + the `Money` type |
| **BR-3** | An account balance is `SUM(ledger_entry.amount_minor)`. It is never stored in a column. | Query layer |
| **BR-4** | A posted transaction's amounts and accounts can never change. Corrections are reversals. | API layer, `.strict()` on the patch schema |
| **BR-5** | Spending totals count only entries on accounts of type `expense`. Transfers can never appear. | Every report query |
| **BR-6** | A transaction cannot use the same account for two legs. | `domain/ledger.ts` |
| **BR-7** | Every row belongs to one user. Every query filters by `userId`. Another user's row returns **404, never 403**. | Repository layer |
| **BR-8** | Timestamps are stored UTC. The user's timezone and `budget_cycle_start_day` decide which day or month something falls in. | Schema + `domain/period.ts` |

**On BR-5:** the filter is `account.type = 'expense'`. It is *not* "money left an
account" — that would count every withdrawal, savings deposit and credit card payment
as spending. This single line is the difference between a real ledger and a broken one.

**On BR-7:** a 403 would confirm the row exists, which leaks information about another
user. "Not yours" and "not there" must be indistinguishable.

---

## 5. Functional requirements

### FR-1 Accounts

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-1.1 | A new user gets a default chart of accounts. | Registering produces 15 accounts |
| FR-1.2 | User can create an account with a name and one of five types: asset, liability, income, expense, equity. | It appears in the list with a zero balance |
| FR-1.3 | An asset account can be flagged as savings, reported apart from spendable money. | Reports show liquid and savings separately |
| FR-1.4 | An account can be archived but never deleted while it has entries. | Deleting a used account is refused with a clear message |
| FR-1.5 | Account names are unique per user. | A duplicate name returns 409 |

### FR-2 Recording money

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-2.1 | Record an expense: amount, date, category, which account paid, optional note. | Two legs written in one database transaction |
| FR-2.2 | Record income: amount, date, source, which account received it. | Asset rises, income account falls by the same amount |
| FR-2.3 | Record a transfer between own accounts, with an optional fee leg. | Net worth unchanged; the fee alone counts as spending |
| FR-2.4 | A withdrawal from bank to pocket is a transfer, not an expense. | The monthly spending total does not move |
| FR-2.5 | A card purchase raises the expense and raises what is owed on the card. | Card balance goes negative by the purchase amount |
| FR-2.6 | Paying the card bill is a transfer, not an expense. | Spending unchanged; the debt shrinks |
| FR-2.7 | An unbalanced transaction is rejected with a 400 and a clear reason. | PostgreSQL also refuses it if the API is bypassed |
| FR-2.8 | Reverse a transaction. The original stays, marked reversed, with a mirror posted. | Balances return to prior values; both rows remain visible |
| FR-2.9 | Only `description`, `categoryId` and `note` are editable on a posted transaction. | Sending `legs` in a PATCH is rejected, not ignored |
| FR-2.10 | Quick-add: amount pad, six recent categories, save. | A cash expense is logged in under 10 seconds |

### FR-3 Balances and net worth

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-3.1 | Show the current balance of every account. | Matches the sum of that account's entries |
| FR-3.2 | Show net worth: assets plus liabilities, liabilities being negative. | One number, correct after any transaction |
| FR-3.3 | Show a balance as of a past date. | Only entries on or before that date are counted |
| FR-3.4 | Separate liquid money from savings. | Savings-flagged accounts excluded from the spendable figure |

### FR-4 Reports

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-4.1 | Daily: spent today by category, cash vs digital, month-to-date pace. | Figures match the day's entries in the user's timezone |
| FR-4.2 | Weekly: spend vs the four-week average, change per category, income, days with no entries. | Week runs Saturday to Friday |
| FR-4.3 | Monthly: income by source, expenses by category vs last month, net saved, savings rate, net worth change, budget vs actual, unaccounted total. | `income − expense` equals the net worth change for the period |
| FR-4.4 | The month follows the user's budget cycle start day, not always the 1st. | With start day 7, a purchase on the 3rd belongs to the previous cycle |
| FR-4.5 | Transfers are excluded from every spending figure. | A ৳3,000 withdrawal adds ৳0 to spending, proven by a test |
| FR-4.6 | Three charts only: net worth over time, category vs last month, budget progress. | Each reads correctly in light and dark |

### FR-5 Categories and budgets

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-5.1 | Create, rename and archive categories. | Existing transactions keep their category after a rename |
| FR-5.2 | A rule can auto-assign a category from text matching, in priority order. | "uber" always lands in Transport |
| FR-5.3 | A monthly budget can be set per category. | Reports show spent, remaining and percentage used |
| FR-5.4 | A manual category choice always beats a rule. | Re-running rules never overwrites a human decision |

### FR-6 Cash truth

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-6.1 | Enter the amount actually counted in your wallet. | Stored as a balance assertion with a timestamp |
| FR-6.2 | Show the difference between counted and computed cash. | Difference is exact, shown in taka |
| FR-6.3 | Accept the difference, posting an adjustment to Unaccounted. | Cash balance then equals the counted amount |
| FR-6.4 | Unaccounted totals appear in weekly and monthly reports. | Never hidden, never silently absorbed |

### FR-7 Account and data control

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-7.1 | Register and log in with email and password. | Password stored as an argon2 hash, never plain text |
| FR-7.2 | Session survives a page refresh and expires safely. | Short access token, rotating refresh token in an httpOnly cookie |
| FR-7.3 | A user can never read or change another user's data. | Requesting another user's transaction by id returns 404 |
| FR-7.4 | Export everything as JSON. | The file contains every account, transaction and entry |
| FR-7.5 | Delete the account and all its data permanently. | No row referencing that user survives |

### FR-8 SMS ingestion

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-8.1 | A phone forwards SMS using a revocable device token. | The raw message is stored verbatim and kept forever |
| FR-8.2 | The same message sent many times creates one transaction. | Deduplicated by content hash and idempotency key |
| FR-8.3 | Templates parse a message into amount, fee, balance, counterparty, reference. | Every template is covered by a fixture test |
| FR-8.4 | An unparsed message goes to a review queue instead of being dropped. | Nothing is ever silently lost |
| FR-8.5 | All stored messages can be re-parsed after a template is fixed. | Reprocessing creates no duplicates |

### FR-9 Offline

| Id | Requirement | Passes when |
| --- | --- | --- |
| FR-9.1 | The app installs to the home screen and opens without a browser bar. | Lighthouse reports it as installable |
| FR-9.2 | The app opens and shows last known balances with no network. | Aeroplane mode, cold start, still usable |
| FR-9.3 | A transaction can be recorded offline and syncs later, exactly once. | Three offline entries post once each on reconnect |
| FR-9.4 | Unsent entries are always visible as pending, never shown as confirmed. | The header names the number waiting |

---

## 6. Non-functional requirements

| Id | Requirement |
| --- | --- |
| NFR-1 | Any one-month report returns in under 300 ms with two years of data. |
| NFR-2 | All traffic over HTTPS. No token or personal data ever written to a log. |
| NFR-3 | Daily automated database backup, and a restore proven to work at least once. |
| NFR-4 | 100% test coverage of the money domain. Every API route has an integration test. |
| NFR-5 | Deploy is automatic on merge to main, and rolling back takes one command. |
| NFR-6 | Total running cost stays at zero or near zero on free tiers. |
| NFR-7 | Usable one-handed on a phone. Quick-add is one tap from opening the app. |
| NFR-8 | Errors reach Sentry with a request id that matches the server log. |

---

## 7. Using the ids

A requirement nobody references is decoration. Tie each one to the code in three places:

| Place | Format | Example |
| --- | --- | --- |
| Type or function | comment carrying the id | `/** BR-1: legs sum to zero */` |
| Test | id in the describe block | `describe("FR-2.4", () => it("a withdrawal is not spending"))` |
| Commit | id in the body | `feat(ledger): post transfers` … `Implements FR-2.3, FR-2.4.` |

Then one command shows you all three:

```bash
grep -rn "FR-2.4" .
```
