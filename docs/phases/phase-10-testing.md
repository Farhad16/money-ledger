# Phase 10 — Testing Depth

**Duration:** 4 evenings · **Week 11** · **7 steps**

You already have tests. This phase makes them a real safety net: enough coverage that you can refactor without fear, and few enough that they stay fast.

**Done when:** `pnpm test` runs the whole suite in under two minutes, the money domain is at 100%, and one end-to-end test proves the real app works in a real browser.

**Implements:** NFR-4

**Tools introduced:** React Testing Library, coverage thresholds (Playwright and Testcontainers came in Feature 04)

---

## 10.1 Decide what to test, and what not to

**Why:** Testing everything is slower to write and slower to run, and it makes refactoring harder instead of easier.

**Learn this:** The test pyramid — many cheap tests at the bottom, few expensive ones at the top.

| Layer                      | How many   | What it proves                 | Speed        |
| -------------------------- | ---------- | ------------------------------ | ------------ |
| Domain (pure functions)    | many       | the money rules are correct    | milliseconds |
| Repository (real Postgres) | some       | the SQL does what you think    | seconds      |
| API (Supertest)            | some       | routes, validation, auth       | seconds      |
| Component (RTL)            | a few      | important screens behave       | fast         |
| End-to-end (Playwright)    | one or two | the whole thing actually works | slow         |

**Do not test:** framework behaviour, getters, generated types, or that React renders a `<div>`. Test _decisions_, not _plumbing_.

**Check it works:** You can say in one sentence why each test file exists

---

## 10.2 Take the money domain to 100%

**Why:** It is small, it is pure, and everything else depends on it. 100% here is cheap and worth it — 100% everywhere would not be.

**Learn this:** 100% coverage means every line ran, not that every case is handled. Write the _cases_ — zero, negative, rounding, the largest realistic amount — and coverage follows.

Coverage needs its own package, matching your Vitest version. Without it, `--coverage` stops with "Cannot find dependency '@vitest/coverage-v8'". `enabled: true` makes plain `pnpm test` (and so CI) measure coverage and fail below the threshold.

```bash
pnpm --filter @ledger/shared add -D @vitest/coverage-v8
```

**File:** `packages/shared/vitest.config.ts` — replace the `coverage` line from 5.1

```ts
coverage: {
  enabled: true,
  include: ["src/domain/**"],
  thresholds: { lines: 100, functions: 100, branches: 100 },
},
```

Cases that must exist:

```
money      0, negative, 0.1 + 0.2, rounding at .005, largest safe amount
ledger     balanced 2 legs, balanced 3 legs with fee, unbalanced,
           1 leg, duplicate account, empty legs
balance    empty entries, mixed types, liability negative,
           a cash withdrawal is not spending (BR-5)
period     start day 1, start day 7 before/after, 31st in February,
           DST-free Dhaka, day boundary at 23:59 local
```

**Check it works:** `pnpm --filter @ledger/shared test` prints a coverage table with 100% for `src/domain/**`. Comment out one test — the command exits with "does not meet global threshold"

---

## 10.3 Test the repositories against real PostgreSQL

**Why:** This is where your SQL either works or does not. A mocked database would happily agree with a broken query.

**Learn this:** The setup already exists from F04.4.4: `tests/globalSetup.ts` starts one container per test run and migrates it, and `tests/setup.ts` points `DATABASE_URL` at it. Do not add a `TRUNCATE` between tests. Vitest runs test files in parallel against that one database, so a truncate in one file deletes rows another file is using. Instead, every test makes its own users with `registerUser()` (`tests/helpers.ts`), and BR-7 scoping keeps their rows apart.

What to cover:

```
transactionRepo   create writes N legs atomically
                  a throw mid-write leaves zero rows
                  list paginates with no repeats or gaps
                  list filters by date, account, category
accountRepo       balance sums correctly
                  duplicate name is rejected
reportRepo        spendByCategory ignores transfers      <- BR-5
                  incomeBySource flips the sign
```

Use the method names your features actually gave these repositories (Features 01–07).

**Check it works:** Break one filter in a query and exactly one test fails, naming the right thing

---

## 10.4 Cover every API route

**Why:** Routes are where validation, auth and services meet. Most real bugs live at that junction.

**Learn this:** Test the _contract_, not the implementation: status code, response shape, and what changed in the database. If you can rewrite the service and the test still passes, the test is a good one.

Every route needs four tests:

```
1. happy path          correct status, correct body shape
2. bad input           400 with error.code = "validation_failed"
3. no token            401
4. another user's row  404, never 403          <- BR-7
```

**Check it works:** `grep -c "describe" apps/api/tests/*.test.ts` roughly matches your route count

---

## 10.5 Add component tests for the screens that matter

**Why:** Three screens carry the app: add transaction, quick-add, and the accounts list. The rest can be checked by looking.

