# Work State — Canonical Checkpoint

**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Current milestone:** `M1 — DEPENDENCY-AWARE TAXONOMY`  
**M0 status:** `COMPLETE`  
**M1-TAX-01 status:** `COMPLETE`  
**M1 overall status:** `IN_PROGRESS`  
**Last validated:** 2026-12-06  
**Language:** Persian (fa-IR), canonical English terminology retained

## 1. Repository facts

- Canonical repository: `https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`
- Canonical branch: `main`
- First README commit: `077605dc1fb2f0482ffa135880e6004aafd87b0d`
- Write access is verified by successful file creation and updates.
- This repository is the only authorized GitHub scope.
- No other repository has been inspected or used for this work.

## 2. Completed milestones/work packages

### M0 — Repository foundation and continuity: COMPLETE
- Project charter, README, recovery protocol and checkpoint model committed.
- Source/claim policies, chapter template, QA policy and roadmap committed.
- Bootstrap QA recorded in `00-project-control/BOOTSTRAP_QA.md`.

### M1-TAX-01 — Initial topic decomposition and architecture: COMPLETE
Committed artefacts:
- `01-architecture/TOPIC_CATALOGUE.md`
- `01-architecture/DOMAIN_BOUNDARIES.md`
- `01-architecture/DEPENDENCY_MAP.mmd`
- `01-architecture/RESEARCH_SEQUENCE.md`
- `01-architecture/README.md`
- `01-architecture/M1-TAX-01_QA.md`
- `00-project-control/ID_POLICY.md`
- Updated master taxonomy and coverage matrix

Validation results in M1-TAX-01_QA.md:
- 230 unique topic IDs across 35 parent/domain groups.
- Coverage matrix has 230 matching topic records and 8 columns.
- No orphaned parent-level prerequisite IDs.
- High-level graph has 28 nodes and 56 edges; no undeclared edge endpoints and no cycle detected.
- Inspected local Markdown links resolve.
- Initial link issue was corrected before QA closure.

## 3. Important limitations

- The graph is high-level. Topic-level dependency edges are not complete.
- Each child currently inherits a parent-domain prerequisite baseline. This is not sufficient to mark dependency architecture fully complete.
- Primary source strategy exists at broad domain level; most source records remain to be collected.
- No substantive long-form research chapter has been drafted or reviewed.
- Mermaid rendering, a generated website and CI workflow are not yet implemented.
- Final content licence remains undecided.

## 4. Current work package — M1-TAX-02

**Topic-level prerequisites and dependency model.**

Required outcome:
- A separate edge list for topic-to-topic prerequisites.
- Dependency type (mathematical, conceptual, protocol, implementation, historical or optional context).
- A short rationale for each edge.
- Required versus recommended dependency labels.
- Orphan, duplicate, self-edge and cycle checks.
- Updated coverage matrix with topic-level dependencies.
- A report documenting any cycles that are legitimate conceptual mutual dependencies or any unresolved prerequisite questions.

## 5. Research content status

All 230 topics are taxonomy records only and currently NOT_STARTED for research drafting. Do not interpret catalogue presence as chapter completion.

## 6. Exact continuation point

Read `SESSION_RESUME.md`, then `00-project-control/WORK_STATE.md` and `00-project-control/NEXT_ACTION.md`.

Continue with **M1-TAX-02 — Topic-level prerequisite edges and dependency audit**. Do not restart M0 or repeat M1-TAX-01 unless a concrete defect is found.
