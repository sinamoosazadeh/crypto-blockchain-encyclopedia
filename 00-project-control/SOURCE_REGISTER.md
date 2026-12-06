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


## Additional M2 foundation sources

### Monetary concepts and financial-market infrastructure

#### SRC-MONEY-0005 — IMF Monetary and Financial Statistics Manual and Compilation Guide, Chapter 6
- **Title:** Monetary and Financial Statistics Manual and Compilation Guide — Chapter 6: Money, Liquidity, Credit, and Debt
- **Organization:** International Monetary Fund
- **URL:** https://www.elibrary.imf.org/display/book/9781513579191/ch06.xml
- **Type / grade:** Official statistical manual / E1-E3
- **Published:** 2016
- **Accessed:** 2026-12-06
- **Status:** Official manual; verify against later IMF statistical revisions before country-specific aggregate claims
- **Topics:** A01.001–A01.007, A02.002, A02.003
- **Locator:** Section A, basic functions of money; sections on broad money, monetary base, liquidity, issuers and holders
- **Limitations:** Statistical framework and compilation guidance; national definitions of monetary aggregates can differ.

#### SRC-MONEY-0006 — Principles for Financial Market Infrastructures (PFMI)
- **Title:** Principles for Financial Market Infrastructures
- **Organizations:** Committee on Payment and Settlement Systems (now CPMI), and IOSCO
- **URL:** https://www.bis.org/cpmi/publ/d101a.pdf
- **Type / grade:** International standards / E1
- **Published:** 2012-04
- **Accessed:** 2026-12-06
- **Status:** Foundational international standard; check subsequent guidance and implementation assessments for current application
- **Topics:** A02.002–A02.006, A01.005, I01.009
- **Locator:** Principle 8 (Settlement finality), Principle 9 (Money settlements), Principle 17 (Operational risk), and relevant key considerations
- **Limitations:** Applies to financial market infrastructures within its scope; it is not a universal payment law and does not directly define blockchain consensus finality.

#### SRC-MONEY-0007 — What is T2?
- **Title:** What is T2?
- **Organization:** European Central Bank / Eurosystem
- **URL:** https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/what-is-t2.en.html
- **Type / grade:** Official system explainer / E3
- **Published:** 2025-07-24
- **Accessed:** 2026-12-06
- **Status:** Official explanatory page
- **Topics:** A02.002, A02.003, A02.005
- **Locator:** T2 ownership/operation; RTGS description; bank A debit and bank B credit in central-bank accounts
- **Limitations:** High-level explainer; not the detailed TARGET service rulebook. For exact implementation and message behavior, cite the dated T2 User Handbook.

#### SRC-MONEY-0008 — T2 User Handbook R2026.JUN, RTGS
- **Title:** T2 User Handbook R2026.JUN — Real-Time Gross Settlement (RTGS)
- **Organization:** European Central Bank / Eurosystem
- **URL:** https://www.ecb.europa.eu/paym/target/t2/prouse/shared/pdf/uhb-r2026-jun-rtgs.pdf
- **Type / grade:** Official operational handbook / E1-E3
- **Version:** R2026.JUN
- **Accessed:** 2026-12-06
- **Status:** Versioned handbook
- **Topics:** A02.002, A02.003, A02.005, A02.006
- **Locator:** Introduction to RTGS; cash accounts; liquidity management; message interactions
- **Limitations:** Operational details are version-specific and should not be generalized to all RTGS systems.

### Historical electronic cash and reusable proof of work

#### SRC-HIST-0007 — eCash historical record
- **Title:** eCash — historical chronology and technical descriptions
- **Author/organization:** David Chaum / Chaum.com
- **URL:** https://chaum.com/ecash/
- **Type / grade:** Author/company historical archive / E3
- **Accessed:** 2026-12-06
- **Status:** Historical archive maintained by the founder; some statements are retrospective/self-authored
- **Topics:** A04.003, A04.004, I02.001
- **Locator:** 1982 blind-signature publication; 1994 digital cash payment chronology; 1995 trial references
- **Limitations:** Treat historical "first" claims as attributed claims unless independently corroborated; this is not a neutral peer-reviewed history.

#### SRC-HIST-0008 — DigiCash and Deutsche Bank eCash press release
- **Title:** DigiCash's Ecash to be Issued by Deutsche Bank
- **Organization:** DigiCash bv
- **Date:** 1996-05-07
- **URL:** https://chaum.com/wp-content/uploads/2022/01/05-07-96-DigiCash_s-Ecash%E2%84%A2-to-be-Issued-by-Deutsche-Bank.pdf
- **Type / grade:** Original company press release / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary corporate statement
- **Topics:** A04.004, A03.001, B05.003, I02.001
- **Locator:** Pilot project with Deutsche Bank; user software and downloadable coins; blinded serial-number envelopes; double-spend checking; company description of the system
- **Limitations:** Company-reported product and performance claims must be attributed and not treated as independent security evaluation or proof of wide adoption.

#### SRC-HIST-0009 — RPOW announcement
- **Title:** RPOW — Reusable Proofs of Work
- **Author:** Hal Finney
- **Date:** 2004-08-15
- **URL:** https://nakamotoinstitute.org/library/rpow/
- **Original forwarded mailing-list archive:** https://www.metzdowd.com/pipermail/cryptography/2004-August/007362.html
- **Type / grade:** Original technical announcement / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical prototype announcement
- **Topics:** A04.005, A04.006, E04.001, B05.003, L02.005
- **Locator:** Hashcash-based server; reusable proofs; secure coprocessor/attestation approach
- **Limitations:** RPOW relied on a trusted server and secure hardware assumptions; it was not a decentralized consensus network or Bitcoin-like blockchain.

### Bitcoin protocol and wallet specifications

#### SRC-BTC-0004 — BIP-141 Segregated Witness
- **Title:** Segregated Witness (Consensus layer)
- **Identifier:** BIP-141
- **Authors:** Eric Lombrozo, Johnson Lau and Pieter Wuille
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
- **Type / grade:** Primary consensus specification / E1
- **Assigned:** 2015-12-21
- **Status:** Deployed (as reported by the BIP document at access)
- **Accessed:** 2026-12-06
- **Topics:** E05.001–E05.006, E02.003
- **Locator:** Abstract; witness structure; witness commitment; transaction weight; backwards-compatible deployment
- **Limitations:** BIP-141 is a consensus specification; relay policy, wallet support and service adoption require separate evidence.

#### SRC-BTC-0005 — BIP-340 Schnorr signatures
- **Title:** Schnorr Signatures for secp256k1
- **Identifier:** BIP-340
- **Authors:** Pieter Wuille, Jonas Nick and Tim Ruffing
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
- **Type / grade:** Primary cryptographic/protocol specification / E1
- **Assigned:** 2020-01-19
- **Status:** Deployed (per BIP repository at access)
- **Accessed:** 2026-12-06
- **Topics:** B05.003, B05.009, E06.001, E06.006
- **Locator:** Signature encoding, tagged hashes, key prefixing, nonce generation and verification
- **Limitations:** Schnorr signatures are not post-quantum; they use secp256k1 and rely on elliptic-curve discrete-log assumptions.

