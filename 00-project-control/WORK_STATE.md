# Work State — Canonical Checkpoint

**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Current milestone:** `M2 — FOUNDATIONS, HISTORY AND CORE PRIMITIVES`  
**M0 status:** `COMPLETE`  
**M1 status:** `COMPLETE_AS_INITIAL_ARCHITECTURE_BASELINE`  
**M2 status:** `IN_PROGRESS`  
**Last updated:** 2026-12-06  
**Primary language:** Persian (fa-IR), canonical English technical terminology retained

## 1. Repository facts and boundaries

- Canonical repository: `https://github.com/sinamoosazadeh/crypto-blockchain-encyclopedia`
- Canonical branch: `main`
- GitHub read/write access has been tested by successful file creation and update operations.
- This is the only authorized repository for this project.
- Do not list, search, inspect, compare, clone or modify any other repository, even if it belongs to the same owner.
- Git history and these control documents are the durable source of project state.

## 2. Completed milestone baselines

### M0 — Repository foundation and continuity: COMPLETE
- Project charter, recovery protocol, work-state model and roadmap committed.
- Research methodology, source policy, chapter template, QA policy and registries committed.
- Bootstrap QA recorded in `00-project-control/BOOTSTRAP_QA.md`.

### M1 — Taxonomy and prerequisite architecture: COMPLETE AS AN INITIAL ARCHITECTURE BASELINE
- Stable taxonomy contains **272 unique topic IDs in 40 parent/domain groups**.
- Topic-level dependency register contains **492 typed edges** with necessity and rationale.
- 272-row coverage matrix and 272-row prerequisite review register committed.
- Eight intentional curriculum root topics documented.
- External reader assumptions documented.
- Original requirements mapped in a 21-row traceability matrix.
- Critical dependency corrections documented in `01-architecture/M1-TAX-03_REVIEW.md`.
- Structural model: no orphan IDs, self-edges, duplicate pairs or cycles; high-level graph has 35 nodes and 73 edges and is acyclic.
- The model is a pedagogical architecture, not independent proof of runtime protocol dependency. Chapter-level subject-matter review remains mandatory.

## 3. M2 — Foundations, history and core primitives: IN_PROGRESS

M2 begins source-backed research and actual long-form chapter writing. Each chapter must use the chapter template, precise source IDs, relevant claims, internal links and chapter QA.

### Current M2 work package
**M2-FOUND-01 — Money, monetary forms, payment systems, clearing and settlement.**

Initial chapter:
- `02-foundations/01_MONEY_PAYMENT_AND_SETTLEMENT_FA.md`

Scope:
- Functions and properties of money.
- Commodity, representative, fiat, credit and bank-deposit money.
- Central-bank money versus commercial-bank money.
- Payment instruction, authorization, clearing, settlement, reconciliation and finality.
- Gross/net and real-time/deferred settlement.
- RTGS and the ECB T2 example.
- Custody, settlement assets and counterparty/settlement risk.
- How to compare traditional payment rails with crypto networks without category errors.

## 4. Current topic/research status

- Taxonomy entries remain architecture records until a chapter is committed.
- No topic may be marked COMPLETE merely because it has a catalogue entry or dependency edge.
- Chapters created in M2 will be marked DRAFTED or SOURCE_REVIEWED only after their actual content and citations are checked.
- The initial Money/Payment chapter will map to the relevant A01 and A02 topic IDs. Exact mapping and status updates are part of the work package.

## 5. Source and claim evidence

- `00-project-control/SOURCE_REGISTER.md` is the canonical source catalogue.
- `00-project-control/CLAIMS_REGISTER.md` stores material factual/security claims and evidence links.
- Source records must include source ID, organization/author, canonical URL, source type, evidence grade, publication/revision date, access date, status, topic IDs, locator and limitations.
- Current sources include BIS/CPMI, ECB, IMF, Bitcoin primary specifications, historical digital-cash papers, IETF RFCs and NIST cryptographic standards.
- Living repositories and rolling documents must be checked for status at the time of writing and pinned to a commit/tag for reproducible publication where practical.

## 6. Important limitations

- The 272-topic catalogue is a strong initial scope architecture, not a proof of exhaustive coverage of every existing protocol, token or jurisdiction.
- The 492 dependency edges are internally reviewed but not independently expert-reviewed.
- The M2 chapters have not yet been independently peer reviewed.
- Source strategies do not mean every source has been fully read; each chapter must state the precise evidence it used.
- Website, CI automation and separate large-dataset storage are not yet implemented.
- Final content licence remains undecided.

## 7. Exact recovery point

For a fresh session:
1. Read `SESSION_RESUME.md`.
2. Read this file, `NEXT_ACTION.md`, `ROADMAP.md`, `DECISION_LOG.md`.
3. Inspect only this repository.
4. Verify latest `main` commit.
5. Continue from `NEXT_ACTION.md`.

The exact next task is **M2-FOUND-01 — complete and source-review the Money/Payment/Settlement chapter**, then update claim/source records, coverage statuses and QA.

## 8. Checkpoint discipline

After each coherent chapter:
- Commit the chapter and diagrams.
- Update source and claim registries.
- Update matrix topic statuses and chapter paths.
- Add source-to-claim locators.
- Run citation, link, terminology, consistency and completeness checks.
- Update this file, NEXT_ACTION and CHANGELOG.
- Re-read committed files from the exact target repository.
