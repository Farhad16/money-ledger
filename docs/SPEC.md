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
- Will I have enough for the big yearly costs — Eid, Qurbani, travel, insurance?

It works in Bangla and English.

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
- No subscription plans or payments. This is not a product with customers.
- No microservices. One API, one database (see `adr/0004`).

---

## 3. The six decisions

These explain _why_ the rules in section 4 exist. Do not "simplify" a rule without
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

**D6 — Plans are layers over the ledger.** A budget, a yearly plan, a pot target or a
schedule stores a _target_ or a _template_. It never holds money. Money only lives in
accounts, and actual figures always come from ledger entries. So a plan can be wrong,
deleted or rebuilt without touching a single balance. See `adr/0003`.

---

## 4. Business rules

These never bend. Breaking one silently corrupts financial data.

| Id       | Rule                                                                                                                      | Enforced where                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **BR-1** | Every transaction has at least two legs, and their amounts sum to exactly zero.                                           | `domain/ledger.ts` **and** a deferred constraint trigger in PostgreSQL |
| **BR-2** | Money is stored as an integer of minor units (poisha) with a currency code. Never a float.                                | Schema + the `Money` type                                              |
| **BR-3** | An account balance is `SUM(ledger_entry.amount_minor)`. It is never stored in a column.                                   | Query layer                                                            |
| **BR-4** | A posted transaction's amounts and accounts can never change. Corrections are reversals.                                  | API layer, `.strict()` on the patch schema                             |
| **BR-5** | Spending totals count only entries on accounts of type `expense`. Transfers can never appear.                             | Every report query                                                     |
| **BR-6** | A transaction cannot use the same account for two legs.                                                                   | `domain/ledger.ts`                                                     |
| **BR-7** | Every row belongs to one user. Every query filters by `userId`. Another user's row returns **404, never 403**.            | Repository layer                                                       |
| **BR-8** | Timestamps are stored UTC. The user's timezone and `budget_cycle_start_day` decide which day or month something falls in. | Schema + `domain/period.ts`                                            |

**On BR-5:** the filter is `account.type = 'expense'`. It is _not_ "money left an
account" — that would count every withdrawal, savings deposit and credit card payment
as spending. This single line is the difference between a real ledger and a broken one.

**On BR-7:** a 403 would confirm the row exists, which leaks information about another
user. "Not yours" and "not there" must be indistinguishable.

---

## 5. Functional requirements

### FR-1 Accounts

| Id     | Requirement                                                                                              | Passes when                                             |
| ------ | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| FR-1.1 | A new user gets a default chart of accounts.                                                             | Registering produces 15 accounts                        |
| FR-1.2 | User can create an account with a name and one of five types: asset, liability, income, expense, equity. | It appears in the list with a zero balance              |
| FR-1.3 | An asset account can be flagged as savings, reported apart from spendable money.                         | Reports show liquid and savings separately              |
| FR-1.4 | An account can be archived but never deleted while it has entries.                                       | Deleting a used account is refused with a clear message |
| FR-1.5 | Account names are unique per user.                                                                       | A duplicate name returns 409                            |

### FR-2 Recording money

| Id      | Requirement                                                                       | Passes when                                               |
| ------- | --------------------------------------------------------------------------------- | --------------------------------------------------------- |
| FR-2.1  | Record an expense: amount, date, category, which account paid, optional note.     | Two legs written in one database transaction              |
| FR-2.2  | Record income: amount, date, source, which account received it.                   | Asset rises, income account falls by the same amount      |
| FR-2.3  | Record a transfer between own accounts, with an optional fee leg.                 | Net worth unchanged; the fee alone counts as spending     |
| FR-2.4  | A withdrawal from bank to pocket is a transfer, not an expense.                   | The monthly spending total does not move                  |
| FR-2.5  | A card purchase raises the expense and raises what is owed on the card.           | Card balance goes negative by the purchase amount         |
| FR-2.6  | Paying the card bill is a transfer, not an expense.                               | Spending unchanged; the debt shrinks                      |
| FR-2.7  | An unbalanced transaction is rejected with a 400 and a clear reason.              | PostgreSQL also refuses it if the API is bypassed         |
| FR-2.8  | Reverse a transaction. The original stays, marked reversed, with a mirror posted. | Balances return to prior values; both rows remain visible |
| FR-2.9  | Only `description`, `categoryId` and `note` are editable on a posted transaction. | Sending `legs` in a PATCH is rejected, not ignored        |
| FR-2.10 | Quick-add: amount pad, six recent categories, save.                               | A cash expense is logged in under 10 seconds              |

