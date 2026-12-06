# Project Roadmap

Statuses use the controlled vocabulary in SESSION_RESUME.md. Roadmap dates are not delivery promises.

| Milestone | Name | Status | Exit evidence |
|---|---|---|---|
| M0 | Repository foundation and continuity | IN_PROGRESS | Control docs, recovery protocol, bootstrap QA |
| M1 | Taxonomy and prerequisite architecture | NOT_STARTED | Topic IDs, dependency map, coverage matrix |
| M2 | Foundations, history, mathematics, cryptography, distributed systems | NOT_STARTED | Reviewed foundational chapters and source maps |
| M3 | Blockchain and protocol architecture | NOT_STARTED | Architecture models and comparison atlas |
| M4 | Bitcoin, mining, SegWit, Taproot, Lightning | NOT_STARTED | Version-aware technical chapters and implementation references |
| M5 | Other networks, smart contracts, tokens, scaling | NOT_STARTED | Cross-ecosystem coverage and trade-off analyses |
| M6 | Wallets, custody, transfers, swaps, interoperability | NOT_STARTED | Trust models, flow diagrams, risk analysis |
| M7 | Security, privacy, quantum computing, AI | NOT_STARTED | Threat models, security reviews, migration analysis |
| M8 | Integration, independent review, release | NOT_STARTED | Full audit, release notes, known-gap register |

## Workstream dependencies

- M1 precedes large-scale writing in M2–M7.
- M2 foundations must be available before deep protocol chapters rely on them.
- Bitcoin-specific work can be developed in parallel with general blockchain foundations only where prerequisites are already explained or explicitly cross-linked.
- Security analysis is cross-cutting; it should not be deferred entirely to M7.
- Standards and source tracking begin during M1 and continue throughout the project.
- Website work is downstream of stable information architecture, not a substitute for research.

## Release gates

A milestone cannot be closed because its planned files exist. It closes only when its exit evidence has been reviewed and its outstanding gaps are documented. Blocked or unverified areas remain visible.