**Learn this:** React Testing Library tests what a user does — type, click, read — not component internals. If a test knows about state variables, it will break on every refactor for no reason.

The web app has no test runner yet. Vitest reads the `test` key in `vite.config.ts`; `jsdom` gives it a fake browser page. The setup file loads your translations (Feature 04 F04.5.1), so labels read "Amount" and not `transaction.amount`, and clears the page after each test.

```bash
pnpm --filter @ledger/web add -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/user-event
npm pkg set scripts.test="vitest run" --prefix apps/web
```

**File:** `apps/web/vite.config.ts` — import `defineConfig` from `"vitest/config"` instead of `"vite"`, then add

```ts
  test: {
    environment: "jsdom",
    include: ["src/**/*.test.tsx"],
    setupFiles: ["./src/test-setup.ts"],
  },
```

**File:** `apps/web/src/test-setup.ts`

```ts
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";
import "./i18n";

afterEach(cleanup);
```

**File:** `AddTransaction.test.tsx`, next to the add-transaction screen from Feature 02. Adapt the props and labels to that screen; if it calls the API through a React Query hook, wrap it in a `QueryClientProvider` in the test.

```tsx
import { it, expect, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

it("builds two balanced legs from a simple expense", async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<AddTransaction onSubmit={onSubmit} />);

  await user.type(screen.getByLabelText("Amount"), "250");
  await user.click(screen.getByRole("button", { name: "Food" }));
  await user.click(screen.getByRole("button", { name: "Save" }));

  const legs = onSubmit.mock.calls[0][0].legs;
  expect(legs).toHaveLength(2);
  expect(legs[0].amountMinor + legs[1].amountMinor).toBe(0);
});
```

**Check it works:** `pnpm --filter @ledger/web test` passes, and the test knows nothing about how the component stores state

---

## 10.6 Make sure one end-to-end test covers the money path

**Why:** Everything can pass in isolation while the real app is broken — a CORS header, a cookie flag, a build setting. One real browser test catches that whole class of problem.

**Learn this:** End-to-end tests are slow and go stale easily. Playwright is already set up (F04.7: `playwright.config.ts`, the `e2e/` folder), and each feature added one test in its step 7. Check that one of them covers the money path. If none does, add this one, and resist writing twenty.

**File:** `e2e/money.spec.ts` — only if no feature test covers this path. Use the labels and button names your screens really show.

```ts
import { test, expect } from "@playwright/test";

test("register, log an expense, see the balance change", async ({ page }) => {
  await page.goto("/register");
  await page.getByLabel("Email").fill(`e2e-${Date.now()}@example.com`);
  await page.getByLabel("Password", { exact: true }).fill("correct horse battery staple");
  await page.getByRole("button", { name: "Create account" }).click();
  await expect(page).toHaveURL("/"); // wait for the session before navigating

  await page.goto("/accounts"); // your accounts screen from Feature 01
  await expect(page.getByText("Cash in pocket")).toBeVisible();

  await page.getByRole("button", { name: "Add" }).click();
  await page.getByLabel("Amount").fill("250");
  await page.getByRole("button", { name: "Food" }).click();
  await page.getByRole("button", { name: "Save" }).click();

  await page.goto("/accounts");
  // a regex, because the currency sign depends on the locale ("-BDT 250.00" or "-৳250.00")
  await expect(page.getByText(/-\s?(BDT|৳)\s?250\.00/)).toBeVisible();
});
```

**Check it works:** With `docker compose up -d` and `pnpm --filter @ledger/api migrate` done, `pnpm exec playwright test` passes

**Read:** https://playwright.dev/docs/intro

---

## 10.7 Make the thresholds enforce themselves

**Why:** A coverage number nobody enforces drifts down every week. A threshold that fails the build does not.

**Learn this:** Set thresholds at what you have today, not at an aspiration. A threshold that always fails gets disabled within a week, and then you have nothing. Run the coverage once, read the `% Lines` total, and set the threshold just below it.

```bash
pnpm --filter @ledger/api add -D @vitest/coverage-v8
```

**File:** `apps/api/vitest.config.ts` — add inside `test`, next to `globalSetup` from F04.4.4

```ts
coverage: {
  enabled: true,
  provider: "v8",
  include: ["src/**/*.ts"],
  exclude: ["src/**/*.test.ts", "src/db/seed.ts", "src/server.ts"],
  thresholds: {
    lines: 80, // your number from the first run; the domain's 100% lives in packages/shared (10.2)
  },
},
```

**Check it works:** `pnpm --filter @ledger/api test` prints a coverage table. Skip one route's tests with `describe.skip` — the command fails with a clear coverage error

**Next:** CI has run `pnpm test` since 5.1, so these thresholds now block a red merge. Phase 12 moves the tests to their own CI job.
