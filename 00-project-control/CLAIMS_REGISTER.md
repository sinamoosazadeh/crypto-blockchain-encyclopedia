# Claims Register — Policy and Record Format

Use the claims register for material facts, security assertions, disputed interpretations and time-sensitive statements.

## Claim record template

```yaml
claim_id: CLM-BTC-0001
claim: "A single concise, falsifiable statement."
claim_type: protocol_rule | implementation_behavior | observed_behavior | historical_fact | empirical_measurement | theoretical_result | economic_analysis | legal_statement | forecast | interpretation
scope: "Network, implementation, version, period, and conditions."
status: supported | qualified | disputed | superseded | unverified
sources:
  - SRC-BTC-0001
last_checked: "YYYY-MM-DD"
confidence_note: "What the evidence supports and does not support."
limitations: "Caveats and counter-evidence."
related_topics:
  - "E01"
```

## Rules

1. Split compound statements into separately testable claims.
2. High-impact security and protocol claims require primary evidence wherever available.
3. Attach version, network and time qualifiers where relevant.
4. Never use confidence language as a substitute for sources.
5. Record counter-evidence and unresolved conflicts.
6. Update status when sources or protocol versions change.
7. Keep forecasts separate from observed facts.


---

## M2 foundation claims — Money, payment and settlement

### CLM-MONEY-0001
- **Claim:** Introductory economic accounts commonly present three core functions of money (medium of exchange, unit of account and store of value), while the IMF Monetary and Financial Statistics Manual also explicitly identifies standard of deferred payment as a basic function.
- **Type:** conceptual / source-backed
- **Scope:** General monetary theory and IMF statistical/manual framing; not a claim that all textbooks use an identical taxonomy.
- **Status:** supported
- **Sources:** SRC-MONEY-0005
- **Last checked:** 2026-12-06
- **Limitations:** The three-function and four-function presentations are alternative educational classifications; the additional function should not be treated as a disagreement about observed monetary systems.
- **Related topics:** A01.001, A01.005

### CLM-MONEY-0002
- **Claim:** A commercial-bank deposit is a liability/claim of the customer against the commercial bank, while central-bank reserves are liabilities of the central bank held by eligible institutions; the two are not the same account or settlement asset.
- **Type:** conceptual / institutional fact
- **Scope:** General two-tier banking architecture; exact account access and legal forms depend on jurisdiction.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0005, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** Do not imply that every country's monetary aggregates or access rules are identical.
- **Related topics:** A01.002, A01.003, A01.005, A02.003

### CLM-MONEY-0003
- **Claim:** The ECB describes T2 as a Eurosystem-owned and operated real-time gross settlement system used for euro payments between central banks and commercial banks, with settlement effected by debiting one bank's central-bank account and crediting the other's.
- **Type:** implemented system behavior / official description
- **Scope:** Eurosystem T2 system, as described in the ECB page published 2025-07-24 and accessed 2026-12-06.
- **Status:** supported
- **Sources:** SRC-MONEY-0007
- **Last checked:** 2026-12-06
- **Limitations:** This claim concerns T2 and must not be generalized to all payment systems or all retail payment flows.
- **Related topics:** A02.002, A02.003, A02.005

### CLM-MONEY-0004
- **Claim:** PFMI Principle 9 states that an FMI should conduct money settlements in central-bank money where practical and available; if commercial-bank money is used, credit and liquidity risks must be minimized and controlled.
- **Type:** normative standard
- **Scope:** Financial Market Infrastructures within the scope of PFMI.
- **Status:** supported
- **Sources:** SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** PFMI is not a universal payment law and does not directly define blockchain consensus finality.
- **Related topics:** A01.005, A02.003, A02.005

### CLM-MONEY-0005
- **Claim:** In payment-system terminology, clearing and settlement are distinguishable functions: clearing includes the processes that establish, check or calculate payment obligations, while settlement is the discharge of an obligation according to the underlying arrangements.
- **Type:** conceptual / standards terminology
- **Scope:** CPMI terminology for payment, clearing, settlement and related arrangements.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** Actual system architectures can combine stages or use different process names; the chapter must specify the system context.
- **Related topics:** A02.002, A02.003

### CLM-MONEY-0006
- **Claim:** Netting reduces multiple gross obligations to net positions, but the calculation of a net position is not itself the final transfer of the settlement asset.
- **Type:** conceptual / arithmetic illustration
- **Scope:** General bilateral or multilateral netting model.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** The example in the chapter is a simplified arithmetic illustration and does not specify a real clearing house's default-management rules.
- **Related topics:** A02.003, A02.005

