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
- GitHub read/write access verified.
- This is the only authorized repository for this project.
- Do not list, search, inspect, compare, clone or modify any other repository.
- Git history and these control documents are the durable source of project state.

## 2. Completed milestone baselines

### M0 — Repository foundation and continuity: COMPLETE
Project charter, recovery protocol, work-state model, roadmap, research methodology, source policy, chapter template, QA policy and registries are committed. Bootstrap QA exists.

### M1 — Taxonomy and prerequisite architecture: COMPLETE AS AN INITIAL BASELINE
- 272 unique topic IDs in 40 parent/domain groups.
- 492 typed topic-level prerequisite edges.
- 272-row coverage matrix and prerequisite review register.
- External reader assumptions and 21-row original-request traceability matrix.
- Critical dependency corrections and limitations in `01-architecture/M1-TAX-03_REVIEW.md`.
- Structural model has no orphan IDs, self-edges, duplicate edges or cycles. This is a pedagogical baseline, not independent proof of runtime protocol dependency.

## 3. M2 — Foundations, history and core primitives: IN_PROGRESS

### Completed work package — M2-FOUND-01
**Money, payment, clearing and settlement.**
- Main chapter: `02-foundations/01_MONEY_PAYMENT_AND_SETTLEMENT_FA.md`
- Chapter index: `02-foundations/README.md`
- QA: `02-foundations/M2-FOUND-01_QA.md`
- Diagrams:
  - `02-foundations/diagrams/PAYMENT_LIFECYCLE.mmd`
  - `02-foundations/diagrams/GROSS_VS_NET_SETTLEMENT.mmd`
- Chapter length at latest QA: approximately 62,000 characters.
- Covered topic IDs: A01.001–A01.007 and A02.001–A02.006 (13 topics).
- Coverage matrix status for those topics: DRAFTED.
- Source records: SRC-MONEY-0001, SRC-MONEY-0005–0018 and associated Bitcoin introductory references.
- Claim records: CLM-MONEY-0001–0015.
- QA confirms all cited source IDs exist, local links resolve, diagrams exist, main sections are present and the three-bank netting example balances.
- Independent economics, legal and technical review is pending. Chapter is not SOURCE_REVIEWED, AUDITED or COMPLETE.

## 4. Current work package — M2-FOUND-02

**History of cryptography, electronic cash and pre-Bitcoin digital-money systems.**

Planned coverage:
- Classical cryptology and the transition from manual ciphers to mathematical cryptanalysis.
- Shannon's information-theoretic treatment of secrecy.
- Public-key cryptography, Diffie–Hellman, RSA and the separation of encryption, key agreement and signatures.
- Chaumian blind signatures, eCash and DigiCash.
- Hashcash proof-of-work.
- b-money, Bit Gold and RPOW.
- Bitcoin Whitepaper: historical design goals, prior-art lineage and what the document does/does not specify.
- Clear separation between idea, proposal, prototype, trial, commercial deployment and decentralized production network.

Primary sources for these topics are in `00-project-control/SOURCE_REGISTER.md`; more records may be added when specific claims are written.

## 5. Important limitations

- M1 is an initial architecture baseline and remains revisable as chapter research discovers missing topics or dependencies.
- M2-FOUND-01 is drafted but not independently reviewed.
- No M2 chapter should be marked complete merely because the file exists.
- Source strategies do not mean every source has been fully read; each chapter must state the exact evidence and locators it uses.
- Website, CI automation and separate large-dataset storage are not yet implemented.
- Final content licence remains undecided.

## 6. Exact recovery point

For a fresh session:
1. Read `SESSION_RESUME.md`.
2. Read this file, `NEXT_ACTION.md`, `ROADMAP.md`, `DECISION_LOG.md`.
3. Inspect only this repository.
4. Verify latest `main` commit.
5. Continue from `NEXT_ACTION.md`.

The exact next task is **M2-FOUND-02 — History of cryptography, electronic cash and pre-Bitcoin digital-money systems**.

## 7. Checkpoint discipline

After each coherent chapter:
- Commit the chapter and diagrams.
- Update source and claim registries.
- Update coverage topic statuses and chapter paths.
- Run citation, link, terminology, consistency and completeness checks.
- Update this file, NEXT_ACTION and CHANGELOG.
- Re-read committed files from the exact target repository.
