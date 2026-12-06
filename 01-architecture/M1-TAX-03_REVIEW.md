# M1-TAX-03 — External Prerequisites and Conceptual Dependency Review

**Date:** 2026-12-06  
**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Scope:** External reader assumptions; critical dependency paths; category boundaries; original-request traceability  
**Result:** PASS WITH EXPLICIT RESIDUAL LIMITATIONS

## 1. Scope reviewed

Reviewed the current 272-topic catalogue, 492 direct prerequisite edges, the prerequisite review register, external-prerequisite statement, original-request traceability matrix, domain-boundary rules and high-level graph.

## 2. External reader baseline

The project does not assume prior knowledge of:
- Cryptocurrency, Bitcoin, blockchain, tokens, exchanges or wallets.
- Programming, computer science, cryptographic engineering or distributed systems.
- Advanced mathematics, economics, statistics or quantum mechanics.

The only intended external baseline is ordinary Persian literacy, elementary numeracy, ordinary use of a computer or phone for digital study, and optionally basic familiarity with English technical terms. The curriculum must teach specialist knowledge before dependent advanced chapters use it.

The following distinction is explicit:
- Conceptual track: no prior programming is required.
- Code labs and reproducibility exercises: the relevant programming/tooling path must be completed first.
- Source follow-up: Internet access is useful; the main explanatory text is expected to remain readable offline.
- Advanced math and cryptography: taught internally before they are assumed.

Full reader assumptions: `EXTERNAL_PREREQUISITES.md`.

## 3. Eight topics with no direct in-catalogue prerequisite

| Topic ID | Reason it is a valid starting point |
|---|---|
| A01.001 | Introductory definition of money's core functions; examples can be understood from ordinary experience. |
| A04.001 | Historical overview of cryptology can begin with narrative context before formal mathematics. |
| B01.001 | Foundational set/function vocabulary is the starting layer of the formal mathematics path. |
| B04.001 | General security objectives are definitional foundations and need not presuppose a cryptographic primitive. |
| C01.001 | Introductory network vocabulary can begin with everyday communication and address concepts. |
| K01.001 | The existence and purpose of standards/proposal processes can be introduced before technical standards are studied. |
| L01.001 | Bits, bytes and binary representation are introductory computing foundations. |
| M01.001 | The scientific method and falsifiability are foundational research concepts. |

These are intentional curriculum roots, not missing prerequisite records. Readers still receive the external baseline above.

## 4. Critical-path review and corrections

The following conceptual corrections were applied to the direct prerequisite model:

### A. Mining hardware and mining-pool protocols
- ASIC architecture now depends on general computer architecture and a dedicated topic on digital logic, semiconductor foundations and ASIC design.
- Bitcoin nonce-search context is retained as recommended context rather than treated as the only way to understand ASIC design.
- Mining-pool/Stratum networking now depends on general network and message-format fundamentals; peer discovery/gossip is not treated as an equivalent prerequisite.

### B. Atomic swaps and cross-chain bridges
- ECDH is no longer treated as a universal prerequisite for atomic swaps or generic bridge architecture.
- Hash/time-lock mechanisms, transaction models and chain finality form the core learning path for HTLC-based atomic swaps.
- Generic bridge architecture begins with interoperability, operation definitions and finality; threshold/MPC signing is a mechanism-specific recommended branch.
- Light-client bridge analysis now begins with block headers, authenticated structures/Merkle proofs and finality. Zero-knowledge proof knowledge is recommended for ZK-based designs, not asserted as universal.

### C. Rollups and data availability
- Optimistic rollups no longer require prior ZK proof knowledge.
- Validity/ZK rollups explicitly depend on introductory zero-knowledge and proof-system topics.
- Validium analysis includes data-availability assumptions as a direct prerequisite.

### D. Oracles and networking
- TLS is marked as recommended context for oracle integrations rather than a universal requirement; oracle designs do not all use the same off-chain transport architecture.

### E. Signature, key agreement and KEM separation
- The generic digital-signature abstraction has been separated from specific signature families.
- ECDSA, Schnorr and EdDSA are grouped under a dedicated signature-family topic.
- KEM is a separate topic from key agreement and digital signatures.
- The post-quantum chapter now depends on the relevant generic public-key, key-agreement, signature-family and KEM concepts.