### CLM-MONEY-0007
- **Claim:** Correspondent banks provide local account and payment services to banks located abroad; a single cross-border payment can require multiple intermediary correspondent relationships and account updates.
- **Type:** observed institutional architecture
- **Scope:** Correspondent banking as described by CPMI/BIS; actual routing depends on corridor, banks and payment arrangement.
- **Status:** supported
- **Sources:** SRC-MONEY-0010, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** Do not imply that every cross-border payment uses correspondent banking; linked payment systems and other arrangements also exist.
- **Related topics:** A02.004, A02.006

### CLM-MONEY-0008
- **Claim:** ISO 20022 is a financial messaging standard that structures data exchanged among financial institutions and payment infrastructures; it is not itself a settlement asset, consensus protocol or payment system.
- **Type:** standard classification
- **Scope:** ISO 20022 use in financial messaging and cross-border payments.
- **Status:** supported
- **Sources:** SRC-MONEY-0012, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** The benefits of adoption depend on harmonized data requirements and implementation; use of a common message standard alone does not guarantee faster settlement.
- **Related topics:** A02.001, A02.004, A02.006

### CLM-MONEY-0009
- **Claim:** The G20/CPMI cross-border payments programme identifies payment-system interoperability and access, cross-border data/message standards, and legal/regulatory/supervisory frameworks as important work areas.
- **Type:** official programme statement
- **Scope:** CPMI cross-border payments programme as recorded on the source page accessed 2026-12-06.
- **Status:** supported
- **Sources:** SRC-MONEY-0009, SRC-MONEY-0011
- **Last checked:** 2026-12-06
- **Limitations:** A programme's goals and published progress are not proof that all end-user cost/speed/access targets have been achieved.
- **Related topics:** A02.004, A02.006, K02.002


### CLM-MONEY-0010
- **Claim:** IMF's monetary and financial statistics framework distinguishes monetary base/reserve money, broad money, liquidity, credit and debt; the exact boundaries of monetary aggregates depend on the statistical framework and national compilation.
- **Type:** statistical framework
- **Scope:** IMF monetary and financial statistics guidance.
- **Status:** supported
- **Sources:** SRC-MONEY-0005
- **Last checked:** 2026-12-06
- **Limitations:** Do not transfer a country's M1/M2 definitions to another country without checking the national methodology.
- **Related topics:** A01.003, A01.004

### CLM-MONEY-0011
- **Claim:** The ECB describes Eurosystem open-market operations as tools for signaling the policy stance, managing banking-system liquidity and steering short-term interest rates.
- **Type:** institutional policy description
- **Scope:** Eurosystem operational framework as described by ECB at access date.
- **Status:** supported
- **Sources:** SRC-MONEY-0015, SRC-MONEY-0014
- **Last checked:** 2026-12-06
- **Limitations:** Other central banks may use different operating frameworks and instruments.
- **Related topics:** A01.004, A05.006

### CLM-MONEY-0012
- **Claim:** In foreign-exchange settlement, principal risk can arise when one party's currency payment becomes final before the counterparty's corresponding currency payment is received.
- **Type:** financial risk definition
- **Scope:** Deliverable FX transactions with two settlement payment flows.
- **Status:** supported
- **Sources:** SRC-MONEY-0016, SRC-MONEY-0017
- **Last checked:** 2026-12-06
- **Limitations:** Risk exposure depends on the settlement arrangement, unilateral cancellation deadlines, product, currency and counterparty.
- **Related topics:** A02.005, A02.006

### CLM-MONEY-0013
- **Claim:** A PvP arrangement conditions final transfer in one currency on final transfer in the other currency, reducing the principal risk of asymmetric FX settlement; it does not eliminate all liquidity or replacement-cost risk.
- **Type:** settlement mechanism
- **Scope:** PvP arrangements as described in BIS FX settlement guidance.
- **Status:** supported
- **Sources:** SRC-MONEY-0016, SRC-MONEY-0017
- **Last checked:** 2026-12-06
- **Limitations:** PvP does not guarantee that settlement conditions will be met or that a participant receives needed liquidity at the required time.
- **Related topics:** A02.005, A02.006

### CLM-MONEY-0014
- **Claim:** ISO 20022 standardizes structured financial messaging data; its adoption alone does not determine the settlement asset, create payment finality or guarantee that payment outcomes become faster.
- **Type:** standard classification
- **Scope:** ISO 20022 use in financial messaging and cross-border payments.
- **Status:** supported
- **Sources:** SRC-MONEY-0012, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** Benefits depend on harmonized data requirements and implementation across participants and infrastructures.
- **Related topics:** A02.001, A02.004, A02.006


