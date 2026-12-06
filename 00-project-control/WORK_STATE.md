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
- GitHub read/write access has been tested by successful file creation and updates.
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

### M2-FOUND-01 — Money, payment, clearing and settlement
- Chapter: `02-foundations/01_MONEY_PAYMENT_AND_SETTLEMENT_FA.md`
- QA: `02-foundations/M2-FOUND-01_QA.md`
- Two editable Mermaid diagrams.
- 13 A01/A02 topic IDs marked DRAFTED.
- 15 claim records and a version-aware IMF/BIS/ECB/Bank of England source pack.
- Source-reference and structural QA passed; independent economic/legal/technical review pending.

### M2-FOUND-02 — History of cryptography, electronic cash and Bitcoin precursors
- Chapter: `02-foundations/02_HISTORY_OF_CRYPTOGRAPHY_AND_DIGITAL_CASH_FA.md`
- QA: `02-foundations/M2-FOUND-02_QA.md`
- Chronology and digital-cash lineage diagrams.
- 19 historical claim records; canonical/alternate source relationships indexed in SOURCE_REGISTER.md.
- 13 topic IDs marked DRAFTED: A04.001–A04.007, B03.006, B04.001–B04.002 and B05.001–B05.003.
- A04.008 remains open because the chapter only gives limited Bitcoin announcement/Genesis context.
- Initial structural/source-reference QA passed; independent historical/technical review pending.

### M2-FOUND-03 — Computer-science foundations for cryptographic and distributed protocols
- Chapter: `02-foundations/03_COMPUTER_SCIENCE_FOUNDATIONS_FA.md`
- QA: `02-foundations/M2-FOUND-03_QA.md`
- Diagrams: computer system stack; data structures and Merkle tree.
- Covers binary/hex, integer representation, endianness, character encoding, serialization/parsing, data structures, Big-O, CPU/memory, OS, concurrency, databases and software engineering.
- 12 topic IDs marked DRAFTED: L01.001–L01.007, L02.001–L02.003, B01.003 and B01.005.
- L02.004–L02.007 remain open; the chapter does not claim deep coverage of replicated databases, hardware security, virtualization or infrastructure operations.
- Initial structural/source-reference QA recorded; independent technical review pending.

### M2-FOUND-04 — Mathematics, number theory and algebra for cryptography
- Chapter: `02-foundations/04_MATHEMATICS_NUMBER_THEORY_AND_ALGEBRA_FA.md`
- QA: `02-foundations/M2-FOUND-04_QA.md`
- Diagrams: modular arithmetic/groups; elliptic-curve group operation.
- Covers discrete mathematics, proof methods, combinatorics, divisibility, primes, gcd, modular arithmetic, modular inverse, Euler/Fermat, RSA relationships, groups, finite fields, linear algebra and elliptic-curve group operations.
- 14 topic IDs mapped as DRAFTED: B01.001–B01.008 and B02.001–B02.006.
- Numerical checks: inverse 17 mod 43 = 38; toy RSA p=5/q=11 example returns plaintext 7; toy curve over GF(17) gives 2G=(6,3), 3G=(10,6), 4G=(3,1).
- Examples are educational only; toy values are not secure.
- Initial mathematical and source-reference QA recorded; independent review pending.

## 4. Current work package — M2-FOUND-05

**Probability, entropy, randomness and key generation.**

Target chapter:
`02-foundations/05_PROBABILITY_ENTROPY_RANDOMNESS_AND_KEY_GENERATION_FA.md`

Planned coverage:
- Probability spaces, events, conditional probability, independence and Bayes' theorem.
- Discrete/continuous distributions, expectation, variance and tail probabilities.
- Shannon entropy, min-entropy, conditional entropy and mutual information.
- Random variables, sampling, uniformity, bias and distribution testing.
- Physical entropy sources, entropy estimation, conditioning and DRBGs.
- Cryptographically secure pseudorandom number generators and seed lifecycle.
- Nonces, salts, IVs, counters and uniqueness/unpredictability distinctions.
- Key generation, entropy requirements, deterministic derivation and seed safety.
- Failure modes: weak RNG, seed reuse, biased sampling, low-entropy wallets, nonce reuse and entropy-source compromise.
- Worked entropy calculations and examples relevant to wallet seeds and signature nonces.

## 5. Current M2 status and limitations

- M2-FOUND-01: DRAFTED; independent review pending.
- M2-FOUND-02: DRAFTED; independent historical/technical review pending.
- M2-FOUND-03: DRAFTED; independent technical review pending.
- M2-FOUND-04: DRAFTED; independent mathematical/cryptographic review pending.
- M2-FOUND-05: IN_PROGRESS (planning/source discovery).
- No topic is COMPLETE merely because it has a catalogue entry or an existing file.
- A source record is not proof that the entire source has been read; chapters must list exact evidence and locators.

## 6. Important limitations

- M1 is an initial architecture baseline and remains revisable as chapter research discovers missing topics or dependencies.
- Chapters M2-FOUND-01 through M2-FOUND-04 are drafts, not peer-reviewed or independently audited references.
- The Mermaid files have structural inspection but no independent renderer validation yet.
- Website, CI automation and separate large-dataset storage are not implemented.
- Final content licence remains undecided.

## 7. Exact recovery point

For a fresh session:
1. Read `SESSION_RESUME.md`.
2. Read this file, `NEXT_ACTION.md`, `ROADMAP.md`, `DECISION_LOG.md`.
3. Inspect only this repository.
4. Verify latest `main` commit.
5. Continue from `NEXT_ACTION.md`.

The exact next task is **M2-FOUND-05 — Probability, entropy, randomness and key generation**.

## 8. Checkpoint discipline

After each coherent chapter:
- Commit the chapter and diagrams.
- Update source and claim registries.
- Update coverage topic statuses and chapter paths.
- Run citation, link, terminology, consistency and completeness checks.
- Update this file, NEXT_ACTION and CHANGELOG.
- Re-read committed files from the exact target repository.