### F. Wallet addresses and script policy
- Address generation and script policy now depend on transaction serialization and standard output-script templates rather than treating UTXO coin selection as the essential prerequisite.

### G. Lightning routing and recovery
- Routing depends on network foundations, relevant key-agreement/onion concepts and symmetric encryption; peer discovery remains contextual rather than being conflated with routing.
- Watchtower, force-close and recovery material is linked to wallet backup/recovery and infrastructure operations.

### H. Quantum exposure and AI
- Bitcoin quantum-exposure analysis is linked to the actual output/script and public-key exposure lifecycle, including SegWit/Taproot paths.
- AI limits in cryptanalysis are grounded in cryptographic hardness and cryptanalysis concepts rather than being conflated with Shor's algorithm.

### I. Research methodology
- Statistics now depends on probability foundations.
- Systematic literature review depends on research methodology, reproducibility and technical-reading foundations.
- Technical reading is a foundation topic, not a downstream dependency of systematic review.

### J. Custody and law
- Custody models no longer require hardware-wallet concepts universally.
- A circular dependency between custody models and jurisdictional regulation was detected and removed. The direction is now: custody models inform regulatory analysis; regulation remains contextual in the custody chapter rather than a structural prerequisite.

## 5. Structural validation — current committed data

| Validation | Result |
|---|---:|
| Catalogue topic units | 272 |
| Unique topic IDs | 272 |
| Parent/domain groups | 40 |
| Coverage matrix topic rows | 272 |
| Coverage matrix columns | 9 |
| Typed direct prerequisite edges | 492 |
| Edge columns | 5 |
| Topics with direct in-catalogue prerequisites | 264 |
| Topics with no direct in-catalogue prerequisites | 8 |
| Prerequisite orphan references | 0 |
| Self-edges | 0 |
| Duplicate directed edges | 0 |
| Cycles in detailed topic graph | 0 |
| Prerequisite review rows | 272 |
| Original request groups mapped | 21 |
| Invalid topic IDs in traceability matrix | 0 |
| High-level dependency graph nodes | 35 |
| High-level dependency graph edges | 73 |
| Cycles in high-level graph | 0 |
| Undefined high-level graph endpoints | 0 |

## 6. Dependency type distribution

| Type | Edges |
|---|---:|
| CONSENSUS_STATE | 160 |
| ECONOMIC | 64 |
| IMPLEMENTATION | 57 |
| CRYPTOGRAPHIC | 54 |
| CONCEPTUAL | 53 |
| MATHEMATICAL | 40 |
| NETWORK_PROTOCOL | 32 |
| OPTIONAL_CONTEXT | 19 |
| HISTORICAL_CONTEXT | 13 |
| **Total** | **492** |

Necessity:
- REQUIRED: 450
- RECOMMENDED: 42

## 7. Original request traceability

The 21 original concept/request groups are mapped in `REQUEST_TRACEABILITY_MATRIX.csv`. Every identifier in the matrix was checked against the current catalogue; invalid topic IDs: zero.

This is a scope-traceability check, not a claim that those subjects have already been researched.

## 8. Residual limitations

1. The dependency model is pedagogical, not a formal proof that a protocol implementation requires every listed prerequisite.
2. The current edges have received internal conceptual review but not independent external subject-matter expert review.
3. Some relationships will need refinement when actual chapters and worked examples are drafted.
4. The catalogue does not attempt to encode every possible jurisdiction-specific legal prerequisite, implementation language or hardware specialization.
5. The high-level Mermaid graph is a domain-level map. The CSV edge list is the detailed topic-level model.
6. Source strategies are still domain-level defaults. M2 must add specific versioned primary sources and claim records before research chapters are considered reviewed.

## 9. M1-TAX-03 decision

**M1-TAX-03 — External prerequisites and initial conceptual dependency review: COMPLETE WITH DOCUMENTED LIMITATIONS.**

**M1 — Taxonomy and prerequisite architecture: COMPLETE AS AN INITIAL ARCHITECTURE BASELINE.**

M1 closure means the initial information architecture is sufficiently explicit to begin foundation research. It does not mean that all dependencies are eternally final; chapter-level review may add, remove or reclassify dependencies with a documented reason.

**Next milestone:** M2 — Source-backed foundations research.