### CLM-MONEY-0015
- **Claim:** In the Bank of England's explanatory account of modern banking, commercial-bank lending can create a matching deposit at the time the loan is made; deposit creation is constrained by profitability, solvency, prudential regulation, borrower demand and the monetary-policy environment.
- **Type:** institutional economic explanation
- **Scope:** Modern commercial banking as explained by the Bank of England in its 2014 Quarterly Bulletin article; national operating frameworks differ.
- **Status:** supported
- **Sources:** SRC-MONEY-0018
- **Last checked:** 2026-12-06
- **Limitations:** This is not a claim that banks can create unlimited money or that every loan in every institutional structure creates deposits in the same way.
- **Related topics:** A01.003, A01.005, A01.006


---

## M2-FOUND-02 claims — History of cryptography and electronic cash

### CLM-HIST-0001
- **Claim:** Al-Kindi's surviving treatise on cryptanalysis is among the earliest known written accounts of systematic frequency analysis; this is a qualified statement about surviving documentary evidence, not an absolute claim about the first human use of the method.
- **Type:** historical_fact
- **Scope:** History of cryptology in surviving written sources.
- **Status:** qualified
- **Sources:** SRC-HIST-0013
- **Last checked:** 2026-12-06
- **Locator:** Al-Kadi historical study on Arabic contributions and the treatise attributed to al-Kindi.
- **Limitations:** Manuscript dating, transmission and priority claims require careful historiographical treatment.
- **Related topics:** A04.001, B01.008, B03.006

### CLM-HIST-0002
- **Claim:** Kerckhoffs's 1883 article states six desiderata for military cryptography; one is that the system should remain secure even if the enemy knows the system, provided the key remains secret.
- **Type:** historical_fact
- **Scope:** Kerckhoffs's La Cryptographie militaire, January/February 1883.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0017
- **Last checked:** 2026-12-06
- **Locator:** Section "Desiderata de la cryptographie militaire", especially the requirement concerning enemy knowledge of the system.
- **Limitations:** The modern "Kerckhoffs's principle" phrase is a condensed interpretation; the original article contains six requirements in a military context.
- **Related topics:** A04.001, B04.001

### CLM-HIST-0003
- **Claim:** Vernam's Secret Signaling System patent application was filed on 1918-09-13 and patent US 1,310,719 was issued on 1919-07-22.
- **Type:** historical_fact
- **Scope:** US patent record for the telegraph secret-signaling system.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0018
- **Last checked:** 2026-12-06
- **Locator:** Patent bibliographic record and filing/grant dates.
- **Limitations:** These dates describe patent events; they should not be conflated with every later definition of the one-time pad.
- **Related topics:** A04.001, B04.002, B03.004

### CLM-HIST-0004
- **Claim:** Perfect secrecy for a one-time pad requires a key that is uniformly random, independent of the plaintext, at least as long as the message, secret and never reused.
- **Type:** theoretical_result
- **Scope:** Information-theoretic one-time-pad construction.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0010, SRC-CRYPTO-0018
- **Last checked:** 2026-12-06
- **Locator:** Shannon's treatment of perfect secrecy; compare with the Vernam telegraph patent's system description.
- **Limitations:** A Vernam-style combination is not automatically a perfect one-time pad unless all key-generation and use conditions hold.
- **Related topics:** A04.001, B03.002, B03.004, B03.006, B04.002

### CLM-HIST-0005
- **Claim:** Shannon's paper "Communication Theory of Secrecy Systems" was published in 1949 and drew on earlier classified wartime work reported in 1945.
- **Type:** historical_fact
- **Scope:** Publication history of Shannon's secrecy-system work.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0010
- **Last checked:** 2026-12-06
- **Locator:** Paper front matter and its note concerning the earlier confidential report.
- **Limitations:** The 1945 report and 1949 publication are separate events.
- **Related topics:** A04.001, B03.006, B04.001

### CLM-HIST-0006
- **Claim:** Official GCHQ and NSA retrospective accounts describe Ellis, Cocks and Williamson as carrying out classified work on non-secret/public-key encryption and key exchange during approximately 1969–1974, with public disclosure in 1997.
- **Type:** historical_fact
- **Scope:** The UK GCHQ classified public-key work as described in official institutional histories.
- **Status:** qualified
- **Sources:** SRC-CRYPTO-0012, SRC-CRYPTO-0014
- **Last checked:** 2026-12-06
- **Locator:** Official biographies and historical account entries for Ellis, Cocks and Williamson.
- **Limitations:** These are retrospective institutional accounts of classified work. Distinguish the secret work, public disclosure and independently published academic work.
- **Related topics:** A04.002, B05.001, B05.002

