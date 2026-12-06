# Next Action — M2-FOUND-02

**Milestone:** M2 — Foundations, history and core primitives  
**Work package:** M2-FOUND-02 — History of cryptography, electronic cash and pre-Bitcoin digital money  
**Status:** `IN_PROGRESS`

## Objective

Produce a source-backed history chapter that explains the evolution from classical cryptology to modern public-key cryptography, privacy-preserving electronic cash, proof-of-work systems and Bitcoin. The chapter must avoid a false linear "Bitcoin was invented from nothing" story and must distinguish conceptual predecessors from deployed systems.

## Primary deliverable

`02-foundations/02_HISTORY_OF_CRYPTOGRAPHY_AND_DIGITAL_CASH_FA.md`

## Required scope

1. Classical cryptology: substitution/transposition, frequency analysis, polyalphabetic ciphers, rotor systems and the evolution toward mechanized cryptanalysis.
2. Mathematical foundations of modern cryptology, including Shannon's 1949 information-theoretic treatment and the historical development of secrecy-system analysis.
3. Public-key cryptography: GCHQ's historically earlier classified work, Diffie–Hellman 1976, RSA 1977/1978 and why public-key encryption, key agreement and digital signatures are distinct.
4. Chaumian blind signatures (1982) and the privacy goals/trust assumptions of electronic cash.
5. DigiCash/eCash: company history, bank-issued digital coins, blinded withdrawal, serial numbers, double-spend checking, user wallet/software and commercial trials; clearly attribute company-reported claims.
6. Hashcash: anti-abuse proof-of-work motivation, cost functions, verification, timestamping and difference from cryptocurrency consensus.
7. b-money (1998): proposal, distributed accounting, pseudonymity, proof-of-work-related ideas and limitations; do not imply production deployment.
8. Bit Gold (2005): scarce costly bits, proof-of-work chains and trusted timestamping; note archival provenance and proposal status.
9. RPOW (2004): reusable proof-of-work, trusted server/coprocessor assumptions and why this is not decentralized consensus.
10. Bitcoin Whitepaper (2008): original announcement date, double-spending problem, signatures, timestamping, proof of work, longest-work chain, incentives and limitations.
11. Historical taxonomy: idea, paper/proposal, prototype, pilot, commercial product, deployed service, decentralized protocol and active production network.
12. Compare the predecessors using a matrix: issuer/trust anchor, ledger model, double-spend defense, privacy, transferability, deployment status, dependence on trusted hardware/servers and failure model.
13. Include a chronology diagram, a concept-lineage diagram, a precise glossary, misconceptions and open historical questions.

## Evidence requirements

- Primary papers: Shannon 1949, Diffie–Hellman 1976, RSA 1977 technical memo/1978 publication, Chaum 1982.
- Original author/proposal records: Hashcash, b-money, Bit Gold, RPOW and Bitcoin's mailing-list announcement.
- DigiCash company press release may be used for company-reported product and pilot details, but attribute claims and do not treat them as independent security evaluation or proof of wide adoption.
- Distinguish public historical documentation from later retrospective accounts.
- Record original publication date separately from archive/crawl date.
- Every material claim needs a source ID and precise locator.

## Registries and QA

- Add source records for Shannon, RSA and the GCHQ historical record.
- Add claims in CLAIMS_REGISTER.md for historical dates, system designs and deployment status.
- Map covered history topics in COVERAGE_MATRIX.csv (A04.001–A04.010 and relevant B topics).
- Create:
  - `02-foundations/02_HISTORY_OF_CRYPTOGRAPHY_AND_DIGITAL_CASH_FA.md`
  - `02-foundations/diagrams/CRYPTOGRAPHY_AND_ECASH_TIMELINE.mmd`
  - `02-foundations/diagrams/DIGITAL_CASH_LINEAGE.mmd`
  - `02-foundations/M2-FOUND-02_QA.md`
- Check source IDs, chronology consistency, deployment-status labels, links, diagram structure and comparison-matrix consistency.
- Do not mark historical topics COMPLETE without independent historical/technical review.

## Next work package after M2-FOUND-02

M2-FOUND-03 — Computer-science foundations for cryptographic and distributed protocols.
