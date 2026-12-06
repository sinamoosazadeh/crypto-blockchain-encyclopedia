# Source Register — Schema and Curation Rules

The source register is an indexed evidence catalogue. It is not a bibliography of everything ever published. A source is added when it supports a planned topic, claim, historical event, implementation detail, or review.

## Required record fields

```yaml
source_id: SRC-AREA-0001
title: "Canonical title"
authors_or_organization: "Author or issuing organization"
canonical_url: "https://..."
source_type: standard | protocol_spec | paper | whitepaper | code | test_vector | audit | incident_report | official_docs | secondary_analysis
evidence_grade: E1 | E2 | E3 | E4 | E5
identifier: "BIP number / RFC / DOI / version / commit / release"
published_or_revised: "YYYY-MM-DD or unknown"
event_date: "YYYY-MM-DD or not_applicable"
accessed: "YYYY-MM-DD"
status: current | draft | superseded | withdrawn | historical | unknown
topics:
  - "Topic ID"
claims_supported:
  - "CLAIM-ID"
locator: "Section, page, line, table, or commit path"
limitations: "Known scope or evidence limitations"
```

## Source quality checks

- The URL is canonical and opens the intended source.
- Author or issuing body is identified.
- Source type and evidence grade are appropriate.
- Version and status are not inferred from a title alone.
- A draft is not described as finalized.
- An implementation document is not treated as a normative standard unless it is one.
- Access date is recorded for living web documents.
- Relevant sections/locators are recorded for long sources.
- The claims supported are listed, not merely the chapter title.

## Stable identifiers

Use area-specific identifiers such as:
- SRC-HIST-xxxx
- SRC-CRYPTO-xxxx
- SRC-BTC-xxxx
- SRC-LN-xxxx
- SRC-ETH-xxxx
- SRC-SEC-xxxx
- SRC-PQC-xxxx
- SRC-REG-xxxx

Identifiers are never reused. If a source is superseded, retain its record and update its status.


---

## Verified foundation source records — initial M2 source pack

**Registry access-date boundary:** 2026-12-06. The date below is the date the source was checked from this research session, not a claim that every source itself was published on that date.

### Money, payment and settlement

#### SRC-MONEY-0001 — CPMI glossary
- **Title:** CPMI glossary
- **Organization:** Committee on Payments and Market Infrastructures (BIS)
- **URL:** https://www.bis.org/committees/cpmi/glossary
- **Type / grade:** Official terminology reference / E3
- **Published/revised:** Living reference; individual term records may carry their own revision dates
- **Accessed:** 2026-12-06
- **Status:** Current living reference at access
- **Topics:** A02.002, A02.003, A02.005, A02.006, I01.009, K02.002
- **Locator:** Terms including clearing, settlement, central bank money, commercial bank money, deferred net settlement, gross settlement, custody and final settlement
- **Limitations:** A glossary is useful for controlled definitions but is not a full textbook or a substitute for system-specific rulebooks.

#### SRC-MONEY-0002 — What is T2?
- **Title:** What is T2?
- **Organization:** European Central Bank / Eurosystem
- **URL:** https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/what-is-t2.en.html
- **Type / grade:** Official system explainer / E3
- **Published:** 2025-07-24
- **Accessed:** 2026-12-06
- **Status:** Official explanatory page
- **Topics:** A02.002, A02.003, A02.005
- **Locator:** Description of T2 as Eurosystem-operated real-time gross settlement system; participant central-bank accounts; debit/credit settlement example
- **Limitations:** The page is an explanatory overview, not the complete legal or technical rulebook for TARGET Services.

#### SRC-MONEY-0003 — CPMI overview
- **Title:** Committee on Payments and Market Infrastructures — Overview
- **Organization:** Bank for International Settlements
- **URL:** https://www.bis.org/committees/cpmi/overview
- **Type / grade:** Official institutional mandate / E3
- **Published/revised:** Living page
- **Accessed:** 2026-12-06
- **Status:** Current at access
- **Topics:** A02.002, A02.003, K02.002
- **Locator:** CPMI remit for safety and efficiency of payment, clearing, settlement and related arrangements
- **Limitations:** Institutional mandate page; individual standards and reports should be cited for substantive requirements.