### CLM-HIST-0007
- **Claim:** Diffie and Hellman's "New Directions in Cryptography" was published in 1976 and publicly developed the ideas of public-key cryptography and key exchange.
- **Type:** historical_fact
- **Scope:** IEEE Transactions on Information Theory, Vol. 22, No. 6.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0013
- **Last checked:** 2026-12-06
- **Locator:** Paper abstract and sections on public-key cryptography and key distribution.
- **Limitations:** The paper is foundational; it is not a complete specification of modern authenticated key-agreement protocols.
- **Related topics:** A04.002, B02.003, B05.001, B05.002

### CLM-HIST-0008
- **Claim:** RSA was documented in an MIT technical memorandum in April 1977 and published in Communications of the ACM in February 1978.
- **Type:** historical_fact
- **Scope:** RSA original technical memorandum and journal paper.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0011
- **Last checked:** 2026-12-06
- **Locator:** MIT repository bibliographic record, author-hosted paper and DOI record.
- **Limitations:** Do not conflate first technical memorandum circulation with journal publication; the original paper is not a modern safe-implementation guide.
- **Related topics:** A04.002, B02.001, B02.002, B05.001, B05.009

### CLM-HIST-0009
- **Claim:** Chaum's 1982 blind-signature construction allows a signer to sign a blinded message without learning the original message, enabling a later unblinded signature to be verified under the signer's public key.
- **Type:** technical_design
- **Scope:** Chaum's blind-signature construction as presented in "Blind Signatures for Untraceable Payments".
- **Status:** supported
- **Sources:** SRC-HIST-0001
- **Last checked:** 2026-12-06
- **Locator:** Blind-signature protocol description and untraceable-payment discussion.
- **Limitations:** Privacy depends on the specific construction and side-channel environment; blind signatures do not by themselves solve every double-spending or identity problem.
- **Related topics:** A04.004, B05.003, B05.009

### CLM-HIST-0010
- **Claim:** In Chaum's online eCash model, the issuer checks the serial number of a presented digital coin against a cleared/spent list to detect a duplicate presentation.
- **Type:** technical_design
- **Scope:** The online digital-cash scheme described in Chaum's 1982 paper.
- **Status:** supported
- **Sources:** SRC-HIST-0001
- **Last checked:** 2026-12-06
- **Locator:** Payment/clearing procedure where the bank adds a coin identifier to a list of cleared notes and rejects a repeated identifier.
- **Limitations:** This issuer-maintained spent list is not decentralized blockchain consensus.
- **Related topics:** A04.004, A02.002, D01.006

### CLM-HIST-0011
- **Claim:** DigiCash and Deutsche Bank issued public statements about eCash demonstrations/pilot arrangements in 1996 and a further pilot programme in 1997; these statements document announced pilots, not evidence of mass adoption.
- **Type:** historical_fact
- **Scope:** DigiCash/Deutsche Bank public press releases and company communications.
- **Status:** qualified
- **Sources:** SRC-HIST-0008, SRC-HIST-0010
- **Last checked:** 2026-12-06
- **Locator:** 1996 press release; 1997-10-08 pilot release and its stated planned participants/merchant footprint.
- **Limitations:** Corporate press releases are primary evidence of what the organizations announced, not independent security evaluation or proof that all target users became active.
- **Related topics:** A04.004, A03.001

### CLM-HIST-0012
- **Claim:** DigiCash filed for Chapter 11 protection in November 1998, according to contemporary reporting.
- **Type:** historical_fact
- **Scope:** DigiCash company status reported in November 1998.
- **Status:** qualified
- **Sources:** SRC-HIST-0021
- **Last checked:** 2026-12-06
- **Locator:** WIRED article dated 1998-11-06.
- **Limitations:** The source is contemporary secondary journalism; the company's commercial outcome must not be presented as proof that the underlying blind-signature cryptography was broken.
- **Related topics:** A04.004, A04.009

### CLM-HIST-0013
- **Claim:** Hashcash was designed as a proof-of-work mechanism to raise the cost of abuse such as spam/denial-of-service requests; Back's detailed paper was published in 2002, while the idea is commonly dated to 1997.
- **Type:** technical_design / historical_fact
- **Scope:** Adam Back's Hashcash proposal and paper.
- **Status:** supported
- **Sources:** SRC-HIST-0002
- **Last checked:** 2026-12-06
- **Locator:** Original paper's date and sections describing cost-function construction and verification.
- **Limitations:** Hashcash's anti-abuse design is not itself a decentralized cryptocurrency consensus protocol.
- **Related topics:** A04.005, E04.001, B04.004

