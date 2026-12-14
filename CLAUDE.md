# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A personal double-entry money ledger for Bangladesh. Every taka in and out — bKash,
Nagad, bank, card, cash in pocket — recorded correctly, then reported daily, weekly
and monthly.

It is also a learning project. The person building it is a mid-level frontend engineer
learning backend. **Explain the why, not just the how**, and prefer the simple option
that teaches something over the clever option that hides it.

---

## The gate: read before you write

**Before writing any code, read `docs/SPEC.md` and `docs/INTERFACES.md`.**
Then say in one line which requirement ids the work implements.

| The work touches                 | Read first                                                      |
| -------------------------------- | --------------------------------------------------------------- |
| Anything at all                  | `docs/SPEC.md` (the rules), `docs/INTERFACES.md` (the shapes)   |
| A feature (after Phase 5)        | `docs/features/NN-*.md` — the 8 steps, spec to deploy           |
| A screen or component            | Step 1 of its feature file and its prototype screens (`docs/PROTOTYPE.md`) — do not invent layout |
| A specific build step            | The feature file, or `docs/phases/phase-NN-*.md` for foundation and infra |
| Why something is the way it is   | `docs/SPEC.md` §3 (the six decisions), then `docs/adr/`         |
| Scope, or "should we add X"      | `docs/SPEC.md` §2 — the non-goals, then `docs/BACKLOG.md`       |
| A decision that looks over-built | `docs/SEAMS.md` — it may be a deliberate seam                   |
| A screen's text                  | `apps/web/src/i18n/` — never hard-code UI text (S6, NFR-9)      |

If a spec is missing, wrong, or ambiguous: **say so and stop.** Do not quietly guess
and do not invent a shape. A wrong guess costs more than a question.

---

## Non-negotiable rules

These come from `docs/SPEC.md` §4. They are repeated here because breaking one silently
corrupts financial data.

- **BR-1** Every transaction has at least two legs and they sum to exactly zero.
  Enforced in `packages/shared/src/domain/ledger.ts` **and** by a deferred constraint
  trigger in PostgreSQL. Never bypass either.
- **BR-2** Money is `BIGINT` minor units (poisha) plus a currency code.
  **Never a float. Never a JS number for storage. Never arithmetic on a formatted string.**
- **BR-3** A balance is `SUM(ledger_entry.amount_minor)`. It is never stored in a column
  and never cached anywhere it could go stale.
- **BR-4** A posted transaction's amounts and accounts are immutable. Corrections are
  reversals. Only `description`, `categoryId` and `note` may be edited.
- **BR-5** Spending totals filter on `account.type = 'expense'`. **Never** on "money left
  an account" — that would count withdrawals, savings deposits and card payments as
  spending. This is the bug that ruins money apps.
- **BR-6** A transaction cannot use the same account twice.
- **BR-7** Every repository method takes `userId` first and every query filters on it.
  Another user's row returns **404, never 403** — a 403 confirms the row exists.
- **BR-8** Timestamps are stored UTC (`timestamptz`). The user's timezone and their
  `budget_cycle_start_day` decide which day or month something belongs to.

If a change appears to require breaking one of these, stop and raise it.

---

## Architecture

```
apps/
  api/          Express 5 backend
    src/
      http/          routes + middleware. The ONLY place that knows Express.
      services/      use cases. Plain classes. Never see req or res.
      repositories/  ALL SQL. Every method takes userId first.
      db/            pool, migrations, generated types
      jobs/          node-cron, behind enqueue() (S2)
  web/          React + Vite frontend
    src/i18n/        en.json, bn.json. Every UI string goes through t() (S6)
packages/
  shared/       Zod schemas, types, AND the pure money domain
    src/domain/      money, ledger, balance, accounts, period
```

**Calls only go downward:**

```
http/  →  services/  →  repositories/  →  db
                     ↘  domain/  (pure, no I/O, no framework)
```

Two rules make this hold:

1. **`domain/` and `services/` must never import `express`**, and no service ever
   receives `req` or `res`. A service takes `userId: string` as a parameter.
2. **`domain/` lives in `packages/shared`** so the browser can run the same money rules
   offline (Phase 18). It must stay free of Node APIs, Kysely, and anything with I/O.

This layering is also what makes the move to NestJS in **Phase 21** mechanical instead of
a rewrite (`docs/adr/0001`). Until Phase 21, do not add NestJS. After it, `http/` becomes
controllers, pipes and guards; `services/` and `repositories/` become providers and keep
their code.

---

## Stack, and why

| Choice          | Reason                                                                     |
| --------------- | -------------------------------------------------------------------------- |
| pnpm workspaces | Shared types between frontend and backend, no publishing                   |
| Express 5       | Minimal on purpose — building the structure yourself is the learning. NestJS replaces it in Phase 21 (ADR 0001) |
| PostgreSQL      | Real transactions and real constraints. Money needs both                   |
| Kysely          | Typed SQL. An ORM would hide the SQL being learned. Prisma and TypeORM were evaluated and rejected (ADR 0002) |
| Zod             | One definition gives validation and the TypeScript type, shared both sides |
| Vitest          | One test runner for frontend and backend                                   |
| i18next         | Bangla and English (FR-10). Set up in Feature 01, before the first screen  |