#### SRC-BTC-0006 — BIP-341 Taproot
- **Title:** Taproot: SegWit version 1 spending rules
- **Identifier:** BIP-341
- **Authors:** Pieter Wuille, Jonas Nick and Anthony Towns
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki
- **Type / grade:** Primary consensus specification / E1
- **Assigned:** 2020-01-19
- **Status:** Deployed (per BIP repository at access)
- **Accessed:** 2026-12-06
- **Topics:** E06.002, E06.003, E06.005, E06.007, E06.008
- **Locator:** Output type; key-path and script-path spending; Merkle branches; signature validation; security and deployment
- **Limitations:** Taproot is a deployed consensus upgrade, not a new independent blockchain or a post-quantum signature system.

#### SRC-BTC-0007 — BIP-342 Tapscript
- **Title:** Validation of Taproot Scripts
- **Identifier:** BIP-342
- **Authors:** Pieter Wuille, Jonas Nick and Anthony Towns
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
- **Type / grade:** Primary consensus specification / E1
- **Assigned:** 2020-01-19
- **Status:** Deployed; requires BIP-340 and BIP-341 (per BIP document at access)
- **Accessed:** 2026-12-06
- **Topics:** E06.004, E06.003
- **Locator:** Tapscript semantics and script-path validation conditions
- **Limitations:** BIP-342 does not define the entire Taproot output/commitment mechanism; it specifies the initial scripting system under BIP-341.

#### SRC-WALLET-0001 — BIP-32 Hierarchical Deterministic Wallets
- **Title:** Hierarchical Deterministic Wallets
- **Identifier:** BIP-32
- **Author:** Pieter Wuille
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki
- **Type / grade:** Wallet specification / E1
- **Assigned:** 2012-02-11
- **Status:** Deployed (per BIP document at access)
- **Accessed:** 2026-12-06
- **Topics:** I01.002, I01.003, I01.008
- **Locator:** Master key generation, child key derivation, extended public/private keys and test vectors
- **Limitations:** BIP-32 defines deterministic key hierarchies; it does not define every wallet backup, mnemonic or address policy.

#### SRC-WALLET-0002 — BIP-39 Mnemonic code
- **Title:** Mnemonic code for generating deterministic keys
- **Identifier:** BIP-39
- **Authors:** Marek Palatinus, Pavol Rusnak, Aaron Voisine and Sean Bowe
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki
- **Type / grade:** Wallet specification / E1
- **Assigned:** 2013-09-10
- **Status:** Deployed in the BIP repository at access
- **Accessed:** 2026-12-06
- **Topics:** I01.002, I01.008
- **Locator:** Entropy-to-mnemonic conversion, checksum, wordlists, mnemonic-to-seed PBKDF2 and test vectors
- **Limitations:** BIP-39 is a mnemonic-to-seed convention, not a complete wallet standard; compatibility is not guaranteed by the phrase alone without passphrase and derivation-path context.

#### SRC-ETH-0001 — Ethereum Whitepaper and present-day caveat
- **Title:** Ethereum Whitepaper — A Next-Generation Smart Contract and Decentralized Application Platform
- **Author:** Vitalik Buterin
- **Original publication:** 2014
- **URL:** https://ethereum.org/whitepaper/
- **Type / grade:** Original platform whitepaper / E1
- **Accessed:** 2026-12-06
- **Status:** Historical primary design document, explicitly not a complete description of present-day Ethereum
- **Topics:** A04.009, F01.001, F01.002, F02.001
- **Locator:** Official page's warning that the 2014 paper predates launch and no longer reflects the system after more than a decade of development; original paper retained for historical context
- **Limitations:** Use current specifications and execution/consensus documentation for present-day behavior.


#### SRC-MONEY-0009 — CPMI Cross-border payments programme
- **Title:** CPMI Cross-border payments programme — Overview
- **Organization:** Bank for International Settlements / CPMI
- **URL:** https://www.bis.org/committees/cpmi/cross-border-payments/overview
- **Type / grade:** Official programme and policy overview / E3
- **Accessed:** 2026-12-06
- **Status:** Living programme page
- **Topics:** A02.004, A02.006, C01.005, H02.006, K02.002
- **Locator:** Three priority themes: payment system interoperability/extension, cross-border data exchange and message standards, legal/regulatory/supervisory frameworks
- **Limitations:** Programme overview; individual reports should be cited for detailed requirements or measured results.

#### SRC-MONEY-0010 — Correspondent banking network and statistics
- **Title:** CPMI payment and financial market infrastructure statistics — correspondent banking data
- **Organization:** Bank for International Settlements / CPMI
- **URL:** https://www.bis.org/committees/cpmi/payment
- **Type / grade:** Official statistical and explanatory portal / E3
- **Accessed:** 2026-12-06
- **Status:** Living portal
- **Topics:** A02.004, A02.006
- **Locator:** CPMI quantitative review; explanation that correspondent banks provide local account/payment services for banks abroad; payment chains may involve multiple intermediaries and SWIFT messages instructing account debits/credits
- **Limitations:** Read the linked data methodology and country/period coverage before interpreting quantitative trends.

#### SRC-MONEY-0011 — Cross-border payment technologies
- **Title:** Cross-border payment technologies: innovations and challenges
- **Organization:** Bank for International Settlements
- **Identifier:** BIS Papers No. 167
- **URL:** https://www.bis.org/publications/paper-167-cross-border-payment-technologies-innovations-and-challenges
- **Published:** 2026-03-11
- **Accessed:** 2026-12-06
- **Type / grade:** Institutional research paper / E2-E3
- **Status:** Published paper
- **Topics:** A02.004, A02.006, C01.005, H02.006
- **Locator:** Cross-border payment frictions, interoperability constraints, message standards, institutional differences and role of public-sector coordination
- **Limitations:** Authors' views may not represent the official views of BIS or member central banks; distinguish analysis from formal standards.

#### SRC-MONEY-0012 — Harmonised ISO 20022 data requirements
- **Title:** Harmonised ISO 20022 data requirements for enhancing cross-border payments — Updated report
- **Organization:** Bank for International Settlements / CPMI
- **Published:** 2026-02-26
- **URL:** https://www.bis.org/publications/harmonised-iso-20022-data-requirements-enhancing-cross-border-payments-updated-report
- **Type / grade:** CPMI technical policy report / E3
- **Accessed:** 2026-12-06
- **Status:** Published updated report
- **Topics:** A02.004, A02.006, C01.005
- **Locator:** Harmonised structured-data requirements and ISO 20022 migration considerations
- **Limitations:** ISO 20022 is a financial messaging standard; it is not itself a settlement asset, payment network, consensus protocol or guarantee of faster settlement.

#### SRC-MONEY-0013 — Cross-border payment system interlinking
- **Title:** Interlinking payment systems and the role of application programming interfaces: a framework for cross-border payments
- **Organization:** CPMI / BIS and partner international bodies
- **URL:** https://www.bis.org/publications/interlinking-payment-systems-and-role-application-programming-interfaces-framework-cross-border-payments.pdf
- **Type / grade:** Official technical framework / E3
- **Accessed:** 2026-12-06
- **Status:** Published framework
- **Topics:** A02.004, A02.006, C01.005, H02.006
- **Locator:** Executive summary on interlinking payment systems, shortening payment chains and reducing reliance on correspondent intermediaries
- **Limitations:** Framework-level analysis; actual interlinking arrangements have distinct technical, legal and settlement designs.


