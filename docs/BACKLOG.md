# Backlog

Parked ideas. This file exists so they leave your head without entering the build.

## Rules for this file

1. **Do not read this until release v0.1.0.** Ambition you can see is ambition that
   slows you down. v0.1.0 is when the app becomes real; everything here is an
   improvement to something that does not exist yet.
2. **Every item has a "do not start before".** Respect it. Most of these are only
   worth building once you have real data and a daily habit.
3. **Deleting an item is a win, not a failure.** If something stops being interesting
   six months from now, that is useful information. Remove it.
4. **Nothing here changes what you build now** — except the seams in `SEAMS.md`,
   which are already scheduled into the phases.

Sizes assume evenings of 2 hours: **S** = 2–3, **M** = 4–6, **L** = 8+.

---

## Near term — do these first, in this order

### B1 · Make it slow, then make it fast

**Size M · after Feature 07 (reports) · no seam needed**

Write a seed script that generates five years of realistic data: 100,000 transactions,
60 accounts, a full SMS history. Then open the yearly report and watch it crawl.

**Why:** you cannot learn performance with 200 rows, and this is the single biggest gap
between the plan and what a backend job tests you on.

**Teaches:** reading `EXPLAIN ANALYZE`, finding an N+1, which index helps and which is
dead weight, why `COUNT(*)` is slow on a big table, connection pool exhaustion under
concurrency, and when a rollup table actually earns its keep — measured, not assumed.

**Do it right after Feature 07,** while the report queries are still fresh in your head.
"I made a report 40× faster, and here is the query plan that proves it" is a strong
interview answer.

---

### B2 · Job queue (pg-boss)

**Size M · after B1 · seam S2**

Replace `node-cron` with a real queue. pg-boss runs on PostgreSQL — no Redis, no extra
service, free.

**Why:** once you have imports, emails, rollups and SMS reprocessing, cron genuinely is
not enough. A cron job that fails is silently gone.

**Teaches:** queues, retries with exponential backoff, dead-letter handling, concurrency
limits, idempotent workers, and job visibility. **This is the biggest single gap in the
current plan** — real backend work is full of queues and yours has none.

**Depends on:** the `enqueue()` seam (S2) being in place, which makes this a one-file
change instead of a refactor.

---

### B3 · Telegram bot as an input channel

**Size M · after B2 · seam S3**

Text `250 food` to a bot and it is logged. No app to open, works on any phone.

**Why:** it attacks your biggest real risk — logging friction. Opening an app takes ten
seconds; sending a message takes three. This is the feature most likely to keep the
ledger honest.

**Teaches:** inbound webhooks, signature verification, conversation state, handling an
integration you do not control, and idempotent message processing when Telegram retries.

**Depends on:** the `source` column on `raw_message` (S3), so the bot reuses the existing
ingest pipeline instead of needing a parallel one.

---

## Medium term

### B4 · CSV and bank statement import

**Size L · after B2 · no seam needed**

Upload a bank statement, match it against what is already recorded, import the rest.

**Why:** the honest fallback when SMS misses something, and the only way to backfill
history from before you started using the app.

**Teaches:** streaming uploads, object storage (Cloudflare R2 free tier), batch
processing with progress reporting, partial-failure handling, and duplicate detection at
scale — which is the genuinely hard part.

---

### B5 · Email reports and budget alerts

**Size M · after B2 · no seam needed**

The weekly report in your inbox on Saturday morning. An alert when a category budget is
80% spent.

**Why:** you already generate the reports. Sending them is the missing half, and a
report you have to remember to open is a report you stop opening.

**Teaches:** transactional email (Resend free tier), templating, scheduled sends across
timezones, delivery failure handling, and idempotency so nobody ever gets the same
email twice.

---

### B6 · Multi-currency

**Size L · after B1 · seams S1, S4**

Hold accounts in more than one currency, with a reporting currency and exchange rates.

**Why:** freelancers and anyone receiving foreign income need it. Also the most
technically interesting accounting problem in the whole project.

**Teaches:** the FX clearing account pattern, per-currency balance invariants,
revaluation of foreign balances, rate caching, and why a report must declare both its
currency and the rate date it used.

