# Architecture and Research Decision Log

Decisions are immutable historical records. A superseding decision should be added with a link to the earlier entry; do not erase history.

## DEC-0001 — Repository isolation
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** The only authorized repository for this project is `sinamoosazadeh/crypto-blockchain-encyclopedia`.
- **Rationale:** The owner explicitly prohibited inspection of other repositories.
- **Consequence:** Do not enumerate or search other repositories. All project state and deliverables go into this repository unless the owner explicitly authorizes another destination.

## DEC-0002 — Repository as durable source of truth
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Project state, next action, decisions, sources, coverage and QA results must be committed to Git.
- **Rationale:** The project must survive complete loss of any chat session.
- **Consequence:** Chat-only progress is not a durable checkpoint.

## DEC-0003 — Persian-first, canonical English terminology
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Explanatory prose is written in Persian; canonical English terminology, identifiers and standard names are retained.
- **Rationale:** Preserve accessibility without sacrificing technical precision.
- **Consequence:** Glossary and first-use terminology rules are mandatory.

## DEC-0004 — Evidence-led, version-aware research
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Material claims require traceable evidence; standards and implementation status must be distinguished.
- **Rationale:** Avoid stale, misleading or unsupported technical statements.
- **Consequence:** Source/claim provenance and access dates are maintained.

## DEC-0005 — Taxonomy before large-scale drafting
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Complete the dependency-aware topic taxonomy before producing large volumes of long-form chapters.
- **Rationale:** Prevent prerequisite gaps, duplication and structural omissions.
- **Consequence:** M1 is the next research milestone after M0.

## DEC-0006 — No unbounded volume target
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Do not use gigabytes, word count or file count as quality targets.
- **Rationale:** Quality derives from coverage, evidence, depth, clarity and review.
- **Consequence:** Large binary assets are separated from text; duplicated or filler content is rejected.

## DEC-0007 — Explicit maturity states
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Proposal, Draft, Specification, Implementation, Activation, Deployment and Adoption must be distinguished.
- **Rationale:** The same label is often incorrectly used for different maturity states.
- **Consequence:** Every evolving standard or protocol status is dated and source-backed.
