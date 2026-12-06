# Work State — Canonical Checkpoint

**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Current milestone:** `M1 — DEPENDENCY-AWARE TAXONOMY`  
**M0 status:** `COMPLETE`  
**M1-TAX-01 status:** `COMPLETE`  
**M1-TAX-02 status:** `COMPLETE` (initial model; subject-matter review pending)  
**M1 overall status:** `IN_PROGRESS`  
**Last validated:** 2026-12-06  
**Language:** Persian (fa-IR), canonical English terminology retained

## 1. Repository facts

- Canonical repository: `https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`
- Canonical branch: `main`
- Initial README commit: `077605dc1fb2f0482ffa135880e6004aafd87b0d`
- Write access is verified by successful file creation and updates.
- This repository is the only authorized GitHub scope. Do not inspect any other repository.

## 2. Completed milestones and work packages

### M0 — Repository foundation and continuity: COMPLETE
- Project charter, README, recovery protocol and checkpoint model committed.
- Source/claim policies, chapter template, QA policy and roadmap committed.
- Bootstrap QA recorded in `00-project-control/BOOTSTRAP_QA.md`.

### M1-TAX-01 — Initial topic decomposition and architecture: COMPLETE
- Catalogue, domain guardrails, learning sequence and high-level dependency graph committed.
- Stable ID policy and 230-topic initial matrix created.
- Initial QA recorded in `01-architecture/M1-TAX-01_QA.md`.

### M1-TAX-02 — Initial topic-level prerequisite model: COMPLETE WITH LIMITATIONS
- Added foundational domains for economic theory, computer science, operating systems/databases, security engineering and research methodology.
- Catalogue expanded to **261 unique topic IDs across 40 parent/domain groups**.
- Coverage matrix expanded to 261 rows with direct prerequisites and prerequisite-model status.
- Added `TOPIC_DEPENDENCIES.csv`: 439 typed edges, each with necessity and rationale.
- Added `TOPIC_PREREQUISITE_REVIEW.csv`: one record for every topic.
- Added dependency-type policy and dependency audit.
- Detailed model checks: zero orphan IDs, self-edges or duplicate pairs; zero cycles in current edge set.
- High-level graph: 35 nodes, 73 edges; zero undeclared endpoints and zero cycles.
- Full results and caveats: `01-architecture/DEPENDENCY_AUDIT.md`.

## 3. Important limitations

- The 439 edges are an initial pedagogical model, not independently expert-reviewed.
- Fourteen topics have no direct prerequisite inside the current catalogue; external general literacy may still apply.
- Some prerequisite rationales are generated from typed topic relationships and must be refined against actual chapter content.
- Primary sources are not yet collected individually for all topics.
- No long-form research chapter has been drafted or reviewed.
- Mermaid source has structural checks but no independent renderer result.
- Website and CI automation are not yet implemented.
- Final content licence remains undecided.

## 4. Current work package — M1-TAX-03

**External prerequisite register and conceptual verification of the dependency model.**

Required:
- Identify foundational knowledge outside the current topic catalogue.
- Validate important dependency paths and remove over-broad or circular conceptual assumptions.
- Distinguish strict prerequisites from recommended context.
- Ensure the original user-requested concepts are explicitly mapped.
- Add an external-prerequisite register and review record.
- Update topic dependencies and coverage rows where justified.
- Run QA again and document unresolved questions.

## 5. Research content status

All 261 entries are taxonomy/architecture records only. Research status remains NOT_STARTED for long-form chapters unless a chapter is explicitly created and separately reviewed. Do not infer that a dependency edge means the topic has been researched.

## 6. Exact continuation point

Read `SESSION_RESUME.md`, then `WORK_STATE.md` and `NEXT_ACTION.md`.

Continue with **M1-TAX-03 — External prerequisites and conceptual dependency review**. Do not restart M0 or repeat M1-TAX-01/02 unless a verifiable defect is found.

## 7. Checkpoint update contract

After each coherent work package:
1. Commit topic or source changes.
2. Update coverage and source/claim records.
3. Update this file and NEXT_ACTION.
4. Run applicable checks.
5. Verify the resulting commit on `main`.
