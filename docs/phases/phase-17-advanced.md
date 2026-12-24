# Phase 17 — Advanced Features

**Duration:** open ended · **Week 19+** · **7 steps**

The features that turn a correct ledger into something that tells you things. Build them in this order — each one depends on the one before.

**Done when:** Not a phase with an end. Pick one when you want it, and only when the thing underneath it is solid.

**Tools introduced:** matching algorithms, reconciliation, forecasting, multi-tenancy

> **Order.** This phase now comes after Feature 12 (yearly planning, pots, schedules — the old
> Phase 20). Some steps here were already built by features; each says so.

---

## 17.1 Transfer matching

**Why:** One real transfer produces two SMS. Without matching, the app records ৳2,000 of movement where ৳1,000 happened.

**Learn this:** Score candidate pairs, auto-merge above a high threshold, and ask the user about the rest. Never auto-merge on a weak score — a wrong merge is harder to notice than a missed one.

**File:** `packages/shared/src/domain/transferMatch.ts`

```ts
// candidates: two transactions, opposite sign, different accounts, unmerged
export function score(a: Txn, b: Txn): number {
  let s = 0;
  if (Math.abs(a.amount) === Math.abs(b.amount)) s += 0.5;
  else if (withinPercent(a.amount, b.amount, 3)) s += 0.3; // a fee was taken

  const minutes = Math.abs(a.at - b.at) / 60000;
  if (minutes <= 2) s += 0.3;
  else if (minutes <= 15) s += 0.2;
  else if (minutes <= 60) s += 0.1;

  if (a.accountId !== b.accountId) s += 0.2;
  return s; // >= 0.9 auto-merge, 0.6-0.9 ask, below that leave alone
}
```

**Check it works:** Move money from bKash to your bank — the app shows one transfer, not two transactions

---

## 17.2 Fee legs

> **Already built in Feature 02** (FR-2.3: a transfer with an optional fee leg). Here, only use
> it when 17.1 merges two SMS into one transfer: the difference between the amounts becomes the
> fee leg.

**Why:** A cash-out fee is real spending, and it is the only part of a transfer that is.

**Learn this:** Three legs — source down by the total, destination up by the amount, fee expense up by the difference. The legs still sum to zero, so nothing about the ledger changes, only the shape of one transaction.

**What a bKash cash-out actually is:**

```
bKash          -1,018.50      what actually left
Bank           +1,000.00      what actually arrived
Fees (expense)    +18.50      the only part that is spending
                 ─────────
                      0.00
```

**Check it works:** The monthly report shows ৳18.50 of fees and ৳0 of transfers

---

## 17.3 Reconciliation and cash counting

> **Already built in Feature 08** (Count your cash, FR-6.1–6.4). Skip this step; it stays as
> the source material Feature 08 was written from.

**Why:** FR-6. Cash spending is invisible. This is how the ledger stays honest about what it does not know.

**Learn this:** Never silently adjust a balance. The gap becomes a visible Unaccounted expense, so you can see how much of your tracking is guesswork.

**File:** `apps/api/src/services/reconcileService.ts`

```ts
async function count(userId: string, accountId: string, countedMinor: number) {
  const computed = await accountRepo.balance(userId, accountId);
  const difference = countedMinor - computed;

  await balanceAssertionRepo.create(userId, accountId, countedMinor);

  if (difference === 0) return { difference: 0, adjustmentId: null };

  // post it visibly: never adjust a balance in place
  const adj = await transactionService.create(userId, {
    kind: "adjustment",
    description: "Cash count adjustment",
    legs: [
      { accountId, amountMinor: difference },
      { accountId: unaccountedId, amountMinor: -difference },
    ],
  });

  return { difference, adjustmentId: adj.id };
}
```

**Check it works:** Count your wallet, enter the number — the balance becomes exactly right and the gap appears in the report

---

## 17.4 Savings goals

**Why:** "How much have I saved" is a weak question. "Am I on track" is a useful one.

**Learn this:** A goal is a thin layer over an account you already have. Do not build a separate savings system — the balance is already correct, you are only adding a target and a date.

**Already started:** step 20.1 (Feature 12) created `savings_goal` for the emergency fund, and
the monthly plan's **fund** lines (FR-13.2, FR-13.12) already show money building up toward a
target. The table already has `target_date`, so this step needs **no migration**: it adds only
the derived numbers below to `GET /goals`. A goal points at a pot account or at a fund line
(`plan_line_id`) — never a second copy of the same money.

```
savings_goal(id, user_id, account_id, name, target_minor, target_date)

// derived, never stored:
//   progress        = balance(account) / target_minor
//   neededPerMonth  = (target - balance) / monthsRemaining
//   onTrack         = averageMonthlyDeposit >= neededPerMonth
```

**Check it works:** A goal shows progress, the monthly amount needed, and whether you are ahead or behind

**Earlier:** Feature 12 (the old Phase 20) built pots (FR-11.1), which give a goal its own account, and the emergency fund (FR-11.6), a goal whose target follows your spending.

---

## 17.5 Recurring payment detection

**Why:** Found from your data, not declared by you. Declaring things is work; finding them is a feature.

**Learn this:** Group by a signature — similar counterparty, similar amount — then look at the gaps between dates. Three occurrences roughly a month apart is a monthly series.

**File:** `packages/shared/src/domain/recurring.ts`

```
signature: normalised description + amount rounded to the nearest 50 taka

for each signature with 3 or more occurrences:
  gaps = diffs between consecutive dates
  if every gap is 28-32 days  -> monthly
  if every gap is 6-8 days    -> weekly
  confidence = 1 - (stdDev(gaps) / mean(gaps))
  nextExpectedAt = lastDate + mean(gaps)
```

**Check it works:** Your internet bill is detected after three months without you telling the app anything

**Now add FR-12.4:** schedules exist since Feature 12, so turn a detected series into a schedule with one tap here. Step 20.9 describes `scheduleFromSeries`; it posts to `POST /schedules`.

---

## 17.6 Cash-flow forecast

**Why:** The most useful question a money app can answer: will I make it to payday?

**Learn this:** Keep it simple and honest. Current balance, minus known recurring payments due before payday, minus your average daily discretionary spend. Show it as a range, not a single confident number.

```
projected = currentLiquid
          - sum(recurring due before next salary)
          - (averageDailyDiscretionary × daysUntilSalary)

Show it as a range: ±20% on the discretionary part.
A single precise figure would be a lie.
```

**Check it works:** The projection for a past month is within about 15% of what actually happened

---

## 17.7 Household accounts

**Why:** The single best resume feature in the list. Multi-tenancy, roles and invitations are what real B2B software is made of.

**Learn this:** This is a genuine architectural change — rows move from belonging to a _user_ to belonging to a _household_, with users as members holding roles. Do it as a migration with a backfill, and do not attempt it until everything else is stable.

```
household(id, name, created_at)
household_member(household_id, user_id, role)   // owner | member | viewer
invitation(id, household_id, email, token_hash, expires_at, accepted_at)

every table gains household_id

BR-7 becomes: every query filters by household_id,
              and membership is checked in one middleware

backfill: one household per existing user, they are its owner

permission rules:
  owner   everything, including removing members
  member  read and write transactions
  viewer  read only, no writes at all
```

**Check it works:** A viewer cannot post a transaction, a member can, and neither can see another household's data

**Next:** If you build this, write it up. "I migrated a single-tenant app to multi-tenant with zero downtime" is a real interview story.