**The hard idea:** a transaction can only balance _within_ one currency. Converting BDT
to USD means two legs in BDT and two in USD, balanced separately through a clearing
account.

**Depends on:** `Money` carrying its currency (S1) and report shapes declaring theirs
(S4). Without those, this is a rewrite instead of a phase.

---

### B7 · Receipt photos

**Size M · anytime after v0.1.0 · no seam needed**

Attach a photo to a transaction. Useful for warranties, reimbursements and anything you
might need to prove later.

**Teaches:** direct-to-storage uploads with signed URLs, image processing and
compression, per-user quotas, and cleaning up orphaned files.

---

### B8 · Full-text search

**Size S · anytime after v0.1.0 · no seam needed**

"Where did all the money for that wedding go?"

**Why:** once you have two years of data, scrolling stops working.

**Teaches:** PostgreSQL `tsvector`, GIN indexes, ranking, and exactly why
`LIKE '%wedding%'` does not scale.

The `?q=` parameter exists from Feature 03 doing a simple match. This swaps the internals
without changing the API contract.

---

## Long term — only if you still want them

### B9 · Household accounts

**Size L · after everything above · already seamed**

Shared accounts with roles: owner, member, viewer. Invitations by email.

**Why:** the single best resume feature on this list. Multi-tenancy, roles and
invitations are what real B2B software is made of.

**Teaches:** a genuine architectural migration — rows move from belonging to a _user_ to
belonging to a _household_ — with a backfill and zero downtime.

**Already seamed:** every query goes through a repository with `userId` first, so this
becomes a rename in one layer rather than a hunt across the codebase.

Detailed steps already exist in `phases/phase-17-advanced.md` step 17.7.

---

### B10 · Realtime sync across devices

**Size M · after B2 · no seam needed**

Phone and laptop open at once, both current.

**Teaches:** Server-Sent Events or WebSockets, connection lifecycle, reconnection, and
why realtime is usually not worth it.

**Honest assessment:** low value for one user. The offline sync from Phase 18 already
covers the real need. Build it only if you want realtime on your CV.

---

### B11 · Public API and webhooks

**Size M · after B2 · no seam needed**

API keys, per-key rate limits, outbound webhooks with signatures and retries. Lets you
wire the ledger to Google Sheets, a dashboard, or anything else.

**Teaches:** API key management, per-key limits, outbound delivery with retries and
exponential backoff, signature schemes, and webhook idempotency from the sender's side.

---

### B12 · Caching layer

**Size S · only when B1 proves it is needed**

**Do not build this speculatively.** Add it only when B1 shows you a query you cannot
make fast enough with an index and a rollup.

**Teaches:** the most useful lesson on this list — _do not cache until you have measured
the need._ Adding Redis to an app that does not need it is the most common way junior
backend engineers make a system worse.

If it turns out you do need it, the answer is probably still a PostgreSQL table, not
Redis.

---

## Moved into the plan (2026-12-11)

These were requests that became phases. See `adr/0003` and `adr/0004`.

- **Yearly planning, pots, bonus split, scheduled entries, Bangla** → Phase 20
- **NestJS** → Phase 21
- **Own server, Nginx, TLS** → Phase 22
- **Load balancing, Redis, worker process** → Phase 23. B12 still applies: measure before caching
- **Terraform, Kubernetes, Helm** → Phase 24, as a learning phase

## Not doing

Kept here so the decision is not re-argued. See `SPEC.md` §2.

- **Investment and loan tracking** — a different product with different rules
- **Bank API integration** — Bangladesh has no open banking
- **AI categorisation** — rules plus your corrections are enough and cost nothing to run
- **A native rewrite** — a PWA, optionally wrapped in Capacitor, is enough
- **Social features of any kind** — sharing, leaderboards, streaks
- **Microservices** — the ledger needs one database transaction (BR-1). See `adr/0004`
- **Subscription plans** — no customers, no payments
- **Monetising the personal version** — the category is where apps go to die. If revenue
  ever becomes the goal, point the ledger engine at small-business credit tracking
  instead, and accept that the next year is sales rather than code
