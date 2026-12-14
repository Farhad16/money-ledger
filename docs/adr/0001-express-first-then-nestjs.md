# 0001 — Build on Express 5, migrate to NestJS in Phase 21

**Status:** Accepted
**Date:** 2026-12-11

## Context

The goal is to learn backend engineering, not only to ship an app. NestJS is the target
framework for professional work. But NestJS hides the structure it gives you: modules,
dependency injection (DI — the framework creates objects and hands them to the classes
that need them), guards, pipes and filters. Using it first means learning its names
without knowing what problem each one solves.

## Decision

Build the whole app (Phases 0–20) on **Express 5**, with the layering in `CLAUDE.md`:
`http/ → services/ → repositories/ → domain/`. Then **migrate to NestJS in Phase 21**.

The layering is the contract that makes the migration small: services and repositories
never see `req` or `res`, so they move into NestJS providers almost unchanged. Only
`http/` is rewritten.

## Options considered

| Option | Good | Bad |
| --- | --- | --- |
| Express all the way | Simplest | Never learn the framework used at work |
| NestJS from the start | One codebase, no migration | Learn decorators before the problems they solve |
| **Express, then NestJS** | Learn both, and *why* NestJS exists | A migration phase (about 2 weeks) |

## Consequences

- Phase 21 maps each hand-built piece to its NestJS name: error middleware → exception
  filter, Zod middleware → pipe, auth middleware → guard, `createApp()` wiring → modules.
- Keep services free of Express types. A service that imports `express` makes the
  migration a rewrite. This is already rule 1 in `CLAUDE.md`.
- Facts checked on 2026-12-11 for Phase 21: NestJS 12 generates an ESM project tested
  with Vitest; `nestjs-zod` 5.6 does not support NestJS 12 yet, so Phase 21 uses a
  20-line Zod pipe instead.

## Revisit when

You start a second backend service, or the Express wiring in `app.ts` passes ~200 lines.
Either one means the hand-built structure is costing more than it teaches.
