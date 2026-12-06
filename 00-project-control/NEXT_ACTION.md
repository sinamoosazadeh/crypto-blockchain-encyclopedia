# Next Action — M1-TAX-01

**Milestone:** M1 — Dependency-aware taxonomy  
**Work package:** M1-TAX-01 — Topic decomposition and prerequisite model  
**Status:** `IN_PROGRESS`

## Objective

Expand the current volume-level taxonomy into stable, granular topic IDs and a prerequisite-aware research map. This is an architecture task, not a long-form chapter-writing task.

## Required work

1. Define a canonical ID namespace for domains, concepts, chapters and subtopics.
2. Decompose the master taxonomy into topic-level units with distinct boundaries.
3. Identify shared prerequisites (mathematics, cryptography, networking, economics, systems concepts).
4. Define dependency edges for topics that require prior knowledge.
5. Distinguish conceptual dependency from chronological teaching order.
6. Record cycles or mutual dependencies rather than silently forcing a false linear order.
7. Separate concepts with commonly confused meanings: blockchain vs protocol, L1 vs L2 vs sidechain, coin vs token, exchange vs transfer vs swap, bridge vs atomic swap, custody vs wallet software, cryptographic key agreement vs digital signature.
8. Place SegWit, Taproot, Schnorr, Tapscript and Lightning correctly in Bitcoin's architecture.
9. Define source strategies and acceptance tests for each domain.
10. Update COVERAGE_MATRIX.csv with stable IDs, prerequisites and status.
11. Produce Mermaid source for a high-level dependency graph.
12. Run identifier, CSV, link and graph sanity checks.
13. Record outcomes in an M1 taxonomy QA report.

## Deliverables

- `01-architecture/TOPIC_CATALOGUE.md`
- `01-architecture/DEPENDENCY_MAP.mmd`
- `01-architecture/DOMAIN_BOUNDARIES.md`
- Updated `00-project-control/MASTER_TAXONOMY.md`
- Updated `00-project-control/COVERAGE_MATRIX.csv`
- Updated `00-project-control/WORK_STATE.md`
- Updated `00-project-control/NEXT_ACTION.md`
- M1 taxonomy QA report

## Done criteria

- Topic IDs are unique and consistently formatted.
- Each top-level domain has a clear purpose and boundary.
- Prerequisites are explicit for advanced concepts.
- All initially requested topics are represented.
- Common category errors are explicitly guarded against.
- No chapter is falsely marked complete.
- A new session can continue from the next exact task using repository records alone.

## After completion

Advance to M2 foundation research design. Begin with historical and conceptual prerequisites, then mathematics/cryptography and distributed systems. Do not start deep Bitcoin security conclusions until its cryptographic, transaction and consensus prerequisites have been explained.