### CLM-HIST-0014
- **Claim:** Wei Dai's b-money proposal, dated November 1998, describes two different protocol designs: a replicated participant ledger in the first and a server-subset/bonded-server arrangement in the second.
- **Type:** proposal_description
- **Scope:** The original b-money proposal.
- **Status:** supported
- **Sources:** SRC-HIST-0016
- **Last checked:** 2026-12-06
- **Locator:** Sections "The first protocol" and "The second protocol".
- **Limitations:** b-money is a proposal, not evidence of a deployed production network.
- **Related topics:** A04.006, D01.001, C02.001

### CLM-HIST-0015
- **Claim:** b-money's author explicitly identified the difficulty of agreeing on the cost of computational work as hardware capabilities changed.
- **Type:** proposal_limitation
- **Scope:** Appendix A of the b-money proposal.
- **Status:** supported
- **Sources:** SRC-HIST-0016
- **Last checked:** 2026-12-06
- **Locator:** Appendix A, "Cost of computation".
- **Limitations:** This is the author's stated design concern; it should not be generalized into proof that every PoW system necessarily fails to price computation.
- **Related topics:** A04.006, E04.001, A05.006

### CLM-HIST-0016
- **Claim:** Bit Gold's 2005 proposal combines costly proof-of-work strings, distributed timestamp services and a distributed title registry/chain of title; these components have different roles.
- **Type:** proposal_description
- **Scope:** Nick Szabo's Bit Gold text dated 2005-12-29.
- **Status:** qualified
- **Sources:** SRC-HIST-0004
- **Last checked:** 2026-12-06
- **Locator:** Sections on challenge strings, proof-of-work, timestamping, distributed title registry and chain of title.
- **Limitations:** The text is a proposal; the hosted PDF is a third-party mirror and its provenance must be disclosed. Do not equate its architecture automatically with Bitcoin's block-chain consensus.
- **Related topics:** A04.006, E04.001, D01.001, B05.003

### CLM-HIST-0017
- **Claim:** RPOW was announced by Hal Finney in August 2004 as a reusable proof-of-work prototype relying on a mint/server and trusted-hardware/remote-attestation assumptions.
- **Type:** prototype_description
- **Scope:** RPOW announcement and contemporaneous project description.
- **Status:** qualified
- **Sources:** SRC-HIST-0009
- **Last checked:** 2026-12-06
- **Locator:** Announcement dated 2004-08-15 and description of reusable proof-of-work service.
- **Limitations:** RPOW was a prototype with hardware trust assumptions, not an open decentralized PoW consensus network.
- **Related topics:** A04.005, A04.006, L02.005, E04.001

### CLM-HIST-0018
- **Claim:** Satoshi Nakamoto publicly announced the Bitcoin P2P e-cash paper on 2008-10-31; the Bitcoin Core mainnet genesis block uses a timestamp corresponding to 2009-01-03.
- **Type:** historical_fact
- **Scope:** Original mailing-list announcement and Bitcoin Core mainnet chain parameters.
- **Status:** supported
- **Sources:** SRC-HIST-0005, SRC-HIST-0006, SRC-BTC-0008
- **Last checked:** 2026-12-06
- **Locator:** Mailing-list message header; `src/kernel/chainparams.cpp` genesis block timestamp and hash assertion.
- **Limitations:** Whitepaper announcement and genesis block are separate events. The whitepaper is not the complete specification of current Bitcoin.
- **Related topics:** A04.007, A04.008, E01.001

### CLM-HIST-0019
- **Claim:** The Bitcoin Whitepaper cites Hashcash and b-money as references, establishing that those documents are cited in the paper; it does not by itself prove a direct causal relationship between every feature of those proposals and Bitcoin.
- **Type:** documentary_fact / interpretation_boundary
- **Scope:** Bitcoin Whitepaper reference list and historical lineage.
- **Status:** qualified
- **Sources:** SRC-HIST-0005, SRC-HIST-0002, SRC-HIST-0016
- **Last checked:** 2026-12-06
- **Locator:** Whitepaper references to Hashcash and b-money.
- **Limitations:** A citation is evidence of reference, not a complete account of technical influence or implementation reuse.
- **Related topics:** A04.005, A04.006, A04.007


---

## M2-FOUND-03 claims — Computer science foundations

### CLM-CS-0001
- **Claim:** In modern general-purpose computing, a byte is conventionally an 8-bit unit, while historical machine architectures have not always used an 8-bit byte.
- **Type:** technical_convention
- **Scope:** Contemporary computing and digital-data representation.
- **Status:** qualified
- **Sources:** SRC-CS-0005, SRC-CS-0007
- **Last checked:** 2026-12-06
- **Limitations:** Distinguish byte from the more abstract term octet when discussing historical or unusual architectures.
- **Related topics:** L01.001

