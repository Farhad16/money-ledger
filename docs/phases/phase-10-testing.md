# Phase 10 — Testing Depth

**Duration:** 4 evenings · **Week 11** · **7 steps**

You already have tests. This phase makes them a real safety net: enough coverage that you can refactor without fear, and few enough that they stay fast.

**Done when:** `pnpm test` runs the whole suite in under two minutes, the money domain is at 100%, and one end-to-end test proves the real app works in a real browser.

**Implements:** NFR-4

**Tools introduced:** React Testing Library, Playwright, coverage thresholds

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

**File:** `packages/shared/vitest.config.ts`

```ts
coverage: {
  include: ["src/domain/**"],
  thresholds: { lines: 100, functions: 100, branches: 100 },
}
```

Cases that must exist:

```
money      0, negative, 0.1 + 0.2, rounding at .005, largest safe amount
ledger     balanced 2 legs, balanced 3 legs with fee, unbalanced,
           1 leg, duplicate account, empty legs
balance    empty entries, mixed types, liability negative, asOf boundary
period     start day 1, start day 7 before/after, 31st in February,
           DST-free Dhaka, day boundary at 23:59 local
```

**Check it works:** `pnpm --filter @ledger/shared test --coverage` shows 100% for `src/domain/**` and the build fails if it drops

---

## 10.3 Test the repositories against real PostgreSQL

**Why:** This is where your SQL either works or does not. A mocked database would happily agree with a broken query.

**Learn this:** Start the container once per test file, not per test. Between tests, `TRUNCATE ... RESTART IDENTITY CASCADE` is far faster than re-running migrations.

**File:** `apps/api/tests/helpers/db.ts`

```ts
export async function resetDb() {
  await sql`
    TRUNCATE ledger_entry, transaction, account, refresh_token, users
    RESTART IDENTITY CASCADE
  `.execute(db);
}

beforeEach(resetDb);
```

What to cover:

```
transactionRepo   create writes N legs atomically
                  a throw mid-write leaves zero rows
                  list paginates with no repeats or gaps
                  list filters by date, account, category
accountRepo       balance sums correctly
                  balance asOf excludes later rows
                  duplicate name is rejected
reportRepo        spendByCategory ignores transfers      <- BR-5
                  incomeBySource flips the sign
```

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

```bash
pnpm --filter @ledger/web add -D @testing-library/react @testing-library/user-event jsdom
```

**File:** `apps/web/src/features/transactions/AddTransaction.test.tsx`

```tsx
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

**Check it works:** The test passes without knowing anything about how the component stores state

---

## 10.6 Write one end-to-end test

**Why:** Everything can pass in isolation while the real app is broken — a CORS header, a cookie flag, a build setting. One real browser test catches that whole class of problem.

**Learn this:** End-to-end tests are slow and go stale easily. Write one that covers the money path, and resist writing twenty.

```bash
pnpm add -Dw @playwright/test
pnpm exec playwright install chromium
```

**File:** `e2e/money.spec.ts`

```ts
test("register, log an expense, see the balance change", async ({ page }) => {
  await page.goto("/register");
  await page.fill('[name="email"]', `t${Date.now()}@x.com`);
  await page.fill('[name="password"]', "correct-horse-battery");
  await page.click('button[type="submit"]');

  await expect(page.getByText("Cash in pocket")).toBeVisible();

  await page.click('role=button[name="Add"]');
  await page.fill('[name="amount"]', "250");
  await page.click('role=button[name="Food"]');
  await page.click('role=button[name="Save"]');

  await expect(page.getByTestId("balance-cash")).toHaveText("-৳250.00");
});
```

**Check it works:** `pnpm exec playwright test` passes against your locally running stack

**Read:** https://playwright.dev/docs/intro

---

## 10.7 Make the thresholds enforce themselves

**Why:** A coverage number nobody enforces drifts down every week. A threshold that fails the build does not.

**Learn this:** Set thresholds at what you have today, not at an aspiration. A threshold that always fails gets disabled within a week, and then you have nothing.

**File:** `apps/api/vitest.config.ts`

```ts
coverage: {
  provider: "v8",
  include: ["src/**/*.ts"],
  exclude: ["src/**/*.test.ts", "src/db/seed.ts", "src/server.ts"],
  thresholds: {
    lines: 80, // the domain's 100% lives in packages/shared (10.2)
  },
}
```

**Check it works:** Delete a domain test and the build fails with a clear coverage error

**Next:** Phase 12 runs this whole suite on every pull request, so nothing merges red.
