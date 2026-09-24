# Phase 12 — CI and CD

**Duration:** 4 evenings · **Week 13** · **9 steps**

Every push gets linted, typechecked and tested automatically. Every merge to main deploys itself. You stop being the build server.

**Done when:** A pull request with a failing test cannot be merged, and a merge to main puts the new version live without you touching a terminal.

**Tools introduced:** GitHub Actions, service containers, branch protection, deploy on merge

---

## 12.1 Add the lint and typecheck workflow

**Why:** The cheapest checks run first. No point running tests on code that does not compile.

**Learn this:** A workflow is a YAML file in `.github/workflows/`. It runs on a fresh virtual machine that knows nothing — so every step must be explicit, including installing pnpm.

**File:** `.github/workflows/ci.yml`

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
```

**Check it works:** Open a PR with an unused variable — the check fails and the PR shows a red cross

**Read:** https://docs.github.com/en/actions/writing-workflows/quickstart

---

## 12.2 Run the tests with a real PostgreSQL

**Why:** Your repository tests need a database. GitHub gives you one for free as a service container.

**Learn this:** A service container runs alongside your job on the same network. It is the CI equivalent of Docker Compose, and it is why you do not need Testcontainers here — though Testcontainers also works, just slower.

**File:** `.github/workflows/ci.yml` (add this job)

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
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://ledger:ledger@localhost:5432/ledger_test
      JWT_SECRET: test-secret-not-real
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter @ledger/api migrate
      - run: pnpm test
```

**Check it works:** The test job goes green and the log shows your migrations running against the service container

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

**File:** `.github/workflows/ci.yml` (add this job)

```yaml
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: docker build -f apps/api/Dockerfile -t ledger-api .
```

**Check it works:** The build job passes, and breaking a type in the web app makes it fail

---

## 12.5 Protect the main branch

**Why:** CI that you can merge past is decoration. This is the step that makes it real.

**Learn this:** Even working alone, use pull requests. It forces a moment of review, gives you a place to write down why a change exists, and makes reverting a single click.

**Where:** GitHub → Settings → Branches → Add rule

```
Branch name pattern:    main

☑ Require a pull request before merging
☑ Require status checks to pass
    required checks:  check, test, build
☑ Require branches to be up to date before merging
☑ Do not allow bypassing the above settings
```

**Check it works:** Pushing straight to main is refused. A PR with a failing check cannot be merged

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

**Check it works:** Your deploy script runs migrations before the new container takes traffic

---

## 12.7 Deploy the API on merge to main

**Why:** Manual deploys get skipped, done at the wrong time, or done from an uncommitted working directory.

**Learn this:** The deploy token goes in GitHub Secrets, never in the repo. `needs:` makes deploy wait for the checks — otherwise a red build could still ship.

**File:** `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy-api:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

```bash
fly tokens create deploy
# paste into GitHub > Settings > Secrets and variables > Actions
```

**Check it works:** Merge a small change — the deploy runs and your live `/health` reflects it within a couple of minutes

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
  Preview:     VITE_API_URL = https://<your-staging>.fly.dev
```

**Check it works:** A PR gets a preview URL comment, and merging updates the production site

---

## 12.9 Write down how to roll back

**Why:** The worst time to work out how to undo a deploy is while it is broken.

**Learn this:** Rolling back code is easy. Rolling back a migration usually is not — which is why step 12.6 matters. The real rule: never deploy a migration you cannot leave in place while you revert the code.

**File:** `docs/RUNBOOK.md`

```markdown
## Roll back a bad deploy

1. `fly releases` — find the last good version number
2. `fly deploy --image <that release's image>`
   or: `git revert <merge commit>` and push (CI redeploys)
3. Check `/health` and the Sentry error rate

## If a migration is the problem

Do NOT roll the migration back under a running app.
Write a forward migration that fixes it, and deploy that.
Backwards-compatible migrations are why this is always possible.
```

**Check it works:** You have performed one rollback on purpose, so you know the commands work
