# Prototype — the target for each feature

The clickable prototype shows what every v0.1 screen should look like and do:
https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y

It is the **goal** for each feature. Open the feature's screens before Step 1 (Spec and UI)
and again before Step 8 (Done). A feature is done when the real screens do what the
prototype shows — or when the difference is written down below, with the reason.

- Sample data only. Names and amounts are examples.
- Phone screens are 390 × 844. Desktop screens are 1440 wide.
- Press **Play** on a screen to click through it. Links below open one screen.

**If the design changes while you build:** change the prototype too, or add a line under
the feature's "Changed while building". Never let the two drift silently.

---

## All features — screen states

[Empty, loading, error, offline](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-States)

- **Empty:** a new user sees ৳0 and one clear action, "Record your first transaction".
- **Loading:** grey shapes hold the layout. No spinner over the whole screen.
- **Error:** "Can't reach the server. Check your connection." plus **Try again**.
- **Offline:** a banner; looking works, saving is disabled until Feature 11.

---

## F01 — Accounts and balances

Phone: [Home](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Main) ·
[Home, dark](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-HomeDark) ·
[Home, বাংলা](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-HomeBangla) ·
[Accounts](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Accounts) ·
[Account detail](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-AccountDetail) ·
[Add account](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-AddAccount)
Desktop: [Home](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopHome) ·
[Accounts](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopAccounts)

The screens must:

- Show **net worth** = every account added up, card debt as a minus (FR-3.1).
- Show **spendable** and **savings** apart; savings never count as spendable (FR-3.4).
- Group accounts: cash and mobile wallets, bank, savings, "you owe".
- Show an account's balance **on any date** you pick (FR-3.2), with the balance after each entry.
- Add an account: kind (cash, mobile wallet, bank, credit card), name, money in it today,
  "this is savings". Errors: empty name, a name already used.
- Say plainly that a balance is the sum of entries, never typed in (BR-3).
- Work in English and Bangla (S6) and in light and dark.

Changed while building: —

---

## F02 — Record money and quick-add

Phone: [Record money](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Record) ·
[Quick-add cash](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-QuickAdd)
Desktop: [Record money](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopRecord)

The screens must:

- Switch between **Expense**, **Income** and **Transfer**; the fields follow the kind.
- Show the ledger entries that will be written, and that they total ৳0 (BR-1).
- Say a transfer is **not spending** (BR-5), and refuse the same account twice (BR-6).
- Keep Save disabled until the amount is above zero.
- Quick-add cash in about two taps: amount pad, one category, Save, with **Undo**.

Changed while building: —

---

## F03 — Transaction list, detail, edit labels, reverse

Phone: [Transactions](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Transactions) ·
[Transaction detail](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-TransactionDetail)
Desktop: [Transactions](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopTransactions)

The screens must:

- Group by day; search by description or category; filter All, Expenses, Income, Transfers.
- Show "Nothing matches" with **Clear search** when a filter finds nothing.
- Load older transactions on request (cursor pagination).
- Detail shows the ledger entries. Only the description and note can be edited (BR-4).
- **Reverse** asks first, then adds a reversing transaction; both stay in history.

Changed while building: —

---

## F04 — Register, log in, log out

Phone: [Log in](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Login) ·
[Register](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Register)
Desktop: [Log in and register](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopAuth)

The screens must:

- Use the exact copy in `docs/features/04-login.md`, F04.1.
- Log in errors: "Email or password is wrong." (one message for both), too many attempts,
  offline, and the "Your session expired" notice. (Tweaks on the Log in screen shows each.)
- Register: a live counter for the 15-character minimum, and "An account with this email
  already exists. Log in instead?"
- Show / Hide on the password field.
- Log out from Home.

Changed while building: —

---

## F04b — Password reset and email verification

Phone: [Forgot password](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-ForgotPassword) ·
[Verify email](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-VerifyEmail)
Desktop: inside [Log in and register](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopAuth)

The screens must:

- Reply the same whether or not the email has an account (FR-7.6).
- Say the link works once and expires in 30 minutes; a new password logs out other devices.
- Let a new user continue before verifying; resend has a 60-second wait (FR-7.7).

Changed while building: —

---

## F06 — Monthly plan and allocations (v0.2)

Phone: [Monthly plan](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Plan) · [New month check-in](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-MonthStart)
Desktop: [Monthly plan](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopPlan)

Built from your own 20 plan rows (FR-13). The screens must:

- Show income lines with **expected** and **received**, and "৳X not received yet".
- Show every line's allocated amount as an editable field, grouped as you named them;
  add a line to any group.
- Show **unassigned** live: "৳1,900 unassigned", "Every taka has a job" at ৳0, or
  "Over-allocated by ৳X".
- Save for **this month only** or **this month and the default plan**.
- **Move money** between any two lines, fund to fund included. The reason is required; Move
  stays disabled until it is filled. No account balance changes (FR-13.10).
- A **history** of this month's moves: date, from → to, amount, reason (FR-13.15).
- On the first open of a month: December's summary, every line **below zero** with its
  note and a "cover it" choice (from next month's own line, from the buffer, or leave it as a
  minus), then **keep last month's plan / use the default / edit**. A food overspend paid
  by card moves the ৳1,000 to a card-payment line.

Changed while building: —

---

## F07 — Dashboard (v0.2 first screen)

Phone: [Dashboard](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Dashboard)
Desktop: [Dashboard](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopDashboard)

The screens must (FR-13.14):

- Show total money in accounts, how much is held in lines, and "not in any line".
- Show the unassigned amount with a link to the plan.
- Show spent this week, this month and this year; saving and loan payments not counted.
- List every line by group: carried in, allocated, used, available, a bar of used vs plan.
- Mark lines at 90% or more and lines below zero, in a "Needs attention" list.
- Desktop also lists the funds being built and a loans summary.

Changed while building: —

---

## F07 — Reports (v0.2)

Phone: [Reports](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Reports)
Desktop: [Reports](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopReports)

The screens must:

- Switch **Daily**, **Weekly** (Saturday to Friday) and **Monthly**; spent and earned follow.
- Count spending from expense accounts only; cash outs and moves to savings are not spending (BR-5).
- Show the three charts of FR-4.6:
  - **Net worth over time**, as a line by month, with the change since the first month.
  - **Spending by category**, this month against last month, as paired bars with amounts.
  - **Budget progress**, each budget as a bar with a "today" marker, red when 90% is used.
- Give every chart a text label (`aria-label`) that states what it shows.
- Read correctly in light and dark (dark not drawn yet).

Changed while building: —

---

## F07b — Loans and money lent (v0.2)

Phone: [Loans](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-Loans)
Desktop: [Loans](https://claude.ai/artifact/BdQYjPBnFTGcwKQdox7g9Y#artboard-DesktopLoans)

The screens must (FR-14):

- Show **I owe** and **Owed to me** with totals.
- Each loan: kind, remaining, progress paid, next due date; open it for details and payments.
- **Record a payment** (or money received) from an account. A bank loan payment splits into
  principal and interest; the screen says only the interest counts as spending.
- Getting lent money back is not income.

Changed while building: —

---

## Later features

Other v0.2 screens (Features 05, 06, 08, 09) come in prototype pass 2; Features 10–12 in pass 3.
