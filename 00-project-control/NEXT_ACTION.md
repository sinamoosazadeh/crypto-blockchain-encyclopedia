# Next Action — M2-FOUND-01

**Milestone:** M2 — Foundations, history and core primitives  
**Work package:** M2-FOUND-01 — Money, monetary forms, payment systems, clearing and settlement  
**Status:** `IN_PROGRESS`

## Objective

Produce the first fully developed, source-backed foundation chapter. It must teach money and payment-system concepts from first principles without assuming prior economics or banking knowledge.

## Primary deliverable

`02-foundations/01_MONEY_PAYMENT_AND_SETTLEMENT_FA.md`

## Required scope

1. Definition, functions and properties of money; distinguish the common three-function model from the four-function IMF statistical/manual formulation.
2. Commodity money, representative money, fiat money, credit money, central-bank liabilities and commercial-bank deposits.
3. Money stock, monetary aggregates, liquidity and purchasing power; state that definitions differ across jurisdictions and statistical manuals.
4. Payment instruments, payment systems and transfer instructions.
5. Authorization, authentication, clearing, settlement, reconciliation and finality.
6. Gross/net settlement; RTGS, deferred net settlement and hybrid/queued liquidity-saving mechanisms.
7. Settlement asset and the difference between commercial-bank money and central-bank money.
8. Counterparty, principal, liquidity, operational, legal and settlement risks.
9. Worked examples: a bank-to-bank T2 payment, a card payment lifecycle, and a simplified net settlement batch.
10. Compare conventional account-based payment infrastructure with Bitcoin's UTXO and validation/settlement model only to the extent needed to establish foundational boundaries.
11. Explain what blockchain/crypto does and does not replace in payment, clearing, custody and settlement.
12. Include diagrams, a precise glossary, misconceptions, open questions and further reading.

## Evidence requirements

- Use the IMF Monetary and Financial Statistics Manual / Compilation Guide for the four function framing and monetary aggregate concepts.
- Use BIS CPMI glossary definitions for payment, clearing, settlement, settlement asset, final settlement, central-bank money, commercial-bank money, gross settlement and net settlement.
- Use BIS Principles for Financial Market Infrastructures (PFMI), especially Principle 9, for the preference and risk considerations around central-bank money.
- Use the ECB's official T2 material as a current operational example, recording publication/access date.
- Use primary Bitcoin Developer Guide/specification references for the comparative section.
- Every material claim must carry source IDs and a precise locator in the chapter.

## Registries and QA

- Add or update source records in SOURCE_REGISTER.md.
- Add material claims in CLAIMS_REGISTER.md.
- Map chapter topic IDs in COVERAGE_MATRIX.csv, including the relevant A01/A02 subtopics.
- Mark only as DRAFTED or SOURCE_REVIEWED after actual checks; do not mark COMPLETE without independent technical/editorial review.
- Create `02-foundations/M2-FOUND-01_QA.md`.
- Verify internal links, citation IDs, CSV shape, source locators, arithmetic in worked examples and diagram consistency.

## Done criteria

- The chapter is committed and all mandatory sections exist.
- Important terms are distinguished and accurately used.
- The worked settlement examples balance and show where legal/technical finality arises.
- Source and claim registers link to the chapter's material claims.
- Coverage statuses and chapter paths are accurate.
- QA report records passed tests and residual limitations.
- Work-state and next-action checkpoint are updated.

## Following work package

After M2-FOUND-01, proceed to **M2-FOUND-02 — History of cryptography, electronic cash and pre-Bitcoin digital-money systems**, including Chaumian e-cash/DigiCash, Hashcash, b-money, Bit Gold and RPOW. Keep proposal, prototype, trial, commercial deployment and decentralized network categories distinct.