#### SRC-MONEY-0014 — IMF Monetary Policy and Central Banking
- **Title:** Monetary Policy and Central Banking
- **Organization:** International Monetary Fund
- **URL:** https://www.imf.org/en/About/Factsheets/Sheets/2023/Monetary-policy-and-central-banking
- **Type / grade:** Official policy explainer / E3
- **Published:** 2023; last updated 2025-04
- **Accessed:** 2026-12-06
- **Status:** Official explainer, updated April 2025
- **Topics:** A01.004, A01.006, A05.006
- **Locator:** Price stability, monetary-policy instruments, open-market operations and transmission to interest rates/economic activity
- **Limitations:** High-level overview; central-bank operational frameworks differ and should be sourced to each central bank.

#### SRC-MONEY-0015 — ECB Open Market Operations
- **Title:** Open market operations
- **Organization:** European Central Bank / Eurosystem
- **URL:** https://www.ecb.europa.eu/mopo/implement/omo/html/index.en.html
- **Type / grade:** Official monetary-policy operations documentation / E3
- **Accessed:** 2026-12-06
- **Status:** Living official documentation
- **Topics:** A01.004, A01.003, A02.003
- **Locator:** OMO functions: signaling monetary-policy stance, liquidity management and steering short-term interest rates; MRO, LTRO and fine-tuning operations
- **Limitations:** Describes the Eurosystem operational framework; do not generalize its exact instruments or procedures to all central banks.

#### SRC-MONEY-0016 — Supervisory guidance for managing risks associated with FX settlement transactions
- **Title:** Supervisory guidance for managing risks associated with the settlement of foreign exchange transactions
- **Organization:** Basel Committee on Banking Supervision / BIS
- **URL:** https://www.bis.org/publications/201302-guidelines-supervisory-guidance-managing-risks-associated-settlement-foreign-exchange-transactions
- **Type / grade:** Supervisory guidance / E1-E3
- **Published:** 2013-02
- **Accessed:** 2026-12-06
- **Status:** Published guidance
- **Topics:** A02.005, A02.006, A01.005
- **Locator:** Principal, replacement-cost and liquidity risks; recommendation to use PvP settlement where practicable
- **Limitations:** Guidance is focused on banks' FX settlement risks; application depends on product, counterparties and settlement arrangement.

#### SRC-MONEY-0017 — FX settlement risk and the 2025 BIS Triennial Survey
- **Title:** Uncovering FX settlement risk: new measures from the 2025 BIS Triennial Survey
- **Organization:** Bank for International Settlements
- **URL:** https://www.bis.org/publications/qr-202606/uncovering-fx-settlement-risk-new-measures-2025-bis-triennial-survey
- **Type / grade:** Official statistical/analytical article / E3
- **Published:** 2026-06
- **Accessed:** 2026-12-06
- **Status:** Published; based on April 2025 Triennial Survey and updated methodology
- **Topics:** A02.005, A02.006, A05.006
- **Locator:** Payment-versus-payment, pre-settlement netting and gross bilateral settlement categories; principal-risk explanation
- **Limitations:** Survey-based aggregate estimates; do not generalize exact percentages to every currency pair, institution or transaction type.


#### SRC-MONEY-0018 — Money creation in the modern economy
- **Title:** Money creation in the modern economy
- **Authors:** Michael McLeay, Amar Radia and Ryland Thomas, Bank of England Monetary Analysis Directorate
- **Organization:** Bank of England
- **URL:** https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in-the-modern-economy
- **Publication:** Quarterly Bulletin 2014 Q1; published 2014-03-14
- **Type / grade:** Central-bank research/explanatory paper / E2-E3
- **Accessed:** 2026-12-06
- **Status:** Published historical analysis; use as an explanatory account, not as a universal description of every country's institutional details
- **Topics:** A01.003, A01.005, A01.006, A02.002
- **Locator:** Commercial-bank lending and simultaneous deposit creation; limits on money creation; deposit destruction through loan repayment; interaction with monetary policy
- **Limitations:** The paper describes modern banking mechanisms with a UK/Bank of England framing. The operational details and regulatory constraints differ across countries.


### Additional history-of-cryptography sources

#### SRC-CRYPTO-0010 — Communication Theory of Secrecy Systems
- **Title:** Communication Theory of Secrecy Systems
- **Author:** Claude E. Shannon
- **Publication:** Bell System Technical Journal, Vol. 28, Issue 4, pp. 656–715
- **Publication date:** 1949-10
- **DOI:** https://doi.org/10.1002/j.1538-7305.1949.tb00928.x
- **Publisher page:** https://onlinelibrary.wiley.com/doi/10.1002/j.1538-7305.1949.tb00928.x
- **Type / grade:** Foundational peer-reviewed paper / E2
- **Accessed:** 2026-12-06
- **Status:** Historical primary research; paper notes that material originally appeared in a confidential 1945 report later declassified
- **Topics:** A04.001, B04.001, B03.006, B04.004
- **Locator:** Introduction and mathematical treatment of secrecy systems, perfect secrecy and information-theoretic properties
- **Limitations:** Shannon's 1949 paper is a theoretical foundation, not a practical protocol specification or a complete history of cryptography.

#### SRC-CRYPTO-0011 — RSA: A Method for Obtaining Digital Signatures and Public-Key Cryptosystems
- **Title:** A Method for Obtaining Digital Signatures and Public-Key Cryptosystems
- **Authors:** Ronald L. Rivest, Adi Shamir and Leonard M. Adleman
- **Technical report:** MIT-LCS-TM-082, issued 1977-04
- **Journal publication:** Communications of the ACM, Vol. 21, No. 2, pp. 120–126, 1978-02
- **MIT repository record:** https://dspace.mit.edu/entities/publication/a2e09fea-6f05-48a5-9ce9-5073dfcde567
- **Author-hosted paper:** https://people.csail.mit.edu/rivest/pubs/RSA78.pdf
- **DOI:** https://doi.org/10.1145/359340.359342
- **Type / grade:** Original public-key cryptography paper / E2
- **Accessed:** 2026-12-06
- **Status:** Historical primary research
- **Topics:** A04.002, B02.001, B02.002, B05.001, B05.003, B05.009
- **Locator:** Public-key cryptosystem definition; trapdoor one-way functions; RSA construction; signature and encryption discussion
- **Limitations:** RSA's historical role must not obscure the separate conceptual roles of encryption, key agreement and signatures. The original paper is not a modern safe-parameter or implementation guide.

#### SRC-CRYPTO-0012 — GCHQ historical account of James Ellis
- **Title:** James Ellis
- **Organization:** UK Government Communications Headquarters (GCHQ)
- **URL:** https://www.gchq.gov.uk/person/james-ellis
- **Type / grade:** Official institutional historical account / E3
- **Accessed:** 2026-12-06
- **Status:** Official retrospective account of previously classified work
- **Topics:** A04.001, A04.002, B05.001, B05.002
- **Locator:** GCHQ account of Ellis's non-secret encryption idea, work with Clifford Cocks and Malcolm Williamson, and the later public release of the discovery
- **Limitations:** Attribute chronology and priority statements to GCHQ. Distinguish classified institutional work from public academic publication and independent development by Diffie and Hellman.

#### SRC-CRYPTO-0013 — New Directions in Cryptography (publisher/society record)
- **Title:** New Directions in Cryptography
- **Authors:** Whitfield Diffie and Martin E. Hellman
- **Publication:** IEEE Transactions on Information Theory, Vol. 22, No. 6, pp. 644–654
- **Published:** 1976-11
- **DOI:** https://doi.org/10.1109/TIT.1976.1055638
- **IEEE Information Theory Society page:** https://www.itsoc.org/publications/papers/new-directions-in-cryptography
- **Type / grade:** Foundational peer-reviewed paper / E2
- **Accessed:** 2026-12-06
- **Status:** Historical primary research
- **Topics:** A04.002, B02.003, B05.001, B05.002
- **Locator:** Public-key cryptography, public-key distribution and key-exchange problem
- **Limitations:** The paper is foundational but does not itself constitute the complete deployed protocols used today; modern implementations require later specifications and security proofs.


