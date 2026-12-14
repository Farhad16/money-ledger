# Features — build one feature at a time, screen to database

After the foundation (Phases 0–5), the app is built **one feature at a time**. Each
feature goes from a screen spec to a working, tested, deployed thing you can use. You
never spend weeks on a backend nobody calls, or a screen with fake data.

**Why this way:** this is how product teams ship. It also teaches the hardest part of
full-stack work: the **seam** between frontend and backend, where cookies, CORS, error
shapes and cache refresh go wrong. You cross that seam once per feature, so by Feature 4
it is routine.

**Written just in time.** Only the next feature is written in full. The rest are listed
below with their requirements and source material, and get written when you reach them.
Writing all of them now would be planning instead of building.

---

## The order

| #  | Feature | Implements | Replaces (old steps) | Status |
| -- | ------- | ---------- | -------------------- | ------ |
| —  | **Sprint 0 and foundation:** Phases 0–5 (environment, monorepo + CI, frontend shell, backend skeleton + first deploy, database, ledger core) | BR-1–BR-8 | — | in progress |
| 01 | Accounts and balances, for one fixed dev user | FR-1.2–1.5, FR-3.1–3.4 | 6.1–6.3, 6.6, 6.10, 6.11, 8.0–8.2, 8.7, 8.11, 8.12 | to write — **next** |
| 02 | Record money and quick-add | FR-2.1–2.7, FR-2.10 | 6.4, 8.8, 8.10 | to write |
| 03 | Transaction list, detail, edit labels, reverse. Includes a first `EXPLAIN ANALYZE` on the list query | FR-2.8, FR-2.9 | 6.5, 6.7, 6.8, 8.9 | to write |
| 04 | [Register, log in, log out](./04-login.md) — first pass | FR-1.1, FR-7.1–7.3, BR-7 | all of 7, 8.3–8.6, 10.6 | **written** |
| 04b | Password reset and email verification (Mailpit locally, Resend free plan) | FR-7.6, FR-7.7 | — | to write |
| —  | **Release v0.1.0:** deploy, tag it, start `CHANGELOG.md`, then use it with real money for two weeks | | | |
| 05 | Categories, sub-categories, rules | FR-5.1, 5.2, 5.4, 5.5 | 6.9 | to write |
| 06 | Monthly plan and allocations: default plan, monthly copy, month-start check, every taka assigned, carry-forward, moves between lines, notes. Shipped behind a feature flag (a small `feature_flag` table) | FR-13.1–13.13 (covers FR-5.3, 5.6, 5.7) | 9.4 (part) | to write |
| 07 | Dashboard (becomes the first screen) and reports, with charts: net worth over time, category vs last month, allocation progress | FR-13.14, FR-4.1–4.6, BR-5 | all of 9 | to write |
| 07b | Loans and money lent: borrowed, bank loan, EMI, lent; pay or receive, principal and interest | FR-14.1–14.6 | — | to write |
| 08 | Count your cash | FR-6.1–6.4 | 17.3 | to write |
| 09 | Settings and your data: language, export, delete | FR-7.4, 7.5, FR-10.1 | 20.10 (part) | to write |
| 09b | Receipt photos: upload with signed URLs (MinIO locally, Cloudflare R2 free plan) | BACKLOG B7 | — | to write |
| —  | **Release v0.2.0** | | | |
| —  | **Phases 10–15:** testing depth, Docker, CI/CD depth, security, monitoring, production | | unchanged | |
| 13 | Login hardening: refresh-token reuse detection, one refresh across tabs | FR-7.2 | parts of F04.4.8, F04.5.2 | to write |
| —  | **Release v1.0.0:** production-ready | | | |
| 10 | SMS ingestion | FR-8 | all of 16 | to write |
| 11 | Install and offline | FR-9 | all of 18 | to write |
| 12 | Yearly planning, pots, schedules, Bangla | FR-4.7, 4.8, FR-10, 11, 12 | all of 20 | to write |
| —  | **Phases 17, 19, 21–24:** advanced, Android, NestJS, own server, scale out, Kubernetes | | unchanged | |

**Why login is fourth, not first.** Login is the hardest feature here: hashing, two kinds of
token, cookies across origins, rate limits. Features 01–03 teach routes, validation, errors
and tests on simple data first, and give you a working app sooner. Until Feature 04 every
request belongs to one fixed dev user:

```ts
// apps/api/src/http/middleware/devUser.ts — Features 01–03 only; Feature 04 replaces it with requireAuth
export const devUser: RequestHandler = (req, _res, next) => {
  if (config.NODE_ENV === "production") throw new AppError(401, "unauthenticated", "Log in first");
  req.userId = config.DEV_USER_ID; // the seeded test user (step 4.9)
  next();
};
```