#### SRC-MONEY-0004 — CPMI payment and FMI statistics
- **Title:** Statistics on payments and financial market infrastructures
- **Organization:** Bank for International Settlements
- **URL:** https://www.bis.org/committees/cpmi/payment
- **Type / grade:** Official statistical data portal / E3
- **Published/revised:** Living portal
- **Accessed:** 2026-12-06
- **Status:** Current at access
- **Topics:** A01.003, A02.001, A02.006
- **Locator:** Red Book statistics coverage, including currency, payment-service providers, cards, cashless payments and FMI activity
- **Limitations:** Definitions, country coverage and observation periods must be read from the specific data release.

### History of electronic cash and cryptographic money

#### SRC-HIST-0001 — Blind Signatures for Untraceable Payments
- **Title:** Blind Signatures for Untraceable Payments
- **Author:** David Chaum
- **Publication:** Advances in Cryptology, CRYPTO '82 proceedings, pages 199–203; bibliographic records identify 1983 proceedings publication
- **DOI:** https://doi.org/10.1007/978-1-4757-0602-4_18
- **Author bibliography:** https://chaum.com/publications/
- **Type / grade:** Peer-reviewed conference proceedings paper / E2
- **Accessed:** 2026-12-06
- **Status:** Historical primary research
- **Topics:** A04.003, A04.004, B05.003, I02.001
- **Locator:** Blind-signature construction and privacy goals in payment systems
- **Limitations:** Historical e-cash design; do not treat it as a blockchain, distributed consensus or Bitcoin implementation.

#### SRC-HIST-0002 — Hashcash: A Denial of Service Counter-Measure
- **Title:** Hashcash — A Denial of Service Counter-Measure
- **Author:** Adam Back
- **Publication date:** 2002-08-01
- **URL:** https://nakamotoinstitute.org/library/hashcash/
- **Alternative archival record:** https://apice.unibo.it/bin/view/Publication/HashcashPaper2002
- **Type / grade:** Original technical paper / E2-E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary source
- **Topics:** A04.005, E04.001, E04.002
- **Locator:** Proof-of-work cost functions, token verification and anti-abuse design
- **Limitations:** Hashcash's original anti-abuse application must be distinguished from Bitcoin's consensus and issuance use of proof of work.

#### SRC-HIST-0003 — b-money
- **Title:** b-money
- **Author:** Wei Dai
- **Date:** 1998-11
- **URL:** https://www.weidai.com/bmoney.txt  
**Archival mirror:** https://nakamotoinstitute.org/library/b-money/
- **Type / grade:** Original proposal / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary proposal
- **Topics:** A04.003, A04.006
- **Locator:** Two proposed protocols for pseudonymous digital money and contract enforcement
- **Limitations:** Proposal, not evidence of a deployed production network.

#### SRC-HIST-0004 — Bit Gold
- **Title:** Bit Gold
- **Author:** Nick Szabo
- **Date:** 2005-12-29
- **Original author page:** https://unenumerated.blogspot.com/2005/12/bit-gold.html  
**Web-archived capture:** https://web.archive.org/web/20060329122942/http://unenumerated.blogspot.com/2005/12/bit-gold.html  
**Curated mirror:** https://nakamotoinstitute.org/bit-gold/
- **Type / grade:** Original proposal / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary proposal; archive provenance must be noted
- **Topics:** A04.003, A04.006, E04.001
- **Locator:** Unforgeably costly bits, proof of work, timestamping and proposed digital scarcity
- **Limitations:** Historical proposal, not a deployed chain. Prefer the author's original publication/author archive when a canonical stable URL is located; the alternative copy is not the preferred canonical citation.

#### SRC-HIST-0005 — Bitcoin: A Peer-to-Peer Electronic Cash System
- **Title:** Bitcoin: A Peer-to-Peer Electronic Cash System
- **Author:** Satoshi Nakamoto
- **Announcement date:** 2008-10-31
- **PDF URL:** https://bitcoin.org/bitcoin.pdf
- **Type / grade:** Original protocol whitepaper / E1
- **Accessed:** 2026-12-06
- **Status:** Historical primary source; the currently hosted PDF may reflect a later revision, so do not equate its current file metadata with the original announcement version
- **Topics:** A04.007, E01.001, E02.001, E04.001
- **Locator:** System model, digital signatures, double spending, timestamping, proof of work and chain selection
- **Limitations:** The whitepaper is a design document, not a complete specification of every current Bitcoin Core consensus, policy, wallet or network behavior.