### FR-3 Balances and net worth

| Id     | Requirement                                                          | Passes when                                                 |
| ------ | -------------------------------------------------------------------- | ----------------------------------------------------------- |
| FR-3.1 | Show the current balance of every account.                           | Matches the sum of that account's entries                   |
| FR-3.2 | Show net worth: assets plus liabilities, liabilities being negative. | One number, correct after any transaction                   |
| FR-3.3 | Show a balance as of a past date.                                    | Only entries on or before that date are counted             |
| FR-3.4 | Separate liquid money from savings.                                  | Savings-flagged accounts excluded from the spendable figure |

### FR-4 Reports

| Id     | Requirement                                                                                                                                    | Passes when                                                           |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| FR-4.1 | Daily: spent today by category, cash vs digital, month-to-date pace.                                                                           | Figures match the day's entries in the user's timezone                |
| FR-4.2 | Weekly: spend vs the four-week average, change per category, income, days with no entries.                                                     | Week runs Saturday to Friday                                          |
| FR-4.3 | Monthly: income by source, expenses by category vs last month, net saved, savings rate, net worth change, budget vs actual, unaccounted total. | `income − expense` equals the net worth change for the period         |
| FR-4.4 | A month is the calendar month, the 1st to the last day, in the user's timezone. | A purchase at 11:58 pm on 31 December in Dhaka belongs to December |
| FR-4.5 | Transfers are excluded from every spending figure.                                                                                             | A ৳3,000 withdrawal adds ৳0 to spending, proven by a test             |
| FR-4.6 | Three charts only: net worth over time, category vs last month, budget progress.                                                               | Each reads correctly in light and dark                                |
| FR-4.7 | Income history per source, month by month. Salary increments show here — there is no separate salary table.                                  | A raise from ৳80,000 to ৳90,000 shows as a step in the Salary line    |
| FR-4.8 | Yearly: income, spending and saved per month for the plan year, yearly plan vs actual, and the year-end forecast for each pot.                | Twelve monthly `income − expense` values add up to the year's figure  |

### FR-5 Categories and budgets

| Id     | Requirement                                                              | Passes when                                              |
| ------ | ------------------------------------------------------------------------ | -------------------------------------------------------- |
| FR-5.1 | Create, rename and archive categories.                                   | Existing transactions keep their category after a rename |
| FR-5.2 | A rule can auto-assign a category from text matching, in priority order. | "uber" always lands in Transport                         |
| FR-5.3 | A monthly budget can be set per category.                                | Reports show spent, remaining and percentage used        |
| FR-5.4 | A manual category choice always beats a rule.                            | Re-running rules never overwrites a human decision       |
| FR-5.5 | A category can have sub-categories, one level deep. A parent's total includes its children. | Food = Groceries + Eating out, in every report |
| FR-5.6 | A budget can be monthly or yearly.                                       | A yearly ৳40,000 Eid budget is compared against the plan year, not one month |
| FR-5.7 | A monthly budget can carry unspent money into the next month. The carried amount is computed, never stored (D2, D6). | ৳500 left in March makes April's available ৳500 higher |

> FR-5.3, FR-5.6 and FR-5.7 are now delivered by the monthly plan (FR-13): a budget is an
> allocation line of kind *spend*.

### FR-6 Cash truth

| Id     | Requirement                                                  | Passes when                                    |
| ------ | ------------------------------------------------------------ | ---------------------------------------------- |
| FR-6.1 | Enter the amount actually counted in your wallet.            | Stored as a balance assertion with a timestamp |
| FR-6.2 | Show the difference between counted and computed cash.       | Difference is exact, shown in taka             |
| FR-6.3 | Accept the difference, posting an adjustment to Unaccounted. | Cash balance then equals the counted amount    |
| FR-6.4 | Unaccounted totals appear in weekly and monthly reports.     | Never hidden, never silently absorbed          |

