# Phase 12 — CI and CD

**Duration:** 4 evenings · **Week 13** · **10 steps**

CI has checked every pull request since step 1.12. This phase makes it fast and complete, then adds deploy on merge, so you stop being the build server.

**Done when:** A pull request with a failing test cannot be merged, and a merge to main puts the new version live without you touching a terminal.

**Tools introduced:** GitHub Actions, service containers, branch protection, deploy on merge

---

## 12.1 Review the CI you started in 1.12

**Why:** Lint and typecheck have run on every pull request since Phase 1. This phase adds the rest.

**Check it works:** The last few merged pull requests all show the `check` job green

---

## 12.2 Run the tests with a real PostgreSQL

**Why:** Since 5.1, `pnpm test` runs inside the `check` job, and since Feature 04 the API tests start PostgreSQL with Testcontainers. A service container is faster: move `pnpm test` out of `check` into its own job.

**Learn this:** A service container runs alongside your job on the same network. It is the CI equivalent of Docker Compose. `tests/globalSetup.ts` (F04.4.4) skips Testcontainers when `TEST_DATABASE_URL` is set, and migrates that database itself — so there is no migrate step here. `tests/setup.ts` sets every other variable the tests need (`JWT_SECRET`, `WEB_ORIGIN`).

**File:** `.github/workflows/ci.yml` — delete the `- run: pnpm test` line from the `check` job (added in 5.1), then add this job under `jobs:`

```yaml
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_USER: ledger
          POSTGRES_PASSWORD: ledger
          POSTGRES_DB: ledger_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U ledger"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      TEST_DATABASE_URL: postgres://ledger:ledger@localhost:5432/ledger_test
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm test
```

`pnpm/action-setup` reads the pnpm version from `packageManager` in the root `package.json`. Use the same action versions in the `check` job.

**Check it works:** The `test` job goes green, and its log shows no Testcontainers start — the tests use the service container

---

## 12.3 Make CI fast with caching

**Why:** A slow pipeline is a pipeline you start ignoring. Under three minutes keeps it useful.

**Learn this:** `cache: pnpm` in `setup-node` caches the pnpm store between runs. The lockfile hash is the cache key, so it invalidates only when dependencies actually change.

```
install    should drop from ~60s to ~10s once cached
lint       ~15s
typecheck  ~20s
test       ~60s including the database
─────────────────────────────────────────
total      under 3 minutes
```

**Check it works:** The second run of a workflow is visibly faster than the first

---

## 12.4 Add a build job

**Why:** Some failures only appear in a real production build — a type dev mode tolerated, an import Vite resolved differently.

**Learn this:** Build the Docker images in CI too. If the image cannot build, the deploy would have failed anyway, and you would rather learn that on a PR than on main.

**File:** `.github/workflows/ci.yml` (add this job under `jobs:`)

```yaml
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: docker build -f apps/api/Dockerfile -t ledger-api .
```

**Check it works:** The build job passes, and breaking a type in the web app makes it fail

---

## 12.5 Require the new checks too

**Why:** Branch protection from 1.13 only requires `check`. A failing `test` or `build` job must also block a merge.

**Where:** GitHub → Settings → Branches → edit the `main` rule → required checks: `check`, `test`, `build`, and tick "Require branches to be up to date before merging"

**Check it works:** A pull request with a failing test cannot be merged

---

## 12.6 Decide when migrations run

**Why:** Deploy order matters. Get it wrong and the new code queries a column that does not exist yet.

**Learn this:** The safe order is migrate first, then start new code — and that only works if migrations are **backwards compatible**. Adding a column is safe. Dropping one is not, because the old version is still running for a few seconds during the switch.

```
SAFE in one deploy:
  add a nullable column
  add a table
  add an index (CONCURRENTLY on a big table)

NEEDS TWO DEPLOYS (expand then contract):
  rename a column   -> add new, write both, backfill, read new, drop old
  drop a column     -> stop writing it, deploy, THEN drop in the next one
  add NOT NULL      -> add nullable, backfill, then add the constraint
```

Until now you ran migrations by hand (step 4.10). Fly can run them on every deploy: a **release command** runs once, in a temporary machine with the new image, before any new machine takes traffic. If it fails, the deploy stops and the old version keeps running.