#### SRC-HIST-0006 — Bitcoin P2P e-cash paper announcement
- **Title:** Bitcoin P2P e-cash paper
- **Author:** Satoshi Nakamoto
- **Date:** 2008-10-31 18:10 UTC
- **URL:** https://satoshi.nakamotoinstitute.org/emails/cryptography/1/
- **Type / grade:** Archived original mailing-list announcement / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary record
- **Topics:** A04.007, A04.008, E01.001
- **Locator:** Original announcement date and summary of the proposal's stated properties
- **Limitations:** The announcement is not itself the full protocol specification.

### Mathematical and cryptographic foundations

#### SRC-CRYPTO-0001 — New Directions in Cryptography
- **Title:** New Directions in Cryptography
- **Authors:** Whitfield Diffie and Martin E. Hellman
- **Publication:** IEEE Transactions on Information Theory, 1976
- **URL:** https://cr.yp.to/bib/1976/diffie.pdf
- **Type / grade:** Foundational peer-reviewed paper / E2
- **Accessed:** 2026-12-06
- **Status:** Historical primary research
- **Topics:** B02.003, B05.001, B05.002, A04.002
- **Locator:** Public-key cryptography, key exchange and the problem of secure key distribution
- **Limitations:** Historical paper; modern deployed protocols require later specifications and security analyses.

#### SRC-CRYPTO-0002 — FIPS 180-4 Secure Hash Standard
- **Title:** Secure Hash Standard (SHS)
- **Organization:** NIST
- **Identifier:** FIPS 180-4
- **URL:** https://csrc.nist.gov/pubs/fips/180-4/upd1/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2015-08-04 (current NIST catalogue listing)
- **Accessed:** 2026-12-06
- **Status:** Listed as Final in NIST hash-function publications at access; NIST has announced a planned revision (FIPS 180-5) to remove SHA-1, so track revision status separately
- **Topics:** B04.004, B04.005, E04.001
- **Locator:** SHA-1 and SHA-2 algorithm definitions; see also NIST FIPS 202 for SHA-3
- **Limitations:** Standard inclusion does not mean every algorithm remains appropriate for every use; SHA-1 transition/deprecation requirements must be considered separately.

#### SRC-CRYPTO-0003 — FIPS 202 SHA-3 Standard
- **Title:** SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions
- **Organization:** NIST
- **Identifier:** FIPS 202
- **URL:** https://csrc.nist.gov/pubs/fips/202/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2015-08-04
- **Accessed:** 2026-12-06
- **Status:** Final in NIST hash-function publications at access
- **Topics:** B04.004, B04.005
- **Locator:** SHA-3 hash functions and extendable-output functions
- **Limitations:** This standard specifies a family distinct from SHA-2; do not treat SHA-3 as a simple replacement that yields identical protocol outputs.

#### SRC-CRYPTO-0004 — FIPS 186-5 Digital Signature Standard
- **Title:** Digital Signature Standard (DSS)
- **Organization:** NIST
- **Identifier:** FIPS 186-5
- **URL:** https://csrc.nist.gov/pubs/fips/186-5/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2023-02-03
- **Accessed:** 2026-12-06
- **Status:** Final; NIST published an errata/potential-updates planning note on 2025-05-12
- **Topics:** B05.003, B05.009
- **Locator:** Approved signature algorithm families and signature-generation/verification requirements
- **Limitations:** Does not standardize Bitcoin Schnorr/BIP-340; Bitcoin's Schnorr rules must be sourced from BIP-340.