### Additional M2-FOUND-02 history sources

#### SRC-CRYPTO-0014 — NSA historical account of GCHQ public-key work
- **Title:** Clifford Cocks, James Ellis, and Malcolm Williamson
- **Organization:** National Security Agency / Central Security Service (NSA/CSS)
- **URL:** https://www.nsa.gov/History/Cryptologic-History/Historical-Figures/Historical-Figures-View/Article/3006218/clifford-cocks-james-ellis-and-malcolm-williamson/
- **Type / grade:** Official government historical account / E3
- **Published:** 2021 Hall of Honor inductee feature
- **Accessed:** 2026-12-06
- **Status:** Official retrospective account of previously classified work
- **Topics:** A04.002, B05.001, B05.002, B05.009
- **Locator:** Account of Ellis's idea by 1970, Cocks's factorization-based public-key scheme in 1973, Williamson's key-exchange work in 1974, and public disclosure in 1997
- **Limitations:** Attribute chronology to the official retrospective account; classified work was not publicly available as a peer-reviewed paper at the time and must be distinguished from public academic publication and independent discovery.

#### SRC-CRYPTO-0015 — FIPS 46-3 Data Encryption Standard
- **Title:** Data Encryption Standard (DES)
- **Organization:** NIST
- **Identifier:** FIPS PUB 46-3
- **URL:** https://csrc.nist.gov/pubs/fips/46-3/final
- **Type / grade:** Federal cryptographic standard / E1
- **Published:** 1999-10-25
- **Accessed:** 2026-12-06
- **Status:** Withdrawn standard; historical reference only
- **Topics:** A04.001, B04.001, B04.002
- **Locator:** DES specification and historical standardization context
- **Limitations:** DES is obsolete for modern security; use only to explain cryptographic history and evolution, not as a current security recommendation.

#### SRC-CRYPTO-0016 — FIPS 197 Advanced Encryption Standard
- **Title:** Advanced Encryption Standard (AES)
- **Organization:** NIST
- **Identifier:** FIPS 197
- **URL:** https://csrc.nist.gov/pubs/fips/197/final
- **Type / grade:** Federal cryptographic standard / E1
- **Originally published:** 2001-11-26; editorial update published 2023-05-09 without technical change to the algorithm
- **Accessed:** 2026-12-06
- **Status:** Final
- **Topics:** A04.001, B04.001, B04.002
- **Locator:** AES standard and update note
- **Limitations:** Standardization history is not a full account of the competition or cryptanalysis; AES is not a public-key algorithm.

#### SRC-HIST-0010 — Deutsche Bank DigiCash pilot, 1997
- **Title:** Shopping with Secure Payments on the Internet — Deutsche Bank Starts ecash Pilot with 1500 Clients
- **Organizations:** Deutsche Bank and DigiCash bv
- **Date:** 1997-10-08 (English translation of press release)
- **URL:** https://chaum.com/wp-content/uploads/2022/01/08-04-1997-Shopping-with-Secure-Payments-on-the-Internet-Deutsche-Bank-Starts-ecash-Pilot-with-1500-Clients.pdf
- **Type / grade:** Original corporate/financial-institution press release / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary statement about a pilot programme
- **Topics:** A04.004, A03.001, B05.003
- **Locator:** Pilot launch, five merchants in Germany, planned expansion to approximately 1,500 bank customers and 35 shops, downloadable client-side purse, online payment workflow and privacy claims
- **Limitations:** Company/bank-reported pilot data; do not treat as independent security assessment, universal adoption or proof of long-term commercial success.

#### SRC-HIST-0011 — The Crypto Anarchist Manifesto
- **Title:** The Crypto Anarchist Manifesto
- **Author:** Timothy C. May
- **Original conception/distribution:** Written around mid-1988 and distributed at Crypto '88 and Hackers conferences; read at a Cypherpunks founding meeting in September 1992; mailing-list post dated 1992-11-22
- **URL:** https://21ideas.org/en/crypto-anarchist-manifesto/
- **Archived original text:** https://www.paralelnipolis.cz/wp-content/uploads/2022/06/The-Crypto-Anarchist-Manifesto.pdf
- **Type / grade:** Original movement manifesto / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary text, later electronic circulation
- **Topics:** A04.003, A04.009
- **Locator:** Header and author's own note distinguishing the earlier writing/distribution from the November 1992 mailing-list posting
- **Limitations:** Manifesto is ideological/historical context, not a technical protocol or empirical statement about the behavior of cryptographic systems.

#### SRC-HIST-0012 — A Cypherpunk's Manifesto
- **Title:** A Cypherpunk's Manifesto
- **Author:** Eric Hughes
- **Date:** 1993-03-09
- **URL:** https://cypherpunks.to/
- **PDF copy:** https://cypherpunktools.com/cypherpunks-manifesto.pdf
- **Type / grade:** Original movement text / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary text
- **Topics:** A04.003, A04.009, I02.001
- **Locator:** Privacy, anonymous transaction systems, cryptography and the movement's emphasis on writing and publishing code
- **Limitations:** Normative/manifesto text; useful for intellectual context, not as an empirical description of every participant or project.

#### SRC-HIST-0013 — Origins of Cryptology: The Arab Contributions
- **Title:** Origins of Cryptology: The Arab Contributions
- **Author:** Ibrahim A. Al-Kadi
- **Publication:** Cryptologia, Vol. 16, Issue 2, pp. 97–126
- **DOI:** https://doi.org/10.1080/0161-119291866801
- **Type / grade:** Peer-reviewed historical research / E2
- **Published:** 1992
- **Accessed:** 2026-12-06
- **Status:** Published historical study
- **Topics:** A04.001, B01.008, B03.006
- **Locator:** Historical evidence regarding Arabic contributions to cryptology and al-Kindi's treatise on cryptanalysis
- **Limitations:** Specific claims about manuscript dating and priority should be read in the context of manuscript evidence and later historiography; avoid declaring absolute invention where evidence only supports the earliest known surviving written account.

#### SRC-HIST-0014 — The Turing-Welchman Bombe
- **Title:** The Turing-Welchman Bombe
- **Organization:** The National Museum of Computing
- **URL:** https://www.tnmoc.org/bombe
- **Type / grade:** Museum historical/technical account / E3
- **Accessed:** 2026-12-06
- **Status:** Institutional historical explainer
- **Topics:** A04.001, A04.002, L02.001, L01.005
- **Locator:** Polish cryptanalysts' 1938 Bomba; later British Bombe; Enigma key-search/crib-based mechanized cryptanalysis context
- **Limitations:** The page is an institutional overview; detailed wartime chronology and credit should be corroborated with specialist historical scholarship.

#### SRC-HIST-0015 — Bit Gold original text mirror
- **Title:** Bit Gold
- **Author:** Nick Szabo
- **Date printed on document:** 2005-12-29
- **URL:** https://www.openverse.network/docs/Bitgold_whitepaper_tc_2.1.5.pdf
- **Original author page:** https://unenumerated.blogspot.com/2005/12/bit-gold.html
- **Type / grade:** Original proposal text in a third-party hosted copy / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical proposal; the original author page is the preferred source, while the PDF is a readable mirror whose version/provenance should be noted
- **Topics:** A04.006, E04.001, D01.001, B05.003
- **Locator:** Challenge strings; proof-of-work; distributed timestamp services; distributed title registry; chain of title; machine architecture and valuation limitations
- **Limitations:** Bit Gold is a proposal, not a demonstrated production cryptocurrency network. The PDF mirror has an apparent later-format/translation wrapper in places; cite it only for the original text portions and disclose mirror provenance.