### FR-7 Account and data control

| Id     | Requirement                                          | Passes when                                                      |
| ------ | ---------------------------------------------------- | ---------------------------------------------------------------- |
| FR-7.1 | Register and log in with email and password.         | Password stored as an argon2 hash, never plain text              |
| FR-7.2 | Session survives a page refresh and expires safely.  | Short access token, rotating refresh token in an httpOnly cookie |
| FR-7.3 | A user can never read or change another user's data. | Requesting another user's transaction by id returns 404          |
| FR-7.4 | Export everything as JSON.                           | The file contains every account, transaction and entry           |
| FR-7.5 | Delete the account and all its data permanently.     | No row referencing that user survives                            |
| FR-7.6 | Reset a forgotten password through an emailed link.  | The link works once, expires in 30 minutes, and the reply is the same whether or not the email exists |
| FR-7.7 | Verify the email address after registering.          | An unverified email is shown as unverified; the link works once  |

### FR-8 SMS ingestion

| Id     | Requirement                                                                   | Passes when                                         |
| ------ | ----------------------------------------------------------------------------- | --------------------------------------------------- |
| FR-8.1 | A phone forwards SMS using a revocable device token.                          | The raw message is stored verbatim and kept forever |
| FR-8.2 | The same message sent many times creates one transaction.                     | Deduplicated by content hash and idempotency key    |
| FR-8.3 | Templates parse a message into amount, fee, balance, counterparty, reference. | Every template is covered by a fixture test         |
| FR-8.4 | An unparsed message goes to a review queue instead of being dropped.          | Nothing is ever silently lost                       |
| FR-8.5 | All stored messages can be re-parsed after a template is fixed.               | Reprocessing creates no duplicates                  |

### FR-9 Offline

| Id     | Requirement                                                             | Passes when                                       |
| ------ | ----------------------------------------------------------------------- | ------------------------------------------------- |
| FR-9.1 | The app installs to the home screen and opens without a browser bar.    | Chrome DevTools → Application → Manifest shows no installability errors |
| FR-9.2 | The app opens and shows last known balances with no network.            | Aeroplane mode, cold start, still usable          |
| FR-9.3 | A transaction can be recorded offline and syncs later, exactly once.    | Three offline entries post once each on reconnect |
| FR-9.4 | Unsent entries are always visible as pending, never shown as confirmed. | The header names the number waiting               |

### FR-10 Language

| Id      | Requirement                                                                                  | Passes when                                                          |
| ------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| FR-10.1 | Switch between Bangla and English from any screen. The choice is saved to the profile.       | Log in on a second device and it opens in the language you chose     |
| FR-10.2 | Amounts use the language's digits and grouping.                                              | Bangla shows ১,০০,০০০.০০৳; English shows the same amount in Latin digits |
| FR-10.3 | Amount inputs accept Bangla digits.                                                          | Typing ৫০০ saves 50000 poisha                                        |
| FR-10.4 | Dates and month names follow the language.                                                   | April 2027 shows as এপ্রিল ২০২৭ in Bangla                              |
| FR-10.5 | Account and category names are the user's own text and are never translated.                 | A category named "Bazar" stays "Bazar" in both languages             |
| FR-10.6 | **English is the default.** A new user, and every screen before login, starts in English; Bangla is one tap away and the choice is then saved (FR-10.1). | A fresh install opens in English; after switching to Bangla, the next login opens in Bangla |

### FR-11 Yearly planning