It refuses every request in production, so nothing is exposed before login exists. Keep real
money out of the app until Feature 04 is done.

**Login comes in two passes.** Feature 04 builds the whole flow. The two hardest parts —
detecting a stolen refresh token, and one refresh across several open tabs — come back as
Feature 13, once the basics are second nature.

**Every API change also updates the OpenAPI document** (step 2, Contract). It is generated
from the same Zod schemas with `@asteasolutions/zod-to-openapi` and served at `/docs`.
Feature 01 sets it up.

The old Phases 6–9 are in `docs/archive/`. They are the **source material**: a feature file reuses their
code and explanations, regrouped by feature. When you reach a feature that is not written yet, get it written
first; do not build from the archive.

---

## The eight steps of every feature

Every feature file has the same eight steps, in this order. Step ids look like `F01.4`
(feature 01, step 4).

| Step | You produce | What you learn |
| ---- | ----------- | -------------- |
| **1. Spec and UI** | Start from the feature's prototype screens (`docs/PROTOTYPE.md`). For each screen: route, purpose, wireframe, fields and their rules, every state (idle, submitting, each error, success, offline), translation keys, accessibility notes. Plus the user flow across screens | Thinking in states and edge cases *before* code. A screen has 5–8 states, not one |
| **2. Contract** | Zod schemas and TypeScript types in `packages/shared`, the endpoint table, the error codes each endpoint can return, and the OpenAPI entries generated from those schemas | Designing an API from the screen's needs. One shape used by both sides |
| **3. Database** | The migration, its constraints and indexes, and why each exists | Modelling data; letting the database refuse bad data |
| **4. Backend** | Repository → service → route, in that order, plus the four tests per route | Layering, transactions, security, testing against a real database |
| **5. Frontend** | API call → React Query hook → screen → every state from step 1 → translations | Server state, forms, error mapping (you know most of this — it moves fast) |
| **6. Connect** | Run the whole flow by hand, with the browser's network tab open. Fix what breaks | The seam: cookies, CORS, status codes, cache invalidation |
| **7. End-to-end test** | One Playwright test of the main path | Proving the whole stack works together, and keeping it working |
| **8. Done** | Tick the checklist below | Finishing properly, which most side projects never do |

**Why contract before backend and frontend:** with the shapes agreed in
`packages/shared`, the backend and the frontend are each written against a fixed target.
If you change your mind, you change the shape first and TypeScript lists every place on
both sides that must follow (INTERFACES R3).

**Why backend before frontend:** the backend is what you are here to learn, and building
the screen against a real endpoint avoids fake data you later throw away. If a backend
step gets stuck, it is fine to build the screen against a hard-coded response of the
agreed shape — the contract makes that safe.

---

## Step 1 format — the screen spec

Every screen in step 1 uses this shape, so nothing is forgotten:

```
### Screen: <name>            route: /<path>        serves: FR-x.y

Purpose      one sentence: what the user comes here to do
Wireframe    a phone-width ASCII sketch (360px). Desktop notes underneath
Fields       name · type · rule · error message key
States       idle · submitting · each error code · success · offline
Actions      what each button and link does, and where it goes
Copy         translation keys with English and Bangla text
Access       labels, focus order, what a screen reader announces
```

The wireframe sets structure, not style. Colours and type come from the design tokens
in step 2.6.

---

## The done checklist (step 8)

A feature is done when every box is ticked. Not before.

- [ ] Every screen state in step 1 can be reached and looks right, in English **and** Bangla
- [ ] The real screens do what the feature's prototype screens show (`docs/PROTOTYPE.md`), or the difference is written there
- [ ] Every requirement id in the feature's header has a test named after it
- [ ] Every route has its four tests: works · bad input 400 · no login 401 · another user's row 404 (the 401 test starts at Feature 04)
- [ ] The end-to-end test passes locally and in CI
- [ ] `pnpm lint && pnpm typecheck && pnpm test` pass
- [ ] `INTERFACES.md` matches what was built (change the doc in the same commit), and `/docs` (OpenAPI) shows the new endpoints
- [ ] Merged through a pull request with a green CI check, and a line added to `CHANGELOG.md` under *Unreleased*
- [ ] Deployed, and you used the feature yourself on your phone
- [ ] 3–5 lines in `docs/LEARNING-LOG.md`, in your own words: what you built, why it works, what surprised you

---

## Learning rule for the backend steps

The backend steps explain more than the frontend steps, on purpose. Before writing a
backend step, answer its **Think first** question in your notes. Then read the code.
Getting the answer wrong is fine; skipping it is not.
