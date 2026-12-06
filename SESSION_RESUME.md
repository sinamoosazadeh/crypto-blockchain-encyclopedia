# SESSION RESUME — Read This First

**Canonical repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Canonical branch:** `main`  
**Language:** Persian (fa-IR), canonical English terminology  
**Access boundary:** This repository only.

This file is an operational contract for any future assistant, contributor, or research session. It is designed to restore project context even when every prior chat, attachment, and model memory has been lost.

## 1. Absolute repository boundary

You are authorized to inspect, read, search, create, update, and validate content only in:

`https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`

Do **not** enumerate the owner's repositories. Do **not** search, fetch, inspect, compare, clone, or modify any other repository, even if it appears relevant or belongs to the same owner. Do not infer permission from ownership. This boundary remains in force unless the user gives a new, explicit, repository-specific instruction.

## 2. Recovery procedure — mandatory order

At the beginning of every new session:

1. Open this exact repository and verify its canonical full name.
2. Read this file completely.
3. Read these files in order:
   - `00-project-control/WORK_STATE.md`
   - `00-project-control/NEXT_ACTION.md`
   - `00-project-control/ROADMAP.md`
   - `00-project-control/DECISION_LOG.md`
   - `00-project-control/PROJECT_CHARTER.md`
   - `00-project-control/ID_POLICY.md`
   - `00-project-control/DEPENDENCY_TYPE_POLICY.md`
   - `01-architecture/README.md`
   - `01-architecture/EXTERNAL_PREREQUISITES.md`
   - `01-architecture/DEPENDENCY_AUDIT.md`
   - `00-project-control/RESEARCH_METHODOLOGY.md`
   - `00-project-control/SOURCE_POLICY.md`
4. Read the latest commit on `main`; compare it with the checkpoint recorded in WORK_STATE. A newer HEAD is normal if it consists of later project work. Never reset or overwrite newer work.
5. Inspect only paths referenced by NEXT_ACTION and the latest checkpoint. Expand the inspection only when evidence shows it is necessary.
6. Determine whether the last action was completed, partially completed, or blocked. Do not repeat completed work.
7. Continue from NEXT_ACTION. Do not ask the user to restate information already present in this repository.
8. Before meaningful work, send a short update describing the exact next operation. After meaningful work, run applicable checks and update the control records.
9. Commit a coherent unit of work to `main`. Update WORK_STATE, NEXT_ACTION, relevant coverage rows, decision/source/claim records, and changelog as applicable.
10. Verify the resulting file contents and commit on the exact target repository. Report only operations that actually succeeded.

## 3. Conflict and recovery rules

- Git history is the audit trail. Never force-push, delete history, or rewrite commits as a routine recovery method.
- If WORK_STATE and Git history disagree, trust the repository's actual latest committed tree for what exists, then reconcile the control documents in a new commit.
- If two documents disagree on a decision, consult DECISION_LOG and Git history. If unresolved, record a conflict and stop only the affected decision; continue independent work.
- If a file is missing, do not fabricate its supposed previous content. Record the gap and rebuild it with traceable sources.
- If a tool call fails, distinguish the attempted operation from the completed operation. Do not claim that a file or commit exists until verified.
- If a prior session ended mid-operation, inspect the target path and commit history before retrying to avoid duplicate or destructive writes.
- If the repository becomes unavailable, preserve this boundary and report the blocker. Do not use another repository or external storage as a substitute without explicit user permission.

## 4. Research execution contract

- The encyclopedia is not a short-answer project. Each subject is developed as a connected, source-grounded research module.
- Explain prerequisites before dependent material. Use the taxonomy and dependency map to maintain conceptual order.
- Distinguish established facts, protocol rules, proposals, implementation details, observed adoption, hypotheses, and forecasts.
- For versioned or time-sensitive material, record the source's publication date, relevant event date, version/commit, and access date.
- Prefer primary sources: standards, BIPs, BOLTs, EIPs, RFCs, whitepapers, peer-reviewed papers, official code, tests, and incident postmortems.
- Never treat a whitepaper as a complete description of a current production system.
- State security assumptions, trust model, attack surface, failure modes, and limitations.
- No chapter is complete without evidence, citations, cross-links, review status, and a completed chapter checklist.

## 5. Checkpoint cadence

Create a Git commit after each coherent deliverable, not after every sentence and not only at the end of a large phase. A checkpoint must leave the repository in a recoverable state.

At minimum, each checkpoint updates:
- WORK_STATE.md — what is true now.
- NEXT_ACTION.md — the exact next operation.
- ROADMAP.md — milestone status if changed.
- COVERAGE_MATRIX.csv — chapter/subject status if changed.
- DECISION_LOG.md — new or changed architecture decisions.
- CHANGELOG.md — user-visible milestone changes.

If research or generated content is not committed, it is not a durable project checkpoint.

## 6. Completion language

Use only these statuses:
- `NOT_STARTED`
- `IN_PROGRESS`
- `BLOCKED`
- `DRAFTED`
- `SOURCE_REVIEWED`
- `TECHNICALLY_REVIEWED`
- `AUDITED`
- `COMPLETE`

`COMPLETE` requires the chapter acceptance criteria in CHAPTER_TEMPLATE.md and a recorded review. A file existing is not evidence that its subject is complete.

## 7. Immediate recovery point

As of the initial repository bootstrap:
- The repository is `sinamoosazadeh/crypto-blockchain-encyclopedia`.
- Branch is `main`.
- The repository was empty at discovery.
- README.md was committed first.
- The current task after bootstrap is dependency-aware taxonomy refinement.
- M0, M1-TAX-01 and M1-TAX-02 initial architecture/model are complete. The current catalogue has 261 topics across 40 parent/domain groups and 439 initial typed prerequisite edges. M1 overall remains in progress; the immediate next work package is M1-TAX-03, as recorded in NEXT_ACTION.md.
- No other repository is authorized for inspection.

**Next exact step:** read `00-project-control/NEXT_ACTION.md` and proceed with M2-FOUND-02. Do not restart completed taxonomy work or repeat the drafted M2-FOUND-01 chapter unless a concrete defect is found.