### CLM-CS-0002
- **Claim:** An unsigned n-bit integer can represent values from 0 through 2^n − 1 inclusive.
- **Type:** mathematical_fact
- **Scope:** Fixed-width unsigned binary integer representation.
- **Status:** supported
- **Sources:** SRC-CS-0005, SRC-CS-0007
- **Last checked:** 2026-12-06
- **Limitations:** Language types may use different widths and overflow semantics; the formula assumes an n-bit unsigned representation.
- **Related topics:** L01.001, L01.003

### CLM-CS-0003
- **Claim:** An n-bit two's-complement signed integer has the range −2^(n−1) through 2^(n−1) − 1 inclusive.
- **Type:** mathematical_fact
- **Scope:** Fixed-width two's-complement representation.
- **Status:** supported
- **Sources:** SRC-CS-0005, SRC-CS-0007
- **Last checked:** 2026-12-06
- **Limitations:** The claim describes the two's-complement representation, not every possible historical signed-number format.
- **Related topics:** L01.001, L01.003

### CLM-CS-0004
- **Claim:** Big-endian and little-endian define different byte orders for multi-byte values; the same numeric value can therefore have different serialized byte sequences under the two conventions.
- **Type:** technical_fact
- **Scope:** Multi-byte integer representation and serialization.
- **Status:** supported
- **Sources:** SRC-CS-0010, SRC-CS-0012
- **Last checked:** 2026-12-06
- **Limitations:** Endianness is a property of a specified representation/field; do not infer the order of every field from one CPU architecture.
- **Related topics:** L01.001, L01.004

### CLM-CS-0005
- **Claim:** UTF-8 is a variable-length encoding of Unicode scalar values, using between one and four bytes per encoded scalar value.
- **Type:** standard_fact
- **Scope:** UTF-8 as specified in RFC 3629.
- **Status:** supported
- **Sources:** SRC-CS-0001
- **Last checked:** 2026-12-06
- **Limitations:** A user-perceived grapheme may contain multiple code points; byte length, code-point count and grapheme count are not interchangeable.
- **Related topics:** L01.001, L01.004

### CLM-CS-0006
- **Claim:** JSON syntax does not, by itself, define a single canonical byte representation for semantically equivalent objects; a cryptographic signature workflow must define exact bytes or a canonicalization/deterministic serialization profile.
- **Type:** standards_interpretation
- **Scope:** JSON data interchange under RFC 8259 and cryptographic serialization.
- **Status:** supported
- **Sources:** SRC-CS-0003, SRC-CS-0004
- **Last checked:** 2026-12-06
- **Limitations:** A protocol may impose its own canonical JSON profile; this claim does not say JSON can never be used for signing.
- **Related topics:** L01.004, B05.008

### CLM-CS-0007
- **Claim:** CBOR defines deterministic-encoding considerations, but applications must specify and follow the applicable deterministic profile to obtain reproducible byte sequences.
- **Type:** standards_fact
- **Scope:** CBOR as specified in RFC 8949.
- **Status:** supported
- **Sources:** SRC-CS-0004
- **Last checked:** 2026-12-06
- **Limitations:** Do not assume arbitrary CBOR encoders produce identical bytes without a specified profile and conformance.
- **Related topics:** L01.004

### CLM-CS-0008
- **Claim:** Big-O notation describes asymptotic growth and does not, by itself, predict the exact runtime of an implementation on a particular machine.
- **Type:** algorithmic_fact
- **Scope:** Asymptotic algorithm analysis.
- **Status:** supported
- **Sources:** SRC-CS-0005, SRC-CS-0007
- **Last checked:** 2026-12-06
- **Limitations:** Practical performance also depends on constants, cache behavior, memory allocation, I/O, implementation and workload.
- **Related topics:** L01.005

### CLM-CS-0009
- **Claim:** A Merkle proof can establish membership of a leaf relative to a given Merkle root under the specified tree-construction rules, but it does not by itself prove that the underlying transaction or block is valid under the full protocol.
- **Type:** cryptographic_data_structure_fact
- **Scope:** Merkle inclusion proofs and protocol validation.
- **Status:** supported
- **Sources:** SRC-CS-0010, SRC-CS-0011
- **Last checked:** 2026-12-06
- **Limitations:** Exact leaf encoding, branch order, odd-node handling and domain separation depend on the protocol's Merkle construction.
- **Related topics:** L01.002, L01.004, D01.005

