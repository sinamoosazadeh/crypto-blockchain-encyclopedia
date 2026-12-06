# Next Action — M1-TAX-03

**Milestone:** M1 — Dependency-aware taxonomy  
**Work package:** M1-TAX-03 — External prerequisites and conceptual dependency review  
**Status:** `IN_PROGRESS`

## Objective

Verify that the 261-topic model does not hide prerequisite knowledge outside the catalogue and that its most important dependency paths are pedagogically sound.

## Required work

1. Read `FOUNDATION_GAP_ANALYSIS.md`, `TOPIC_CATALOGUE.md`, `TOPIC_DEPENDENCIES.csv` and `DEPENDENCY_AUDIT.md`.
2. Create `01-architecture/EXTERNAL_PREREQUISITES.md` for knowledge that is useful or required but intentionally outside the crypto/blockchain topic IDs (for example elementary algebra, general computing literacy, basic programming comfort, technical reading and introductory economics).
3. Classify each external item as required, recommended or optional and map it to the internal topics that rely on it.
4. Review the critical dependency chains for cryptography, distributed systems, Bitcoin, mining, SegWit, Taproot, Lightning, smart contracts, bridges, custody and post-quantum security.
5. Check whether edges are truly direct prerequisites or merely broad topical relationships.
6. Downgrade weak edges to RECOMMENDED or remove them with a documented reason.
7. Add missing prerequisite topics or dependencies where a real gap is found.
8. Review the 14 topics currently marked with no direct in-catalogue prerequisite.
9. Check category boundaries: blockchain vs protocol vs network; consensus vs validation vs fork choice; coin vs token; wallet vs signer vs custody; transfer vs exchange vs swap vs atomic swap vs bridge; L1/L2 vs sidechain; KEM vs signature; Shor vs Grover.
10. Update the dependency audit and coverage matrix.
11. Re-run orphan, duplicate, self-edge, DAG, ID, CSV, link and scope checks.
12. Record M1-TAX-03 outcome and queue the next exact step.

## Deliverables

- `01-architecture/EXTERNAL_PREREQUISITES.md`
- Updated `TOPIC_DEPENDENCIES.csv` and/or `TOPIC_PREREQUISITE_REVIEW.csv`
- Updated `DEPENDENCY_AUDIT.md`
- Updated coverage matrix and checkpoint documents

## Done criteria

- External prerequisites are explicit and mapped.
- Critical learning paths have been reviewed.
- Required and recommended dependencies are distinguished meaningfully.
- The 14 no-direct-prerequisite records are explained.
- Any remaining uncertain relationships are documented rather than guessed.
- All structural checks pass and the results are committed.

## After M1 closes

Proceed to M2: source-backed foundation research. Start with money and payment systems, digital-cash history, cryptographic history, computer-science foundations, mathematics and core cryptographic primitives. Establish claim/source records before drafting high-impact security conclusions.