| Id      | Requirement                                                                                                          | Passes when                                                                  |
| ------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| FR-11.1 | An asset account can have **pots**: child asset accounts, one level deep. The parent shows its own balance plus its pots. | Bank ৳60,000 with Eid pot ৳20,000 shows ৳80,000 total, ৳60,000 free           |
| FR-11.2 | Moving money into or out of a pot is a transfer.                                                                     | Filling a pot adds ৳0 to spending (BR-5)                                     |
| FR-11.3 | A yearly plan lists planned big costs: name, category, amount, due month, and optionally the pot that pays for it.   | The plan shows each item's planned amount, actual spent and remaining        |
| FR-11.4 | Split one income (such as a bonus) across several pots in one action.                                                | One transaction: bonus income leg, one leg per pot, rest to the bank. Sums to zero |
| FR-11.5 | Each pot with a plan item shows whether it will be full by the due month at the current saving rate.                 | "Qurbani: ৳8,000 short by June at this rate"                                 |
| FR-11.6 | An emergency fund is a goal whose target is N months of average spending (N defaults to 6).                          | Target updates as average spending changes; progress shown on the dashboard |
| FR-11.7 | The plan year starts on the user's chosen month (January by default; July matches Bangladesh's fiscal year).         | With July start, the 2026–27 plan covers July 2026 to June 2027              |

### FR-12 Scheduled entries

| Id      | Requirement                                                                                            | Passes when                                                           |
| ------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| FR-12.1 | Declare a repeating entry — rent, salary, DPS — as a template with a frequency and next due date.       | It appears on the schedule list with its next date                    |
| FR-12.2 | A due entry is shown for confirmation. It is **never posted automatically.**                           | Nothing reaches the ledger until you confirm                          |
| FR-12.3 | Confirm posts a normal transaction (amount can be changed first). Skip moves the schedule on.          | Confirming twice for the same due date creates one transaction        |
| FR-12.4 | A series found by recurring detection (step 17.5) can become a schedule with one tap.                  | The new schedule copies the detected amount and gap                   |

### FR-13 Monthly plan and allocations

Every taka of income is given a job. A plan stores targets only (D6): what a line
*holds* is always computed from the ledger and the plan, never stored.

| Id       | Requirement | Passes when |
| -------- | ----------- | ----------- |
| FR-13.1  | A plan has **income lines** and **allocation lines**, in groups the user names. Any line can be added, renamed, re-amounted, moved to another group or archived. Names can be in any language. | A new line "বুয়া ৳2,000" appears in its group; an archived line keeps its history |
| FR-13.2  | An allocation line has a kind: **spend** (paid by expense categories), **fund** (builds up over months), **loan payment** (pays a loan, FR-14) or **saving** (moves money to an investment or savings account). | Filling a fund, paying a loan or saving adds ৳0 to spending (BR-5) |
| FR-13.3  | There is one **default plan**. Each month gets its own copy at its start. An edit applies to this month only, or to this month and the default. | Changing rent in March for "this month only" leaves April's rent unchanged |
| FR-13.4  | On the first open of a new month the app asks: **keep last month's plan**, **use the default**, or **edit**. Nothing changes until the user chooses. | Opening the app on 1 January shows the choice before the dashboard |
| FR-13.5  | **Every taka is assigned.** The plan shows expected income minus allocations as "unassigned". A month's plan is complete only at ৳0 unassigned. | Income ৳95,000, allocated ৳93,100: the plan shows "৳1,900 unassigned" and is marked incomplete |
| FR-13.6  | Income lines have **expected** and **received** amounts. The difference is shown, so the plan can be adjusted. | Expected ৳5,000 freelance, received ৳0: the plan shows "৳5,000 not received yet" |
| FR-13.7  | Every expense is drawn from one allocation line: by default the line its category belongs to, or any other line the user picks. | Food paid "from the buffer" lowers the buffer, not Food |
| FR-13.8  | A line's **available** = carried in + allocated this month − used this month. Whatever is left **carries forward** to the next month, every month. Computed, never stored (D6). | Food ৳10,000, used ৳8,000: January's Food starts with ৳2,000 carried in |
| FR-13.9  | A line can go below zero. The overspend is never hidden: it carries forward as a minus. The month-start check (FR-13.4) lists every negative line and offers to cover it from another line or from the new month's allocation. | Food −৳1,000 in December shows in the January check with "cover from…" |
| FR-13.10 | Money can be **moved between any two lines**, fund to fund included, at any time. A **reason is required**. A move is a plan change, never a transaction: no account balance changes. | Moving ৳1,000 from the buffer to Health with the reason "Doctor visit" changes both lines' available, and no balance |
| FR-13.11 | Each line has a **note** per month. Last month's notes show in the month-start check. | "Paid ৳1,000 of food by credit card" written in December shows on 1 January |
| FR-13.12 | Funds are tracked without separate accounts. The dashboard shows the total held by all lines against the money in accounts; the rest is "money not in any line". Pots (FR-11.1) stay optional, for money kept physically apart. | All money in one bank account, yet Travel shows ৳20,000 and Emergency ৳72,000 |
| FR-13.13 | A month that has ended is **read-only**. Only its notes can still be edited. | December's allocations cannot be changed in January |
| FR-13.14 | The **dashboard** is the first screen: total money; unassigned; every line's allocated, used and available, by group; spent this week, month and year; lines at 90% or more and lines below zero marked. | Opening the app shows the dashboard, with Food at 91% in red |
| FR-13.15 | Every move is kept in a **history**: date, from, to, amount and reason. It shows on the plan for the month and on each line. A move is never edited or deleted; a mistake is fixed by a move back, with its own reason. | The history lists "14 Dec · ৳1,000 · বাফার → স্বাস্থ্য ফান্ড · Doctor visit" |