#### SRC-CRYPTO-0005 — RFC 2104 HMAC
- **Title:** HMAC: Keyed-Hashing for Message Authentication
- **Authors:** Hugo Krawczyk, Mihir Bellare and Ran Canetti
- **Identifier:** RFC 2104
- **URL:** https://datatracker.ietf.org/doc/html/rfc2104
- **Type / grade:** IETF Informational RFC / E1-E3
- **Published:** 1997-02
- **Accessed:** 2026-12-06
- **Status:** Informational RFC, not an Internet Standards Track specification
- **Topics:** B04.005, I01.003, E07.004
- **Locator:** HMAC construction and security dependence on the underlying hash function
- **Limitations:** The RFC's examples include historically used hash functions; modern algorithm selection must follow current security guidance.

#### SRC-CRYPTO-0006 — RFC 6979 Deterministic DSA/ECDSA
- **Title:** Deterministic Usage of the Digital Signature Algorithm (DSA) and Elliptic Curve Digital Signature Algorithm (ECDSA)
- **Author:** Thomas Pornin
- **Identifier:** RFC 6979
- **URL:** https://www.rfc-editor.org/rfc/rfc6979
- **Type / grade:** Informational RFC / E1-E3
- **Published:** 2013-08
- **Accessed:** 2026-12-06
- **Status:** Informational RFC; not an Internet Standards Track document
- **Topics:** B05.009, B03.004, B04.005
- **Locator:** Deterministic nonce generation for DSA/ECDSA and rationale for avoiding runtime signing randomness
- **Limitations:** Deterministic signing does not remove the need for secure randomness during private-key generation.

#### SRC-CRYPTO-0007 — NIST SP 800-90A Rev. 1
- **Title:** Recommendation for Random Number Generation Using Deterministic Random Bit Generators
- **Organization:** NIST
- **Identifier:** SP 800-90A Rev. 1
- **URL:** https://csrc.nist.gov/pubs/sp/800/90/a/r1/final
- **Type / grade:** NIST Special Publication / E1
- **Accessed:** 2026-12-06
- **Status:** Final catalogue document; NIST notes ongoing work to align/revise 90A with SP 800-90C
- **Topics:** B03.004, B03.005, I01.002
- **Locator:** Deterministic random bit generator mechanisms
- **Limitations:** Must be read together with the entropy-source and RBG-construction guidance; a DRBG cannot create entropy from nothing.

#### SRC-CRYPTO-0008 — NIST SP 800-90B
- **Title:** Recommendation for the Entropy Sources Used for Random Bit Generation
- **Organization:** NIST
- **Identifier:** SP 800-90B
- **URL:** https://csrc.nist.gov/pubs/sp/800/90/b/final
- **Type / grade:** NIST Special Publication / E1
- **Accessed:** 2026-12-06
- **Status:** Final catalogue document at access
- **Topics:** B03.002, B03.003, B03.005, I01.002
- **Locator:** Entropy-source design and validation
- **Limitations:** Validation of an entropy source is contextual; do not infer a device's entropy quality from a marketing claim.

#### SRC-CRYPTO-0009 — NIST SP 800-90C
- **Title:** Recommendation for Random Bit Generator (RBG) Constructions
- **Organization:** NIST
- **Identifier:** SP 800-90C
- **URL:** https://csrc.nist.gov/pubs/sp/800/90/c/final
- **Type / grade:** NIST Special Publication / E1
- **Published:** 2025-09-25
- **Accessed:** 2026-12-06
- **Status:** Final
- **Topics:** B03.004, B03.005, I01.002
- **Locator:** Constructions combining DRBG mechanisms and entropy sources
- **Limitations:** Read with SP 800-90A and 90B; it describes constructions rather than proving the correctness of every product implementation.

### Bitcoin, protocol standards and Lightning

#### SRC-BTC-0001 — Bitcoin Developer Guides
- **Title:** Developer Guides
- **Organization:** Bitcoin.org developer documentation
- **URL:** https://developer.bitcoin.org/devguide/
- **Type / grade:** Official developer reference / E3
- **Accessed:** 2026-12-06
- **Status:** Living documentation
- **Topics:** E01.002, E02.001, E03.001, E04.001, I01.001
- **Locator:** Sections covering block chain, transactions, contracts, wallets, payment processing, operating modes, P2P network and mining
- **Limitations:** Developer guide is explanatory and must be checked against consensus specifications and implementation code for normative claims.