#### SRC-HIST-0016 — b-money original proposal, direct author source
- **Title:** b-money
- **Author:** Wei Dai
- **Date:** 1998-11
- **URL:** https://www.weidai.com/bmoney.txt
- **Type / grade:** Original proposal / E1
- **Accessed:** 2026-12-06
- **Status:** Historical proposal
- **Topics:** A04.006, A04.007, B04.004, B05.003, C02.001, D01.001
- **Locator:** Two protocols; replicated account databases in the first; server subset, broadcast channel, bonds/penalties and published state commitments in the second; Appendix A on cost measurement and computational-technology change
- **Limitations:** The text describes a proposal, not evidence of a deployed production network; identify the trusted-server, communication and economic assumptions explicitly.

#### SRC-HIST-0017 — Original Bitcoin mailing-list announcement
- **Title:** Bitcoin P2P e-cash paper
- **Author:** Satoshi Nakamoto
- **Date:** 2008-10-31 18:10 UTC
- **URL:** https://satoshi.nakamotoinstitute.org/emails/cryptography/1/
- **Type / grade:** Original mailing-list message / E1
- **Accessed:** 2026-12-06
- **Status:** Historical primary announcement
- **Topics:** A04.007, A04.008, E01.001, E04.001
- **Locator:** Message header and summary of P2P double-spend prevention, no mint/trusted party, pseudonymity and Hashcash-style proof of work
- **Limitations:** The announcement is not a full technical specification; cite the whitepaper and later BIPs/implementation documents for rules and current system behavior.


#### SRC-HIST-0018 — The Crypto Anarchist Manifesto
- **Title:** The Crypto Anarchist Manifesto
- **Author:** Timothy C. May
- **Original writing/distribution:** Written around mid-1988; read at a Cypherpunks founding meeting in September 1992; mailing-list version dated 1992-11-22
- **URL:** https://21ideas.org/en/crypto-anarchist-manifesto/
- **Text copy:** https://www.paralelnipolis.cz/wp-content/uploads/2022/06/The-Crypto-Anarchist-Manifesto.pdf
- **Type / grade:** Original manifesto reproduced in a later archive / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary text with later electronic circulation
- **Topics:** A04.003, A04.009
- **Locator:** Author's note describing original writing/distribution and subsequent November 1992 mailing-list circulation
- **Limitations:** The 1988 composition date, September 1992 reading and November 1992 posting are different events. Do not treat the later archive date as the date the manifesto was first written.

#### SRC-HIST-0019 — A Cypherpunk's Manifesto
- **Title:** A Cypherpunk's Manifesto
- **Author:** Eric Hughes
- **Date:** 1993-03-09
- **URL:** https://cypherpunks.to/
- **PDF copy:** https://cypherpunktools.com/cypherpunks-manifesto.pdf
- **Type / grade:** Original movement text / E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary text
- **Topics:** A04.003, A04.009, I02.001
- **Locator:** Privacy, anonymous transaction systems, cryptography and the movement's emphasis on writing/publishing code
- **Limitations:** A manifesto is ideological context; it is not a technical protocol or empirical statement about every participant/project.

#### SRC-HIST-0020 — The Pyry Forest Meeting
- **Title:** The Pyry Forest Meeting
- **Organization:** UK Government Communications Headquarters (GCHQ)
- **Published:** 2020-07-21
- **URL:** https://www.gchq.gov.uk/information/the-pyry-forest-meeting
- **PDF:** https://www.gchq.gov.uk/sites/default/files/pdfs/publication/the-pyry-forest-meeting.pdf
- **Type / grade:** Official historical account / E3
- **Accessed:** 2026-12-06
- **Status:** Official institutional retrospective
- **Topics:** A04.001, A04.002, L02.001, L01.005
- **Locator:** Polish, French and British meeting on 1939-07-25/26; Polish bomba; knowledge transfer to British/French cryptanalysts; later British Bombe work
- **Limitations:** Use alongside Polish and independent historical scholarship to preserve attribution and technical chronology; an institutional page is not the whole Enigma history.

#### SRC-HIST-0021 — DigiCash files for bankruptcy
- **Title:** DigiCash Outta Cash
- **Organization:** WIRED
- **Published:** 1998-11-06
- **URL:** https://www.wired.com/1998/11/digicash-outta-cash/
- **Type / grade:** Contemporary journalism / E4
- **Accessed:** 2026-12-06
- **Status:** Contemporary secondary report
- **Topics:** A04.004, A04.009
- **Locator:** Report that DigiCash filed for Chapter 11 protection in November 1998; article identifies consumer adoption and payment preferences as reported factors
- **Limitations:** Attribute the reported explanation to the article; do not reduce DigiCash's outcome to one cause without broader business/market evidence.

#### SRC-HIST-0022 — Enigma decryption and Polish cryptanalysis
- **Title:** Enigma decryption
- **Organization:** Polish Intelligence Agency (Agencja Wywiadu)
- **URL:** https://aw.gov.pl/en/history/enigma-decryption/183,Enigma-decryption.html
- **Type / grade:** Official Polish institutional historical account / E3
- **Accessed:** 2026-12-06
- **Status:** Institutional retrospective
- **Topics:** A04.001, L01.005, L02.001
- **Locator:** Enigma rotor-machine operation; 1930s Polish analysis; cyclometer and 1938 bomba; Zygalski sheets
- **Limitations:** Read as an institutional overview and triangulate with other national archives and scholarship.

#### SRC-HIST-0023 — Who First Cracked the ENIGMA Cipher?
- **Title:** Who First Cracked the ENIGMA Cipher?
- **Organization:** Central Intelligence Agency (CIA)
- **URL:** https://www.cia.gov/stories/story/who-first-cracked-the-enigma-cipher
- **Type / grade:** Official historical explainer / E3
- **Accessed:** 2026-12-06
- **Status:** Official institutional historical account
- **Topics:** A04.001, L01.005, L02.001
- **Locator:** Polish mathematicians' work from 1932, replica machine, July 1939 transfer and the role of Polish methods in later Allied effort
- **Limitations:** A short institutional explainer; do not use as a complete wartime chronology.

#### SRC-HIST-0024 — A history of breaking Enigma
- **Title:** A history of breaking Enigma
- **Organization:** The British Bombe project
- **URL:** https://bombe.ww2.design/history
- **Type / grade:** Curated historical/technical reconstruction with source notes / E3-E4
- **Accessed:** 2026-12-06
- **Status:** Research/educational project; source notes should be followed to original institutional and academic records
- **Topics:** A04.001, L01.005, L02.001
- **Locator:** Timeline of Polish Cipher Bureau work, intelligence transfer and later British Bombe development
- **Limitations:** Curated secondary resource; cite underlying primary/institutional references for high-impact dates.