### FR-14 Loans and money lent

| Id      | Requirement | Passes when |
| ------- | ----------- | ----------- |
| FR-14.1 | Record money **you owe**: borrowed from a person, a bank loan, an EMI, or other. Name, lender, amount, start date; optional interest rate, EMI amount, due day and end date. Each is a liability account. | A ৳3,00,000 bank loan shows as ৳3,00,000 owed and lowers net worth |
| FR-14.2 | Record money **you lent**: person, amount, date, expected return date. Each is an asset account. | Lending ৳8,000 moves it from Bank to "Lent to colleague"; net worth is unchanged |
| FR-14.3 | **Pay** a loan or **receive** money back from any account. A payment can be split into principal and interest: principal lowers the loan, only interest counts as spending (BR-5). | A ৳10,000 EMI with ৳2,600 interest adds ৳2,600 to spending |
| FR-14.4 | Each loan shows the original amount, paid so far, remaining, next due date, every payment, and the payoff month at the current EMI. | 14 of 36 EMIs paid shows "22 left · paid off in October 2028" |
| FR-14.5 | An EMI creates a schedule entry (FR-12): due dates are reminders, confirmed by the user, never posted automatically. | On 5 January the EMI waits for confirmation |
| FR-14.6 | A loan payment can be an allocation line (FR-13.2, kind *loan payment*). | Paying the EMI uses up the "ঋণ শোধ" line |

---

## 6. Non-functional requirements

| Id    | Requirement                                                                      |
| ----- | -------------------------------------------------------------------------------- |
| NFR-1 | Any one-month report returns in under 300 ms with two years of data.             |
| NFR-2 | All traffic over HTTPS. No token or personal data ever written to a log.         |
| NFR-3 | Daily automated database backup, and a restore proven to work at least once.     |
| NFR-4 | 100% test coverage of the money domain. Every API route has an integration test. |
| NFR-5 | Deploy is automatic on merge to main, and rolling back takes one command.        |
| NFR-6 | Running cost stays near zero: free tiers until Phase 22, then one small VPS (about $5/month). Learning clusters in Phase 24 are destroyed after use. |
| NFR-7 | Usable one-handed on a phone. Quick-add is one tap from opening the app.         |
| NFR-8 | Errors reach Sentry with a request id that matches the server log.               |
| NFR-9 | Every user-visible string comes from a translation file (`en`, `bn`). CI fails if a key exists in one language and not the other. |

---

## 7. Using the ids

A requirement nobody references is decoration. Tie each one to the code in three places:

| Place            | Format                   | Example                                                        |
| ---------------- | ------------------------ | -------------------------------------------------------------- |
| Type or function | comment carrying the id  | `/** BR-1: legs sum to zero */`                                |
| Test             | id in the describe block | `describe("FR-2.4", () => it("a withdrawal is not spending"))` |
| Commit           | id in the body           | `feat(ledger): post transfers` … `Implements FR-2.3, FR-2.4.`  |

Then one command shows you all three:

```bash
grep -rn "FR-2.4" .
```