**File:** `fly.toml` (repo root, from step 3.10) — add

```toml
[deploy]
  release_command = "node dist/db/migrate-cli.js"
```

**Check it works:** `fly deploy` prints "Running release_command" and one line per new migration, before the machines are updated

---

## 12.7 Deploy the API on merge to main

**Why:** Manual deploys get skipped, done at the wrong time, or done from an uncommitted working directory.

**Learn this:** The deploy token goes in GitHub Secrets, never in the repo. `needs:` makes deploy wait for the checks — otherwise a red build could still ship. `needs:` only sees jobs in the same workflow file, so the deploy job goes in `ci.yml`, and `if:` limits it to pushes to `main` (not pull requests).

**File:** `.github/workflows/ci.yml` (add this job under `jobs:`)

```yaml
  deploy-api:
    needs: [check, test, build]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    concurrency: deploy-api # one deploy at a time
    steps:
      - uses: actions/checkout@v7
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

```bash
fly tokens create deploy
# GitHub > Settings > Secrets and variables > Actions > New repository secret
# name: FLY_API_TOKEN   value: the whole printed token, including "FlyV1 "
```

**Check it works:** Merge a small change — `deploy-api` starts only after `check`, `test` and `build` are green, and `fly releases` shows a new release within a couple of minutes. On a pull request, `deploy-api` shows as skipped

---

## 12.8 Deploy the frontend automatically

**Why:** Cloudflare Pages already watches your repo. You only need to point it at the right build.

**Learn this:** Pages builds a preview URL for every pull request. That is genuinely useful — you can open a branch on your phone before merging it.

**Where:** Cloudflare Pages → Settings → Build

```
Production branch:   main
Build command:       pnpm --filter @ledger/web build
Build output:        apps/web/dist
Root directory:      /
Environment:
  Production:  VITE_API_URL = https://<your-app>.fly.dev
```

Leave the Preview environment for now. Its API (staging) is created in step 15.2. Until then a preview shows the screens but cannot log in: the production API's CORS allows only `WEB_ORIGIN`.

**Check it works:** A PR gets a preview URL comment, and merging updates the production site

---

## 12.9 Write down how to roll back

**Why:** The worst time to work out how to undo a deploy is while it is broken.

**Learn this:** Rolling back code is easy. Rolling back a migration usually is not — which is why step 12.6 matters. The real rule: never deploy a migration you cannot leave in place while you revert the code.

**File:** `docs/RUNBOOK.md`

```markdown
## Roll back a bad deploy

1. `fly releases --image` — find the last good release and copy its image
2. `fly deploy --image <that image>`
   or: `git revert <merge commit>`, merge it through a pull request (CI redeploys)
3. Check `/health`, and the Sentry error rate once Phase 14 has added Sentry

## If a migration is the problem

Do NOT roll the migration back under a running app.
Write a forward migration that fixes it, and deploy that.
Backwards-compatible migrations are why this is always possible.
```

**Check it works:** You have performed one rollback on purpose, so you know the commands work

---

## 12.10 Run the end-to-end tests in CI

**Why:** Every feature's done checklist says "the end-to-end test passes locally and in CI". Until now nothing ran Playwright in CI, so a broken screen could still merge.

**Learn this:** The e2e job needs the whole app running: a database, the migrated API and the built web app. `playwright.config.ts` (from Feature 01) already starts the API and web dev servers through its `webServer` entries, so the job only provides PostgreSQL, the API's environment, and the browser. Install only Chromium: one browser is enough here, and it keeps the job short.

**File:** `.github/workflows/ci.yml` — add this job under `jobs:`

```yaml
  e2e:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_USER: ledger
          POSTGRES_PASSWORD: ledger
          POSTGRES_DB: ledger
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U ledger"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://ledger:ledger@localhost:5432/ledger
      WEB_ORIGIN: http://localhost:5173
      JWT_SECRET: ci-only-not-a-real-secret-at-least-32-chars
      VITE_API_URL: http://localhost:4000
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter @ledger/api migrate
      - run: pnpm exec playwright install --with-deps chromium
      - run: pnpm exec playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

Then add `e2e` to the required checks from 12.5.

**Check it works:**

- The `e2e` job goes green on a pull request
- Break one label in a screen on purpose: the job fails and the `playwright-report` artifact shows which step broke