**Not used, on purpose:** Redis, GraphQL, an ORM, Turborepo, React Native, microservices.
None solve a problem this project has. Do not introduce one without raising it first.
Each infrastructure tool has a phase where its problem appears — see `docs/adr/0004`
(VPS and Nginx in 22, Redis and load balancing in 23, Kubernetes and Terraform in 24).

---

## Commands

```bash
pnpm dev                              # everything, in parallel
pnpm --filter @ledger/api dev         # backend only
pnpm --filter @ledger/web dev         # frontend only

docker compose up -d                  # local PostgreSQL
pnpm --filter @ledger/api migrate     # run migrations
pnpm --filter @ledger/api seed        # test user + chart of accounts

pnpm lint && pnpm typecheck
pnpm test                             # everything
pnpm --filter @ledger/api test        # backend only
```

Run one test file:

```bash
cd packages/shared && npx vitest run src/domain/ledger.test.ts
```

---

## Testing

- **`packages/shared/src/domain/**` must stay at 100% coverage.** It is small, pure, and
  everything depends on it. The threshold is enforced and the build fails if it drops.
- Repository and API tests run against **real PostgreSQL** (Testcontainers locally, a
  service container in CI). Never mock the database — mocks agree with broken SQL.
- Name tests after the requirement: `describe("FR-2.4", () => it("a withdrawal is not spending"))`.
  Then `grep -r "FR-2.4" .` finds the rule, the code and the test together.
- Every route needs four tests: happy path, bad input (400), no token (401),
  another user's row (404).

---

## Writing code here

- **Name the requirement.** Every non-trivial function, type and test carries the `FR`
  or `BR` id it exists for, in a comment or the test name. No id usually means it should
  not exist.
- **Change shapes in `packages/shared` first.** Then let TypeScript show you every place
  on both sides that must change. Never patch one side to match the other, and say what
  breaks before making the change.
- **No comments explaining what the code does.** Put it in a name, a smaller function,
  or a doc. Comments are for _why_ — a requirement id, a non-obvious constraint, a
  reference to an ADR.
- **Migrations are append-only.** Never edit a migration that has run. Fix it forward.
  Every migration must be backwards compatible — the old version keeps running for a few
  seconds during a deploy. See `docs/phases/phase-12-ci-cd.md` step 12.6.
- **Never log** a request body, a token, a password, or an SMS body. Redaction lives in
  the logger config, not at call sites.

---

## Git

- Conventional commits: `type(scope): subject`. Types: `feat` `fix` `refactor` `test`
  `chore` `docs` `ci` `build` `perf`.
- Put the requirement id in the body: `Implements FR-2.3, FR-2.4.`
- Branch, then pull request. `main` is protected and requires green CI.

### Never commit unless asked

**Do not run `git commit`, `git push` or `git tag` unless the user explicitly asks in
that turn.** Finishing a piece of work is not permission to commit it. Leave the changes
in the working tree and say what is ready.

"Do it", "go ahead", "looks good" and "what next?" authorise the _work_, never the
commit. Permission does not carry over from an earlier commit in the session.

Staging (`git add`) is fine. Everything read-only — `status`, `diff`, `log` — is fine.

---

## Where things are

```
docs/
  SPEC.md           what this is, non-goals, the six decisions,
                    and the numbered rules: BR-1..8, FR-1..14, NFR-1..9
  INTERFACES.md     types, API contract, error codes, layer contracts
  SEAMS.md          six small decisions that keep future options open (S1..S6)
  BACKLOG.md        parked ideas — do not open before release v0.1.0
  features/         after Phase 5, the app is built one feature at a time:
                    README.md = the 8-step template and feature order
                    NN-*.md   = one file per feature, written when you reach it
                    Order: 01 accounts, 02 record money, 03 list — all with one fixed
                    dev user — then 04 login (first pass). Hardening is Feature 13
  PROTOTYPE.md      the target screens for each feature, with links to the prototype
  LEARNING-LOG.md   the learner's own notes, 3–5 lines per phase or feature.
                    Never write it for them
  adr/              decisions that would otherwise get re-argued (0001..0004)
  phases/           00–05 foundation, then 10–24: quality, production and infra
                    20 planning + Bangla · 21 NestJS · 22 own server · 23 scale out · 24 k8s + Terraform
  archive/          old Phases 6–9: source material for features. Never build from it
  RUNBOOK.md        what to do when production breaks (created in step 15.7)
```

The build plan is also a live page with checkable progress:
https://claude.ai/artifact/GNrHM6RqLZ7EKFAyrFwTSU

---

## Working style

- **Simple language.** Explain a term the first time it appears. Short sentences.
- **One step at a time.** When asked for a build step, do that step — not the next three.
- **Let them try first.** When asked for help on a step, give hints and the check before
  the full solution, unless they ask for the solution.
- **Show the check.** Every step in `docs/phases/` ends with how to verify it works. Say
  what to run and what a passing result looks like.
- **Do not over-engineer.** Build what the current phase needs. No abstraction for a
  hypothetical future requirement — `docs/SPEC.md` §2 lists the non-goals for a reason.