### CLM-CS-0010
- **Claim:** ACID properties describe transaction guarantees in a database system and are not equivalent to consensus finality in a distributed blockchain protocol.
- **Type:** conceptual_distinction
- **Scope:** Database transactions versus distributed consensus.
- **Status:** supported
- **Sources:** SRC-CS-0008, SRC-CS-0009
- **Last checked:** 2026-12-06
- **Limitations:** Some systems integrate database commit and replication protocols; their exact guarantees must be analyzed at the implementation and system level.
- **Related topics:** L02.003, L02.004, D02.005

### CLM-CS-0011
- **Claim:** A process and a thread are distinct operating-system execution abstractions; multiple threads in one process commonly share the process address space, while separate processes have isolated virtual address spaces subject to the OS model.
- **Type:** operating_system_fact
- **Scope:** General process/thread model, with Linux/POSIX examples.
- **Status:** supported
- **Sources:** SRC-CS-0006, SRC-CS-0013, SRC-CS-0014
- **Last checked:** 2026-12-06
- **Limitations:** Exact process creation, memory-sharing and scheduling semantics vary by operating system and runtime.
- **Related topics:** L01.007, L02.002

### CLM-CS-0012
- **Claim:** Bitcoin transaction structure is serialized into bytes according to protocol-defined field and witness rules; a transaction's internal object representation in a software client is distinct from its wire/storage serialization.
- **Type:** protocol_implementation_fact
- **Scope:** Bitcoin transaction formats and peer-service serialization.
- **Status:** supported
- **Sources:** SRC-CS-0010, SRC-CS-0011, SRC-CS-0012
- **Last checked:** 2026-12-06
- **Limitations:** The exact format depends on transaction version/serialization form; cite the relevant BIP and implementation version when discussing specific bytes.
- **Related topics:** L01.004, E02.001, E05.002


---

## M2-FOUND-04 claims — Mathematics, number theory and algebra

### CLM-MATH-0001
- **Claim:** A function is injective when distinct inputs in its domain map to distinct outputs; it is surjective when every element of the codomain has at least one preimage; bijective means both.
- **Type:** mathematical_definition
- **Scope:** Set-theoretic function definitions.
- **Status:** supported
- **Sources:** SRC-MATH-0001
- **Last checked:** 2026-12-06
- **Limitations:** Injectivity/surjectivity depend on the declared domain and codomain.
- **Related topics:** B01.001

### CLM-MATH-0002
- **Claim:** An equivalence relation is reflexive, symmetric and transitive; congruence modulo n defines an equivalence relation on the integers.
- **Type:** mathematical_definition
- **Scope:** Relations and modular congruence.
- **Status:** supported
- **Sources:** SRC-MATH-0001
- **Last checked:** 2026-12-06
- **Limitations:** Congruence is defined relative to a positive modulus n.
- **Related topics:** B01.001, B02.002

### CLM-MATH-0003
- **Claim:** The Euclidean algorithm computes gcd(a,b) through repeated division with remainder and terminates when the remainder becomes zero.
- **Type:** mathematical_algorithm
- **Scope:** Integers a,b, not both zero.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** Sign conventions for gcd are normally chosen so the gcd is nonnegative.
- **Related topics:** B02.001, B02.002

### CLM-MATH-0004
- **Claim:** A modular inverse of a modulo n exists if and only if gcd(a,n)=1.
- **Type:** mathematical_theorem
- **Scope:** Integers modulo a positive integer n.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** The inverse is unique as a residue class modulo n when it exists.
- **Related topics:** B02.002

### CLM-MATH-0005
- **Claim:** Fermat's little theorem states that for prime p and integer a not divisible by p, a^(p−1) is congruent to 1 modulo p.
- **Type:** mathematical_theorem
- **Scope:** Prime modulus p and p not dividing a.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** The non-divisibility condition is required for this form; the converse is not a general primality test.
- **Related topics:** B02.002, B02.006

### CLM-MATH-0006
- **Claim:** Euler's theorem states that if gcd(a,n)=1, then a^phi(n) is congruent to 1 modulo n.
- **Type:** mathematical_theorem
- **Scope:** Positive integer n and a coprime to n.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** The coprimality condition is necessary for the stated theorem.
- **Related topics:** B02.002, B02.006

### CLM-MATH-0007
- **Claim:** The Euler totient phi(n) counts the positive integers up to n that are relatively prime to n; for distinct primes p and q, phi(pq)=(p−1)(q−1).
- **Type:** mathematical_definition
- **Scope:** Euler's totient function and semiprime n=pq with distinct primes.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009, SRC-MATH-0006
- **Last checked:** 2026-12-06
- **Limitations:** The product formula is stated for distinct primes p and q.
- **Related topics:** B02.001, B02.002, B02.006

