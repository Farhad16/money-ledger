# Money Ledger

A personal double-entry money tracker for Bangladesh. Every taka in and out — bKash,
Nagad, bank, card, cash in pocket — recorded correctly, then reported daily, weekly and
monthly.

Built to learn production backend development. See [`CLAUDE.md`](./CLAUDE.md) for how
the repo is organised and the rules that hold it together.

## Why double-entry

You withdraw ৳3,000 from your bank. A simple app records "spent ৳3,000 today". That is
wrong — the money only moved pockets. This app records two legs:

```
Cash in pocket   +3,000
Bank             -3,000
                 -------
                      0     <- must always be zero
```

Nothing was spent, so nothing appears in the spending report and net worth is unchanged.
Getting this right is the reason the project exists.

## Toolchain

| Tool       | Version |
| ---------- | ------- |
| Node       | 22.21.1 |
| pnpm       | 11.4.0  |
| Docker     | 29.4.0  |
| Git        | 2.50.0  |
| PostgreSQL | 17      |

## Documentation

| File                                         | What it holds                                                       |
| -------------------------------------------- | ------------------------------------------------------------------- |
| [`CLAUDE.md`](./CLAUDE.md)                   | Entry point: architecture, rules, commands, read order              |
| [`docs/SPEC.md`](./docs/SPEC.md)             | Non-goals, the six decisions, and the numbered rules (BR, FR, NFR)  |
| [`docs/INTERFACES.md`](./docs/INTERFACES.md) | Types, API contract, error codes, layer boundaries                  |
| [`docs/SEAMS.md`](./docs/SEAMS.md)           | Six small decisions that keep future options open                   |
| [`docs/adr/`](./docs/adr/)                   | Decision records: why Express first, why Kysely, scope, infra order |
| [`docs/BACKLOG.md`](./docs/BACKLOG.md)       | Parked ideas — not to be opened before release v0.1.0               |
| [`docs/phases/`](./docs/phases/)             | Foundation (00–05), then quality, production and infra (10–24)      |
| [`docs/features/`](./docs/features/)         | After Phase 5: one feature at a time, UI spec to deploy, in 8 steps |
| [`docs/PROTOTYPE.md`](./docs/PROTOTYPE.md)   | The target screens for each feature, linked to the prototype        |
| [`docs/archive/`](./docs/archive/)           | Old Phases 6–9: source material for features, not a build path      |

## Status

Phase 0 — environment setup.

The full plan with checkable progress:
https://claude.ai/artifact/GNrHM6RqLZ7EKFAyrFwTSU
