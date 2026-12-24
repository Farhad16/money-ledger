# 0004 — When each piece of infrastructure arrives

**Status:** Accepted
**Date:** 2026-12-11

## Context

The learning goal includes Linux, Nginx, Redis, load balancing, an API gateway,
Kubernetes, Helm and Terraform. The app, used by one person, needs almost none of these.
Adding infrastructure before it solves a problem teaches the commands but not the
judgement, and makes the system harder to run.

## Decision

Each tool arrives in the phase where a **real problem** appears that it solves. Until
then it does not exist in the codebase.

| Tool | Phase | The problem that justifies it |
| --- | --- | --- |
| Docker, Compose | 11 | "Works on my laptop" — production and dev differ |
| CI/CD (GitHub Actions) | 12 | Manual deploys are slow and you forget steps |
| Logs, metrics, Sentry | 14 | You cannot see what production is doing |
| Linux VPS, Nginx, TLS | 22 | The free host hides the server; you cannot learn what it does for you |
| Second API instance + Nginx load balancing | 23 | Proving the API is stateless, zero-downtime deploys |
| Job queue (pg-boss, on PostgreSQL) | BACKLOG B2, before 23 | Cron jobs that fail are silently gone. With two instances, cron runs twice |
| Redis | 23 | With two instances, in-memory rate-limit counters split in half. Also: measure a cache (B12) and compare BullMQ with pg-boss |
| API gateway | 23 — discussed, not built | Nginx already does routing, TLS and rate limits for one service |
| Terraform | 24 | The server was built by hand and cannot be rebuilt from scratch |
| Kubernetes (k3s), Helm | 24 | Learning only. Honest note: this app does not need it |

**Microservices: no.** The ledger needs one database transaction across accounts,
entries and transactions. Splitting it breaks BR-1's guarantee. The first thing worth
running as a separate process is a **worker** (same codebase, different entry point) for
jobs, in Phase 23. A truly separate service is justified only for work with different
scaling or failure needs, such as SMS parsing at very high volume. That will not happen
for one user.

## Consequences

- Phases 22–24 come after the NestJS migration (Phase 21), so the infrastructure work
  runs the final architecture.
- Phase 24 is explicitly a learning phase. After it, it is fine to go back to the
  simpler setup for daily use.

## Revisit when

A real load test (BACKLOG B1) shows one instance cannot serve the traffic. It will not for
one user, so this is the expected way the decision stays.
