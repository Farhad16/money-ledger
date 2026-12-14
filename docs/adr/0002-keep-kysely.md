# 0002 — Keep Kysely. Not Prisma, not TypeORM

**Status:** Accepted
**Date:** 2026-12-11

## Context

The project needs a way to talk to PostgreSQL from TypeScript. The ledger leans on SQL
features more than most apps: a deferred constraint trigger (BR-1), `SUM` over entries
for every balance (BR-3), report queries with joins and `GROUP BY` (BR-5), and
`BIGINT` money (BR-2). Prisma and TypeORM were raised as options.

## Decision

Keep **Kysely**, a typed SQL query builder: you write SQL-shaped code, and TypeScript
checks table and column names. Migrations stay hand-written Kysely migration files.
Kysely also works inside NestJS, so Phase 21 does not change the data layer.

## Options considered

| Option | Good | Bad |
| --- | --- | --- |
| **Kysely** | You see and learn the real SQL. Typed. Raw SQL is easy | More code for simple create/update. No schema file |
| Prisma 7 | Schema file, generated client, good migrations, very common in jobs | Hides SQL; report queries drop to raw SQL anyway; triggers need hand-edited migrations |
| TypeORM | Fits NestJS decorators | Weaker types, older migration tooling, easy to write slow queries by accident |

Prisma 7 was tested on 2026-12-11 with this ledger's schema: the deferred trigger,
`BIGINT` sums and interactive transactions all work. So it is a valid choice, just not
a better one *for this project*. TypeORM loses to both.

## Consequences

- All SQL lives in `repositories/` (BR-7 stays easy to review).
- You will write SQL by hand. That is the point: the database phases teach SQL, not a
  library's API.
- Prisma remains a good thing to learn at work or in a side project. Optional exercise
  after Phase 21: port one repository to Prisma in a branch and compare.

## Revisit when

Simple create/read/update code in repositories becomes most of the backend work, and the
SQL learning has stopped.