#### SRC-BTC-0002 — Bitcoin Improvement Proposals repository
- **Title:** Bitcoin Improvement Proposals
- **Organization:** Bitcoin BIPs contributors
- **URL:** https://github.com/bitcoin/bips
- **Type / grade:** Primary protocol proposal/specification repository / E1
- **Accessed:** 2026-12-06
- **Status:** Living repository; individual BIPs have distinct statuses
- **Topics:** E01.006, E05.006, E06.001, E06.002, E06.003, E06.004, I01.003
- **Locator:** BIP status index and individual specification files
- **Limitations:** Repository-level status is not a substitute for the status of an individual BIP. Draft, Proposed, Complete, Deployed, Closed and other statuses must not be conflated.

#### SRC-BTC-0003 — Bitcoin Core BIP implementation notes
- **Title:** Bitcoin Core — doc/bips.md
- **Organization:** Bitcoin Core contributors
- **URL:** https://github.com/bitcoin/bitcoin/blob/master/doc/bips.md
- **Type / grade:** Implementation-status document / E3
- **Accessed:** 2026-12-06
- **Status:** Living document on a moving branch; use a commit permalink for reproducible publication
- **Topics:** E05.006, E06.001, E06.002, E06.003
- **Locator:** Notes on BIP-340/341/342 implementation and Taproot activation; PSBT and descriptor support
- **Limitations:** Implementation in Bitcoin Core does not by itself prove universal wallet adoption or identical support in every implementation.

#### SRC-LN-0001 — BOLT specifications
- **Title:** BOLT — Basis of Lightning Technology
- **Organization:** Lightning specifications contributors
- **URL:** https://github.com/lightning/bolts
- **Type / grade:** Primary protocol specification repository / E1
- **Accessed:** 2026-12-06
- **Status:** Repository describes the specifications as in-progress; inspect individual BOLT documents and revision history
- **Topics:** E07.001–E07.010
- **Locator:** BOLT table of contents and specification files
- **Limitations:** Do not imply that every BOLT document is a finalized Internet standard or that every Lightning implementation supports every proposal.

### Post-quantum cryptography

#### SRC-PQC-0001 — FIPS 203 ML-KEM
- **Title:** Module-Lattice-Based Key-Encapsulation Mechanism Standard
- **Organization:** NIST
- **Identifier:** FIPS 203
- **URL:** https://csrc.nist.gov/pubs/fips/203/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2024-08-13
- **Accessed:** 2026-12-06
- **Status:** Final; NIST planning note dated 2025-11-17 identifies an issue to be corrected in a future update/revision
- **Topics:** B05.010, J02.005, J02.006
- **Locator:** ML-KEM algorithm and KEM definition
- **Limitations:** KEM is for establishing shared secret material; it is not a digital signature and is not a drop-in Bitcoin transaction signature scheme.

#### SRC-PQC-0002 — FIPS 204 ML-DSA
- **Title:** Module-Lattice-Based Digital Signature Standard
- **Organization:** NIST
- **Identifier:** FIPS 204
- **URL:** https://csrc.nist.gov/pubs/fips/204/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2024-08-13
- **Accessed:** 2026-12-06
- **Status:** Final; NIST planning note dated 2026-07-31 points to errata/potential updates
- **Topics:** B05.009, J02.005, J02.006
- **Locator:** ML-DSA signature generation and verification
- **Limitations:** NIST's security characterization does not automatically establish integration, consensus compatibility or deployment in a cryptocurrency protocol.

#### SRC-PQC-0003 — FIPS 205 SLH-DSA
- **Title:** Stateless Hash-Based Digital Signature Standard
- **Organization:** NIST
- **Identifier:** FIPS 205
- **URL:** https://csrc.nist.gov/pubs/fips/205/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 2024-08-13
- **Accessed:** 2026-12-06
- **Status:** Final
- **Topics:** B04.004, B05.009, J02.005, J02.006
- **Locator:** SLH-DSA stateless hash-based signature scheme
- **Limitations:** Signature size, computation, statefulness distinction and application interface must be evaluated for each target protocol; this is not a drop-in legacy Bitcoin script change.
