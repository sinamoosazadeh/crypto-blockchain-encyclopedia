# Work State — Canonical Checkpoint

**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Current milestone:** `M1 — DEPENDENCY-AWARE TAXONOMY`  
**M0 status:** `COMPLETE`  
**M1-TAX-01 status:** `COMPLETE`  
**M1-TAX-02 status:** `COMPLETE` (initial model; subject-matter review pending)  
**M1-TAX-03 status:** `IN_PROGRESS`  
**M1 overall status:** `IN_PROGRESS`  
**Last validated:** 2026-12-06  
**Language:** Persian (fa-IR), canonical English terminology retained

## 1. Repository facts

- Canonical repository: `https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`
- Canonical branch: `main`
- Initial README commit: `077605dc1fb2f0482ffa135880e6004aafd87b0d`
- Write access is verified by successful file creation and updates.
- This repository is the only authorized GitHub scope.
- No other repository has been inspected or used for this project.

## 2. Completed milestones and work packages

### M0 — Repository foundation and continuity: COMPLETE
- Project charter, README, recovery protocol and checkpoint model committed.
- Source/claim policies, chapter template, QA policy and roadmap committed.
- Bootstrap QA recorded in `00-project-control/BOOTSTRAP_QA.md`.

### M1-TAX-01 — Initial topic decomposition and architecture: COMPLETE
- Catalogue, domain guardrails, learning sequence and high-level dependency graph committed.
- Stable ID policy and first 230-topic matrix created.
- Historical snapshot QA recorded in `01-architecture/M1-TAX-01_QA.md`.

### M1-TAX-02 — Initial topic-level prerequisite model: COMPLETE WITH DOCUMENTED LIMITATIONS
- Added economic, computer-science, operating-system/database, security-engineering and research-method foundations.
- Added further arithmetic/algebra, linear algebra, proof methods, calculus, information theory, command-line literacy, technical-reading and quantum-mechanics foundations.
- Current catalogue: **269 unique topic IDs across 40 parent/domain groups**.
- Coverage matrix: 269 topic rows; nine-column schema.
- `TOPIC_DEPENDENCIES.csv`: **455 typed edges**, with necessity and rationale.
- `TOPIC_PREREQUISITE_REVIEW.csv`: one assessment record per topic.
- Current initial model: 261 topics with direct edges; eight with no direct prerequisite inside the catalogue.
- Structural checks: zero orphan IDs, self-edges, duplicate pairs or cycles in the detailed model.
- High-level graph: 35 nodes, 73 edges; no undeclared endpoints or cycle.
- Full report: `01-architecture/DEPENDENCY_AUDIT.md`.

### M1-TAX-03 — External prerequisites and conceptual verification: IN_PROGRESS
- Added `01-architecture/EXTERNAL_PREREQUISITES.md` to make reader assumptions explicit.
- Added `01-architecture/REQUEST_TRACEABILITY_MATRIX.csv` to map 21 original requirements/concept groups to catalogue IDs.
- This document states that prior crypto, blockchain, programming, advanced mathematics, economics, AI or quantum expertise is not assumed; relevant foundations are included in the curriculum.
- Critical prerequisite paths and the eight no-direct-prerequisite topics still require conceptual review.

## 3. Important limitations

- The 455 edges are an initial pedagogical model, not independently expert-reviewed.
- The eight no-direct-prerequisite entries are not an assertion that all readers need no background; general literacy and ordinary device use remain baseline assumptions.
- Some prerequisite rationales are concise initial explanations and must be refined against actual chapter content.
- Primary sources are not yet collected individually for all 269 topics.
- No long-form research chapter has been drafted or reviewed.
- Mermaid source has structural checks but no independent renderer result.
- Website and CI automation are not implemented.
- Final content licence remains undecided.

## 4. Exact continuation point

Read `SESSION_RESUME.md`, then `WORK_STATE.md` and `NEXT_ACTION.md`.

Continue **M1-TAX-03 — External prerequisite and conceptual dependency review**. Do not restart M0 or repeat completed M1-TAX-01/02 tasks unless a verifiable defect is found.

## 5. Checkpoint update contract

After each coherent work package:
1. Commit topic or source changes.
2. Update coverage and source/claim records.
3. Update this file and NEXT_ACTION.
4. Run applicable checks.
5. Verify the resulting commit on `main`.
