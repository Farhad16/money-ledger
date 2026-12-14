# Architecture Decision Records

An ADR (Architecture Decision Record) is one short page that says what was decided, why,
and what would make us change our mind. It stops the same argument from happening twice.

Rules:

- One decision per file. Number them in order: `0001-…`, `0002-…`.
- Never edit an accepted ADR to change the decision. Write a new one that **supersedes** it,
  and set the old one's status to `Superseded by 00NN`.
- Keep it under a page. If it needs more, the decision is not clear yet.

Template: [`template.md`](./template.md).

| Id | Decision | Status |
| --- | --- | --- |
| [0001](./0001-express-first-then-nestjs.md) | Build on Express 5, migrate to NestJS in Phase 21 | Accepted |
| [0002](./0002-keep-kysely.md) | Keep Kysely. Not Prisma, not TypeORM | Accepted |
| [0003](./0003-scope-additions-2026-12.md) | Add Bangla/English, yearly planning, scheduled entries | Accepted |
| [0004](./0004-infrastructure-evolution.md) | When VPS, Nginx, Redis, load balancing, Kubernetes and Terraform arrive | Accepted |