### CLM-MATH-0008
- **Claim:** A group is a set with a binary operation satisfying closure, associativity, identity and inverses; a cyclic group is generated by powers or integer multiples of one element.
- **Type:** mathematical_definition
- **Scope:** Abstract group theory.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** Commutativity is an additional property (Abelian group), not part of the definition of every group.
- **Related topics:** B02.003

### CLM-MATH-0009
- **Claim:** The residue classes modulo a prime p form a finite field GF(p); residue classes modulo a composite n do not form a field under ordinary modular addition and multiplication because nonzero non-units exist.
- **Type:** mathematical_theorem
- **Scope:** Integers modulo a positive modulus.
- **Status:** supported
- **Sources:** SRC-MATH-0001, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** This concerns the ring Z/nZ with standard operations.
- **Related topics:** B02.002, B02.004

### CLM-MATH-0010
- **Claim:** Every finite field has cardinality p^m for some prime p and positive integer m, and fields of each such cardinality exist up to isomorphism.
- **Type:** mathematical_theorem
- **Scope:** Classification of finite fields.
- **Status:** supported
- **Sources:** SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** The chapter introduces the result; a full construction via irreducible polynomials requires a separate derivation.
- **Related topics:** B02.004

### CLM-MATH-0011
- **Claim:** The elliptic-curve group operation on a nonsingular Weierstrass curve over a finite field includes a point at infinity as identity and uses defined point-addition and point-doubling rules.
- **Type:** mathematical_definition
- **Scope:** Elliptic curves over finite fields in the form y^2=x^3+ax+b, subject to nonsingularity.
- **Status:** supported
- **Sources:** SRC-MATH-0004, SRC-MATH-0007, SRC-MATH-0008
- **Last checked:** 2026-12-06
- **Limitations:** Coordinate formulas vary by curve form and field characteristic; the chapter's displayed formulas are for a prime field with odd characteristic and ordinary short Weierstrass form.
- **Related topics:** B02.005

### CLM-MATH-0012
- **Claim:** Elliptic-curve scalar multiplication computes Q=kG by repeated application of the group operation; the elliptic-curve discrete logarithm problem asks for k given G and Q.
- **Type:** mathematical_construction / hardness_problem
- **Scope:** Cyclic subgroup generated by base point G.
- **Status:** supported
- **Sources:** SRC-MATH-0004, SRC-MATH-0007, SRC-MATH-0008
- **Last checked:** 2026-12-06
- **Limitations:** Security depends on curve, subgroup order, parameter validation and attack model; the mathematical definition alone does not establish a security level.
- **Related topics:** B02.005, B02.006

### CLM-MATH-0013
- **Claim:** In RSA key construction with distinct primes p and q, n=pq and phi(n)=(p−1)(q−1); e is chosen coprime to phi(n), and d is a modular inverse of e modulo phi(n).
- **Type:** cryptographic_construction
- **Scope:** RSA mathematical key relationship.
- **Status:** supported
- **Sources:** SRC-MATH-0006, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** This relationship is not a complete RSA security specification; modern encryption/signature schemes require standardized encodings such as OAEP or PSS and safe parameter handling.
- **Related topics:** B02.001, B02.002, B02.006, B05.001

### CLM-MATH-0014
- **Claim:** In finite-field Diffie–Hellman, two parties with private exponents a and b and public values g^a and g^b can independently compute the same shared group element g^(ab).
- **Type:** cryptographic_construction
- **Scope:** Cyclic group with agreed generator and valid domain parameters.
- **Status:** supported
- **Sources:** SRC-CRYPTO-0013, SRC-MATH-0009
- **Last checked:** 2026-12-06
- **Limitations:** Basic DH alone does not authenticate parties and is vulnerable to active man-in-the-middle attacks without an authentication mechanism.
- **Related topics:** B02.003, B05.002

### CLM-MATH-0015
- **Claim:** The NIST SP 800-186, FIPS 186-5, SEC 1 and RFC 7748 documents define or recommend specific elliptic-curve parameters and mechanisms; these parameters are not automatically interchangeable with Bitcoin's secp256k1 rules.
- **Type:** standards_scope
- **Scope:** NIST/SECG/IETF elliptic-curve standards versus Bitcoin-specific curve/protocol usage.
- **Status:** supported
- **Sources:** SRC-MATH-0004, SRC-MATH-0005, SRC-MATH-0008, SRC-MATH-0011
- **Last checked:** 2026-12-06
- **Limitations:** A protocol's curve, encoding and signature verification rules must be taken from its governing specification.
- **Related topics:** B02.005, B02.006, B05.003
