# Next Action — M1-TAX-03

**Milestone:** M1 — Dependency-aware taxonomy  
**Work package:** M1-TAX-03 — External prerequisites and conceptual dependency review  
**Status:** `IN_PROGRESS`

## Objective

Verify that the 269-topic model does not hide prerequisite knowledge outside the catalogue and that its important dependency paths are pedagogically sound.

## Existing artefacts

- `01-architecture/EXTERNAL_PREREQUISITES.md`
- `01-architecture/TOPIC_CATALOGUE.md`
- `01-architecture/TOPIC_DEPENDENCIES.csv`
- `01-architecture/TOPIC_PREREQUISITE_REVIEW.csv`
- `01-architecture/DEPENDENCY_AUDIT.md`
- `00-project-control/COVERAGE_MATRIX.csv`

## Required work

1. Validate that external baseline assumptions are minimal, understandable and not hiding specialist prerequisites.
2. Review critical paths for mathematics/cryptography, distributed systems, Bitcoin, mining, SegWit, Taproot, Lightning, smart contracts, bridges, custody, privacy and post-quantum security.
3. Review the eight topics marked `NO_DIRECT_CATALOGUED_PREREQUISITE`: A04.001, B01.001, B04.001, C01.001, K01.001, L01.001, M01.001 and any current additions reflected in the latest register.
4. Distinguish strict prerequisites from recommended context; remove or downgrade an edge when it is merely a topical association.
5. Verify the directness of dependencies and prevent unnecessary transitive edges.
6. Validate and maintain `01-architecture/REQUEST_TRACEABILITY_MATRIX.csv`; every original requirement must map only to valid topic IDs. Map every originally requested concept to catalogue IDs, including SegWit, Taproot, Lightning, Bitcoin mining, Whitepaper/Roadmap, Layer 0/1/2, UTXO/account models, custody, key algorithms, transfer, exchange, swap, atomic swap, bridge and cross-layer/cross-chain operation.
7. Add missing foundations where recurring requirements cannot be explained cleanly in dependent chapters.
8. Update TOPIC_DEPENDENCIES.csv, TOPIC_PREREQUISITE_REVIEW.csv, COVERAGE_MATRIX.csv and DEPENDENCY_AUDIT.md as justified.
9. Run ID, CSV, orphan, duplicate, self-edge, DAG, local-link and repository-scope checks.
10. Record the outcome in an M1-TAX-03 QA report and update all checkpoint files.

## Done criteria

- External assumptions are explicit and minimized.
- Critical dependency chains have been reviewed against intended chapter order.
- Required and recommended dependencies are meaningfully distinguished.
- All no-direct-prerequisite records are explained.
- Unresolved relationships are documented rather than guessed.
- QA results and next action are committed and verified.

## After M1 closes

Proceed to M2: source-backed foundation research. Start with money/payment systems, digital-cash history, cryptographic history, computer-science foundations, mathematics, information theory and core cryptographic primitives. Establish source and claim records before drafting high-impact security conclusions.
