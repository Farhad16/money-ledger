# Phase 15 — Production and the Checklist

**Duration:** 3 evenings · **Week 16** · **7 steps**

Your own domain, real backups, a restore you have actually performed, and a written checklist so none of this depends on remembering.

**Done when:** You have restored your database from a backup into a scratch database and confirmed your real transactions came back.

**Implements:** NFR-2, NFR-3, NFR-5

**Tools introduced:** Cloudflare DNS, staging environment, pg_dump, expand/contract migrations

---

## 15.1 Put it on your own domain with HTTPS

**Why:** A real domain also fixes the cookie problem: same parent domain means fewer cross-origin rules to fight.

**Learn this:** Using `api.yourdomain.com` and `app.yourdomain.com` lets a cookie scoped to `.yourdomain.com` work across both, which is simpler and safer than `SameSite=None` across unrelated hosts.

```bash
fly certs add api.yourdomain.com
# then in Cloudflare DNS:
#   CNAME  api  <your-app>.fly.dev      proxied
#   CNAME  app  <your-pages>.pages.dev  proxied
```

**Check it works:** Both subdomains serve valid HTTPS, and `http://` redirects to `https://`

**Read:** https://developers.cloudflare.com/dns/

---

## 15.2 Create a staging environment

**Why:** Somewhere to try a risky migration or a deploy change that is not the place holding your real money data.

**Learn this:** Staging must be the same *shape* as production, not the same *size*. One small container and a free database branch is enough — what matters is that it runs the same code path.

```bash
fly apps create ledger-api-staging
fly secrets set -a ledger-api-staging DATABASE_URL=<neon staging branch>
# Cloudflare Pages preview env already points here (step 12.8)
```

**Check it works:** A PR preview URL talks to staging, and production is untouched by it

---

## 15.3 Set up automated backups

**Why:** This is your own financial history. Losing it is not a small annoyance.

**Learn this:** Neon's free tier keeps point-in-time recovery for a short window. That covers "I deleted something an hour ago" but not "the account was closed". A weekly dump you hold yourself covers the rest.

**File:** `.github/workflows/backup.yml`

```yaml
name: Weekly backup

on:
  schedule:
    - cron: "0 20 * * 0"    # Sunday 02:00 Dhaka
  workflow_dispatch:

jobs:
  dump:
    runs-on: ubuntu-latest
    steps:
      - run: |
          pg_dump "${{ secrets.DATABASE_URL }}" \
            --no-owner --format=custom \
            -f backup-$(date +%F).dump
      - uses: actions/upload-artifact@v4
        with:
          name: db-backup
          path: backup-*.dump
          retention-days: 90
```

**Check it works:** The workflow runs and leaves a downloadable dump file

---

## 15.4 Restore from a backup, for real

**Why:** An untested backup is not a backup. Most backup failures are only discovered during the emergency.

**Learn this:** Restore into a *scratch* database, never over the live one. Then check actual rows, not just that the command exited zero.

```bash
createdb ledger_restore_test
pg_restore --no-owner -d ledger_restore_test backup-2026-09-20.dump

psql ledger_restore_test -c "
  select count(*) as transactions from transaction;
  select sum(amount_minor) as should_be_zero from ledger_entry;
"
```

**Check it works:** The transaction count matches production and the total of all entries is exactly `0` — proof the ledger survived intact

**Next:** Put a reminder in your calendar to repeat this every three months.

---

## 15.5 Practise a zero-downtime migration

**Why:** One day you will need to rename a column on a live database. Practise it once while nothing is at stake.

**Learn this:** The pattern is called expand and contract, and it takes three deploys. It feels slow, and it is the only way to change a column without a moment where the running code is wrong.

**Renaming `description` → `memo`, safely:**

```
DEPLOY 1 (expand)
  migration:  add column memo, nullable
  code:       write to BOTH description and memo, read description

BACKFILL
  update transaction set memo = description where memo is null;
  (in batches on a big table, so you do not lock it)

DEPLOY 2 (switch)
  code:       write both, read memo

DEPLOY 3 (contract)
  code:       write memo only
  migration:  drop column description

At no point is a running version reading a column that does not exist.
```

**Check it works:** You did all three deploys on staging with the app running throughout

---

## 15.6 Write the production checklist

**Why:** So that going live is a list you tick, not a thing you try to remember at midnight.

**File:** `docs/PRODUCTION-CHECKLIST.md`

```markdown
## Before any production deploy

[ ] CI green: lint, typecheck, test, build
[ ] migration is backwards compatible (12.6)
[ ] no new secret needed, or it is already set on the host
[ ] tested on staging

## Going live, one time

[ ] HTTPS on both domains, http redirects
[ ] JWT_SECRET is a real random value, not the dev one
[ ] NODE_ENV=production everywhere
[ ] CORS lists only real origins
[ ] error responses hide stack traces
[ ] rate limits on
[ ] Sentry receiving events, with source maps
[ ] uptime monitor on /ready, alert tested
[ ] backup workflow ran at least once
[ ] restore tested (15.4)
[ ] /export and DELETE /me both work (FR-7.4, FR-7.5)
```

**Check it works:** Every box is ticked and dated

---

## 15.7 Write the runbook

**Why:** Six months from now you will not remember any of this. Write it for that person.

**Learn this:** A runbook answers "it is broken, what do I do" with commands, not with theory. Keep it short enough that you will actually open it.

**File:** `docs/RUNBOOK.md`

```markdown
## Site is down
1. fly status -a ledger-api
2. fly logs -a ledger-api
3. curl https://api.yourdomain.com/ready   -> database or app?
4. if a recent deploy: roll back (12.9)

## Database is slow
1. check Neon dashboard for connection count
2. look for "slow request" lines in the logs
3. EXPLAIN ANALYZE the query, check the index exists

## Someone's numbers look wrong
1. select sum(amount_minor) from ledger_entry;   -> MUST be 0
2. if not zero, the trigger was bypassed: find the transaction
3. never UPDATE to fix it. Post a correcting entry.

## Restoring
See 15.4. Restore to a scratch database first, always.
```

**Check it works:** A person who is not you could follow it. That person is you, later