#### SRC-HIST-0025 — Origins of Cryptology: The Arab Contributions
- **Title:** Origins of Cryptology: The Arab Contributions
- **Author:** Ibrahim A. Al-Kadi
- **Publication:** Cryptologia, Vol. 16, Issue 2, pp. 97–126
- **DOI:** https://doi.org/10.1080/0161-119291866801
- **Type / grade:** Peer-reviewed historical research / E2
- **Published:** 1992
- **Accessed:** 2026-12-06
- **Status:** Published historical study
- **Topics:** A04.001, B01.008, B03.006
- **Locator:** Arabic cryptologic manuscripts, al-Kindi's cryptanalysis treatise and frequency-analysis history
- **Limitations:** Specific manuscript dating and priority statements should be read against manuscript evidence and later historiography; prefer "earliest known surviving written account" over an absolute invention claim.

#### SRC-HIST-0026 — Enigma cipher machine
- **Title:** Enigma cipher machine
- **Organization:** Australian Signals Directorate
- **URL:** https://www.asd.gov.au/about/history/asd-stories/2022-04-01-enigma-cipher-machine
- **Published:** 2022-04-01
- **Type / grade:** Government cryptologic history / E3
- **Accessed:** 2026-12-06
- **Status:** Official institutional explainer
- **Topics:** A04.001, L01.005, L02.001
- **Locator:** Rotor/plugboard operation, Polish Bomba 1938 and British Turing-Welchman Bombe
- **Limitations:** Concise overview; use the Pyry Forest and Polish Cipher Bureau sources for more detailed attribution.


#### SRC-CRYPTO-0017 — La Cryptographie militaire
- **Title:** La Cryptographie militaire, ou des chiffres usités en temps de guerre
- **Author:** Auguste Kerckhoffs
- **Publication:** Journal des sciences militaires, Vol. IX, two parts in January and February 1883; book-form extract issued Paris, L. Baudoin, 1883
- **Bibliographic record:** https://catalogue.bnf.fr/ark:/12148/cb306784497
- **Digitized original text (both parts):** https://www.petitcolas.net/kerckhoffs/
- **Type / grade:** Original historical treatise and national-library catalogue record / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Historical primary source
- **Topics:** A04.001, B04.001, B05.001
- **Locator:** Section "Desiderata de la cryptographie militaire", especially the requirement that a cipher system should remain secure even if the system itself falls into enemy hands and the key is exposed/changed.
- **Limitations:** The often-quoted "Kerckhoffs's principle" is a modern shorthand for one of six requirements in a specific military context; do not reduce the entire paper to one slogan or imply it anticipated every modern security definition.

#### SRC-CRYPTO-0018 — Vernam Secret Signaling System patent
- **Title:** Secret Signaling System
- **Inventor:** Gilbert S. Vernam
- **Patent:** US 1,310,719
- **Application filed:** 1918-09-13
- **Granted/published:** 1919-07-22
- **URL:** https://patents.google.com/patent/US1310719A/en
- **Patent PDF:** https://patentimages.storage.googleapis.com/5d/ae/f5/1256151a84830e/US1310719.pdf
- **Type / grade:** Original patent / E1
- **Accessed:** 2026-12-06
- **Status:** Historical primary patent
- **Topics:** A04.001, B04.002, B03.004
- **Locator:** Telegraph secret-signaling system; message-code combinations combined with key-tape code combinations
- **Limitations:** The patent documents a telegraph ciphering system. The modern one-time-pad perfect-secrecy condition requires an independent, uniformly random key at least as long as the message and never reused; do not assume all Vernam tape/key implementations automatically satisfy that condition.

#### SRC-BTC-0008 — Bitcoin Core mainnet genesis block parameters
- **Title:** Bitcoin Core — mainnet genesis block construction and chain parameters
- **Organization:** Bitcoin Core contributors
- **URL:** https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp
- **Type / grade:** Primary implementation source / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Living source file on a moving branch; use a release tag or commit permalink for reproducible publication
- **Topics:** A04.008, E01.002, E01.005, E04.001
- **Locator:** Mainnet genesis block construction; timestamp field 1231006505; nonce 2083236893; target bits; timestamp text "The Times 03/Jan/2009 Chancellor on brink of second bailout for banks"; genesis hash assertion
- **Limitations:** The code proves how Bitcoin Core constructs/anchors the genesis block. It does not by itself establish the social context, exact public launch date of software distribution, or the intent behind the timestamp message.


---

## Canonical source and mirror/alias index

This index prevents multiple URLs or catalog records for one historical document from being counted as independent evidence. Existing IDs are retained for auditability.

| Canonical record | Alternate / duplicate record | Relationship and use rule |
|---|---|---|
| SRC-HIST-0013 | SRC-HIST-0025 | Same Al-Kadi article/DOI. Use SRC-HIST-0013 as canonical; 0025 is a duplicate bibliographic record. |
| SRC-HIST-0006 | SRC-HIST-0017 | Same Bitcoin mailing-list announcement. Use SRC-HIST-0006 as canonical; 0017 is a duplicate announcement record. |
| SRC-HIST-0011 | SRC-HIST-0018 | Same Crypto Anarchist Manifesto; alternate archive/URL record. Use 0011 as canonical. |
| SRC-HIST-0012 | SRC-HIST-0019 | Same A Cypherpunk's Manifesto; alternate copy record. Use 0012 as canonical. |
| SRC-HIST-0016 | SRC-HIST-0003 | Same b-money proposal; 0016 is the direct author-hosted text, 0003 is an archival/curated mirror. Use 0016 as canonical for textual claims. |
| SRC-HIST-0004 | SRC-HIST-0015 | Same Bit Gold proposal; 0004 is the preferred original-author page/archival capture record, 0015 is a third-party hosted PDF mirror. Use 0004 for canonical citation and 0015 only when discussing mirror provenance or page-level access. |
| SRC-CRYPTO-0013 | SRC-CRYPTO-0001 | Same Diffie–Hellman paper; 0013 provides the publisher/society bibliographic record and DOI, 0001 is an author-hosted copy. Use 0013 as canonical citation; 0001 is an alternate access copy. |

Do not sum canonical and alternate records as independent sources in source counts or claim-evidence diversity calculations. A mirror may still be useful for access, but it does not create independent corroboration.


## M2-FOUND-03 — Computer-science foundations sources

#### SRC-CS-0001 — UTF-8, a transformation format of ISO 10646
- **Title:** UTF-8, a transformation format of ISO 10646
- **Organization:** IETF
- **Identifier:** RFC 3629
- **URL:** https://www.rfc-editor.org/rfc/rfc3629
- **Published:** 2003-11
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC; UTF-8 standard encoding reference
- **Topics:** L01.001, L01.004
- **Locator:** Abstract; encoding form; well-formed UTF-8 byte sequences and restrictions
- **Limitations:** UTF-8 specifies encoding of Unicode scalar values, not application-level normalization or canonicalization.

#### SRC-CS-0002 — The Base16, Base32, and Base64 Data Encodings
- **Title:** The Base16, Base32, and Base64 Data Encodings
- **Organization:** IETF
- **Identifier:** RFC 4648
- **URL:** https://www.rfc-editor.org/rfc/rfc4648
- **Published:** 2006-10
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC
- **Topics:** L01.001, L01.004
- **Locator:** Sections 3–8 on encoding requirements, Base16, Base32 and Base64
- **Limitations:** Base encodings are representation/transport encodings, not encryption or integrity protection.

#### SRC-CS-0003 — The JavaScript Object Notation (JSON) Data Interchange Format
- **Title:** The JavaScript Object Notation (JSON) Data Interchange Format
- **Organization:** IETF
- **Identifier:** RFC 8259
- **URL:** https://www.rfc-editor.org/rfc/rfc8259
- **Published:** 2017-12
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC
- **Topics:** L01.004
- **Locator:** JSON grammar, values, objects, arrays, numbers, strings and interoperability considerations
- **Limitations:** JSON syntax alone does not define a canonical byte representation suitable for cryptographic signing; application profiles must specify canonicalization or deterministic serialization.

