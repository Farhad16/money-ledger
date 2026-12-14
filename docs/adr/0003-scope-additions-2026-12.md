# 0003 — Add Bangla/English, yearly planning and scheduled entries

**Status:** Accepted
**Date:** 2026-12-11

## Context

A review against a wider requirements list found five real needs the spec did not cover:

1. The app should work in **Bangla and English**.
2. **Yearly costs** — Eid shopping, Qurbani, travel, insurance — need money set aside
   across the year, often from a **bonus**.
3. **Regular entries** — rent, salary, DPS (monthly deposit scheme) — should not need
   typing from memory every month.
4. Categories need **one level of sub-categories**, and budgets need **yearly** amounts
   and optional **carry-forward** of unspent money.
5. **Salary increment history** and an **emergency fund** target.

## Decision

Add them as FR-4.7, FR-4.8, FR-5.5–5.7, FR-10, FR-11, FR-12 and NFR-9 in `SPEC.md`,
following one principle, **D6: plans are layers over the ledger**. A plan, pot, budget
or schedule stores a target or a template. It never holds money. Money only lives in
accounts, so every balance rule (BR-1 to BR-5) keeps working unchanged.

Specific choices:

- **Pots are child accounts**, not a new system. "Eid pot" is an asset account whose
  parent is "City Bank". Moving money into it is a transfer, so it never counts as
  spending (BR-5). A bonus split across pots is one transaction with many legs.
- **Salary history is a report**, not a table. The income entries already hold it.
- **Scheduled entries are never posted automatically.** They appear as "due" and you
  confirm with one tap, because a wrong amount posted silently is worse than a missing one.
- **Translations are a seam (S6), set up in Phase 8**, before screens exist. Adding them
  later means touching every component.

## Still not doing

Investment prices, loans with schedules, multi-currency, shared households, paid plans
(subscriptions). They stay in `SPEC.md` §2 and `BACKLOG.md`.

## Consequences

- New Phase 20 builds the planning features. Only S6 (translations) lands earlier.
- New columns: `account.parent_id`, `users.year_start_month`. New tables: `plan_item`,
  `schedule`.

## Revisit when

Pots make reconciliation against a real bank statement confusing. Then consider showing
pots as "earmarks" inside one account instead of child accounts.
