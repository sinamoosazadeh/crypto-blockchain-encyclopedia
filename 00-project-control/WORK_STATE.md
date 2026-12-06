# Work State — Canonical Checkpoint

**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Current milestone:** `M1 — DEPENDENCY-AWARE TAXONOMY`  
**M0 status:** `COMPLETE`  
**Overall encyclopedia status:** `IN_PROGRESS`  
**Last validated:** 2026-12-06  
**Language:** Persian (fa-IR), canonical English terminology retained

## 1. Repository facts

- Canonical repository: `https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`
- Canonical branch: `main`
- Initial repository was empty.
- First README commit: `077605dc1fb2f0482ffa135880e6004aafd87b0d`
- M0 bootstrap QA report commit: `2423c3c343016f3b20add674d54c1011f2e2340b`
- Write access is verified by successful create/update operations.
- This repository is the only authorized GitHub scope. Do not inspect any other repository.

## 2. Completed milestone — M0

**M0 — Repository foundation and continuity system: COMPLETE.**

Committed control artefacts:
- README.md
- SESSION_RESUME.md
- PROJECT_CHARTER.md
- WORK_STATE.md
- NEXT_ACTION.md
- ROADMAP.md
- MASTER_TAXONOMY.md
- RESEARCH_METHODOLOGY.md
- SOURCE_POLICY.md
- DECISION_LOG.md
- CHAPTER_TEMPLATE.md
- QUALITY_AND_RELEASE.md
- COVERAGE_MATRIX.csv
- SOURCE_REGISTER.md
- CLAIMS_REGISTER.md
- CHANGELOG.md
- BOOTSTRAP_QA.md

QA evidence:
- Exact repository and branch confirmed.
- All expected project-control paths present.
- All 19 local Markdown links extracted from README.md resolve.
- Coverage matrix has 34 lines (header + 33 topic records), with seven fields in every row.
- Recovery rules and repository isolation verified.
- Detailed limits of this QA are recorded in BOOTSTRAP_QA.md.

## 3. Research content status

No long-form research chapter has been drafted or reviewed. The matrix contains initial topic records only. Do not mark any scientific topic as complete based on the bootstrap work.

## 4. Current milestone — M1

**M1 — Dependency-aware taxonomy, prerequisite graph and research architecture.**

Objective:
- Convert the broad top-level taxonomy into stable, uniquely identified topic units.
- Define prerequisite edges and shared foundational concepts.
- Separate concept families often confused with one another.
- Define a coherent volume/chapter structure and avoid unnecessary repetition.
- Create a dependency graph and refine the coverage matrix.

M1 acceptance:
- Topic IDs are stable and unique.
- Each advanced topic has explicit prerequisites or a documented reason for having none.
- Dependencies are checked for missing concepts and cycles.
- Bitcoin, Ethereum and other chains are described as distinct architectures, not assumed to share identical layer models.
- Transfer, exchange, swap, atomic swap, bridge, cross-chain and cross-layer operations are separately modeled.
- SegWit, Taproot, Schnorr, Lightning, blockchain, custody and post-quantum cryptography are placed in their correct conceptual categories.
- Every topic has an indicative primary-source strategy and completion criteria.
- M1 QA report is committed.

## 5. Known limitations

- The project is early-stage; content volume remains small.
- M1 taxonomy is not yet decomposed to the final chapter/subtopic granularity.
- External source discovery and research chapters have not yet begun.
- Website, CI automation and binary dataset storage are not implemented.
- Final project licence is undecided.
- Claims about completeness are not made.

## 6. Exact continuation point

Read `00-project-control/NEXT_ACTION.md`.

Immediate work package: **M1-TAX-01 — Decompose the master taxonomy into a dependency-aware topic catalogue**, then create a visual dependency map and update the coverage matrix.

## 7. Checkpoint update contract

After every coherent M1 work package:
1. Commit topic catalogue and diagrams.
2. Update coverage statuses and prerequisites.
3. Record taxonomy decisions.
4. Update this file and NEXT_ACTION.
5. Run link, identifier, CSV and graph consistency checks.
6. Verify the resulting commit on `main`.