#### SRC-CS-0004 — Concise Binary Object Representation (CBOR)
- **Title:** Concise Binary Object Representation (CBOR)
- **Organization:** IETF
- **Identifier:** RFC 8949
- **URL:** https://www.rfc-editor.org/rfc/rfc8949
- **Published:** 2020-12
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC
- **Topics:** L01.001, L01.004
- **Locator:** Data model, major types, encoding rules, deterministic encoding considerations and extensibility
- **Limitations:** Deterministic encoding requirements must be applied according to the chosen profile; do not assume any arbitrary CBOR encoder produces identical bytes.

#### SRC-CS-0005 — Open Data Structures
- **Title:** Open Data Structures: An Introduction
- **Author:** Pat Morin
- **URL:** https://opendatastructures.org/
- **Type / grade:** Open academic textbook / E2-E3
- **Accessed:** 2026-12-06
- **Status:** Public textbook with downloadable editions and code
- **Topics:** L01.002, L01.005
- **Locator:** Chapters on arrays, linked lists, stacks, queues, hash tables, trees, heaps, graphs and algorithm analysis
- **Limitations:** Use the edition specified in a chapter; implementations and complexity assumptions may differ from language/library-specific behavior.

#### SRC-CS-0006 — Operating Systems: Three Easy Pieces
- **Title:** Operating Systems: Three Easy Pieces
- **Authors:** Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau
- **URL:** https://pages.cs.wisc.edu/~remzi/OSTEP/
- **Type / grade:** Open university textbook / E2-E3
- **Accessed:** 2026-12-06
- **Status:** Public online textbook
- **Topics:** L02.001, L02.002, L02.007, L01.007
- **Locator:** Introductory chapters; processes, scheduling, virtual memory, concurrency and persistence/file systems
- **Limitations:** Textbook model is pedagogical; operating-system details must be checked against the actual platform and version when discussing specific implementations.

#### SRC-CS-0007 — Introduction to Algorithms (MIT 6.006)
- **Title:** Introduction to Algorithms
- **Organization:** MIT OpenCourseWare
- **Course:** 6.006, Introduction to Algorithms
- **URL:** https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/
- **Type / grade:** University course materials / E3
- **Accessed:** 2026-12-06
- **Status:** Archived course edition
- **Topics:** L01.002, L01.005
- **Locator:** Lectures and problem sets on data structures, sorting, searching, hashing, graph algorithms and complexity
- **Limitations:** Course edition is dated; foundational algorithmic concepts remain useful, but software/library-specific behavior should use current documentation.

#### SRC-CS-0008 — PostgreSQL: Transactions
- **Title:** Transactions
- **Organization:** PostgreSQL Global Development Group
- **URL:** https://www.postgresql.org/docs/current/tutorial-transactions.html
- **Type / grade:** Official database documentation / E3
- **Accessed:** 2026-12-06
- **Status:** Living official documentation; versioned path available on site
- **Topics:** L02.003, L02.004
- **Locator:** Transaction blocks, commit and rollback semantics in PostgreSQL
- **Limitations:** PostgreSQL is one relational database implementation; ACID and transaction concepts should be explained generally and implementation behavior qualified.

#### SRC-CS-0009 — SQLite: Atomic Commit
- **Title:** Atomic Commit in SQLite
- **Organization:** SQLite Project
- **URL:** https://www.sqlite.org/atomiccommit.html
- **Type / grade:** Official implementation documentation / E3
- **Accessed:** 2026-12-06
- **Status:** Living technical documentation
- **Topics:** L02.003, L02.004, L02.007
- **Locator:** Atomic commit process, rollback journal, filesystem assumptions and failure scenarios
- **Limitations:** Describes SQLite's design and assumptions; do not generalize its exact mechanism to all databases or filesystems.

#### SRC-CS-0010 — Bitcoin Developer Reference: Transactions
- **Title:** Transactions
- **Organization:** Bitcoin.org developer documentation
- **URL:** https://developer.bitcoin.org/reference/transactions.html
- **Type / grade:** Official ecosystem technical reference / E3
- **Accessed:** 2026-12-06
- **Status:** Living developer reference; cross-check with Bitcoin Core implementation/specifications
- **Topics:** E02.001, E02.003, L01.001, L01.004
- **Locator:** Transaction fields, serialization, inputs/outputs, scripts, locktime and witness-related details
- **Limitations:** Developer reference is explanatory; consensus-critical details should be checked against BIPs and tagged Bitcoin Core source.

#### SRC-CS-0011 — BIP-144 Segregated Witness (Peer Services)
- **Title:** Segregated Witness (Peer Services)
- **Identifier:** BIP-144
- **Authors:** Johnson Lau
- **URL:** https://github.com/bitcoin/bips/blob/master/bip-0144.mediawiki
- **Type / grade:** Primary protocol specification / E1
- **Assigned:** 2015-12-21
- **Accessed:** 2026-12-06
- **Status:** Deployed specification; use repository revision for reproducible citation
- **Topics:** E02.001, E05.002, L01.004
- **Locator:** Witness transaction serialization and P2P message extension
- **Limitations:** BIP-144 specifies peer-service/serialization changes; it is not the complete SegWit consensus specification.

#### SRC-CS-0012 — Bitcoin Core serialization implementation
- **Title:** Bitcoin Core serialization primitives
- **Organization:** Bitcoin Core contributors
- **URL:** https://github.com/bitcoin/bitcoin/tree/master/src/serialize.h
- **Type / grade:** Primary implementation source / E1-E3
- **Accessed:** 2026-12-06
- **Status:** Living source file on a moving branch; use a release tag or commit permalink for reproducibility
- **Topics:** L01.001, L01.004, E02.001
- **Locator:** Serialization primitives, CompactSize/VarInt helpers and integer/byte serialization facilities (exact names vary by release)
- **Limitations:** Implementation APIs evolve; cite a specific release/commit when discussing code line behavior.

#### SRC-CS-0013 — Linux man-pages: fork(2)
- **Title:** fork(2) — create a child process
- **Organization:** Linux man-pages project
- **URL:** https://man7.org/linux/man-pages/man2/fork.2.html
- **Type / grade:** Operating-system API documentation / E3
- **Accessed:** 2026-12-06
- **Status:** Living documentation
- **Topics:** L02.002
- **Locator:** Process creation and copy-on-write semantics on Linux
- **Limitations:** Linux-specific system call; process models differ across operating systems.

#### SRC-CS-0014 — Linux man-pages: pthread_create(3)
- **Title:** pthread_create(3) — create a new thread
- **Organization:** Linux man-pages project
- **URL:** https://man7.org/linux/man-pages/man3/pthread_create.3.html
- **Type / grade:** Operating-system API documentation / E3
- **Accessed:** 2026-12-06
- **Status:** Living documentation
- **Topics:** L01.007, L02.002
- **Locator:** POSIX threads creation and start-routine semantics
- **Limitations:** POSIX/Linux threading documentation; concurrency fundamentals must be separated from platform-specific APIs.


## M2-FOUND-04 — Mathematics, number theory and algebra sources

#### SRC-MATH-0001 — Mathematics for Computer Science
- **Title:** Mathematics for Computer Science
- **Authors:** Eric Lehman, F. Thomson Leighton and Albert R. Meyer
- **Organization:** MIT OpenCourseWare / MIT course 6.042J
- **URL:** https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/
- **Type / grade:** University course materials / E3
- **Accessed:** 2026-12-06
- **Status:** Archived course edition
- **Topics:** B01.001, B01.002, B01.004, B01.008
- **Locator:** Logic, proofs, induction, sets, relations, functions, counting, graphs and discrete probability
- **Limitations:** Course edition is historical; cite exact lecture/notes and do not treat it as a cryptographic standard.

#### SRC-MATH-0002 — OpenStax Precalculus / Algebra foundations
- **Title:** Precalculus
- **Organization:** OpenStax, Rice University
- **URL:** https://openstax.org/details/books/precalculus-2e
- **Type / grade:** Open educational textbook / E3
- **Accessed:** 2026-12-06
- **Status:** Published textbook
- **Topics:** B01.006, B01.009
- **Locator:** Algebraic expressions, exponents, logarithms, functions and introductory trigonometric foundations
- **Limitations:** Use for foundational mathematics; cryptographic algebra and finite fields require specialized sources.

#### SRC-MATH-0003 — Open Data Structures: Mathematical and algorithmic foundations
- **Title:** Open Data Structures: An Introduction
- **Author:** Pat Morin
- **URL:** https://opendatastructures.org/
- **Type / grade:** Open academic textbook / E2-E3
- **Accessed:** 2026-12-06
- **Status:** Public textbook
- **Topics:** B01.003, B01.005, L01.002, L01.005
- **Locator:** Graphs, trees, algorithm analysis and complexity
- **Limitations:** The text is a data-structures reference, not a number-theory or cryptographic security standard.

#### SRC-MATH-0004 — Recommendations for Discrete Logarithm-Based Cryptography: Elliptic Curve Domain Parameters
- **Title:** Recommendations for Discrete Logarithm-Based Cryptography: Elliptic Curve Domain Parameters
- **Organization:** NIST
- **Identifier:** NIST SP 800-186
- **URL:** https://csrc.nist.gov/pubs/sp/800/186/final
- **Published:** 2023-02
- **Type / grade:** Federal cryptographic guidance / E1
- **Accessed:** 2026-12-06
- **Status:** Final
- **Topics:** B02.003, B02.004, B02.005, B02.006, B05.002, B05.003
- **Locator:** Finite fields, elliptic-curve domain parameters and approved curve definitions
- **Limitations:** NIST parameter recommendations are not the same as Bitcoin's secp256k1 domain parameters; specify the curve and protocol context.

#### SRC-MATH-0005 — Digital Signature Standard
- **Title:** Digital Signature Standard (DSS)
- **Organization:** NIST
- **Identifier:** FIPS PUB 186-5
- **URL:** https://csrc.nist.gov/pubs/fips/186-5/final
- **Published:** 2023-02-03
- **Type / grade:** Federal cryptographic standard / E1
- **Accessed:** 2026-12-06
- **Status:** Final
- **Topics:** B02.003, B02.005, B05.003, B05.009
- **Locator:** Digital signature algorithms and domain/parameter requirements
- **Limitations:** FIPS 186-5 does not define Bitcoin's Schnorr scheme; do not treat NIST-approved curves or signatures as automatically interchangeable with Bitcoin consensus rules.

#### SRC-MATH-0006 — PKCS #1: RSA Cryptography Specifications Version 2.2
- **Title:** PKCS #1: RSA Cryptography Specifications Version 2.2
- **Organization:** IETF
- **Identifier:** RFC 8017
- **URL:** https://www.rfc-editor.org/rfc/rfc8017
- **Published:** 2016-11
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC
- **Topics:** B02.001, B02.002, B02.006, B05.001, B05.003
- **Locator:** RSA primitives, key representations, OAEP encryption scheme and PSS signature scheme
- **Limitations:** RSA's mathematical construction and standardized encodings are distinct from a general proof that every RSA deployment is secure.

#### SRC-MATH-0007 — Elliptic Curves for Security
- **Title:** Elliptic Curves for Security
- **Organization:** IETF
- **Identifier:** RFC 6090
- **URL:** https://www.rfc-editor.org/rfc/rfc6090
- **Published:** 2011-02
- **Type / grade:** Informational RFC / E3
- **Accessed:** 2026-12-06
- **Status:** Published informational RFC
- **Topics:** B02.003, B02.004, B02.005, B02.006, B05.002, B05.003
- **Locator:** Elliptic-curve groups, point operations and discrete-log-based cryptographic mechanisms
- **Limitations:** Informational guidance; exact algorithm and domain parameters are defined by the relevant standard/protocol.

#### SRC-MATH-0008 — Elliptic Curve Cryptography
- **Title:** Elliptic Curve Cryptography
- **Organization:** Standards for Efficient Cryptography Group (SECG)
- **Identifier:** SEC 1, Version 2.0
- **URL:** https://www.secg.org/sec1-v2.pdf
- **Published:** 2009-05-21
- **Type / grade:** Industry cryptographic standard / E1
- **Accessed:** 2026-12-06
- **Status:** Published standard
- **Topics:** B02.003, B02.005, B02.006, B05.002, B05.003
- **Locator:** Elliptic-curve domain parameters, point arithmetic, key generation, ECDH and ECDSA
- **Limitations:** SEC 1 defines mechanisms and conventions; implementations must still validate curve points, encodings and protocol-specific requirements.

#### SRC-MATH-0009 — Handbook of Applied Cryptography
- **Title:** Handbook of Applied Cryptography
- **Authors:** Alfred J. Menezes, Paul C. van Oorschot and Scott A. Vanstone
- **URL:** https://cacr.uwaterloo.ca/hac/
- **Type / grade:** Foundational academic reference / E2
- **Accessed:** 2026-12-06
- **Status:** Public author-hosted textbook; edition is dated and should be used with current standards
- **Topics:** B02.001–B02.006, B04.004, B05.001–B05.008
- **Locator:** Number theory, finite groups, finite fields, public-key cryptography and elliptic-curve cryptography
- **Limitations:** Excellent mathematical foundation but predates modern standards and post-quantum developments; pair with current standards.

#### SRC-MATH-0010 — Linear Algebra
- **Title:** Introduction to Linear Algebra / MIT OpenCourseWare 18.06
- **Author/Instructor:** Gilbert Strang
- **Organization:** MIT OpenCourseWare
- **URL:** https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/
- **Type / grade:** University course materials / E3
- **Accessed:** 2026-12-06
- **Status:** Archived course edition
- **Topics:** B01.007, B01.009
- **Locator:** Vectors, matrices, linear transformations, eigenvalues and vector spaces
- **Limitations:** Archived edition; use as a teaching reference, not as evidence for cryptographic protocol rules.

#### SRC-MATH-0011 — Montgomery Curves and the Montgomery Ladder
- **Title:** Elliptic Curves and the Montgomery Ladder
- **Organization:** IETF
- **Identifier:** RFC 7748
- **URL:** https://www.rfc-editor.org/rfc/rfc7748
- **Published:** 2016-01
- **Type / grade:** Standards-track RFC / E1
- **Accessed:** 2026-12-06
- **Status:** Published RFC
- **Topics:** B02.005, B02.006, B05.002
- **Locator:** X25519 and X448, scalar multiplication and Montgomery ladder
- **Limitations:** Defines specific ECDH functions; it is not a generic description of all elliptic-curve systems or Bitcoin's secp256k1.
