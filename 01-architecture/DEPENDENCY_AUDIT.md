# Topic Dependency Audit — Current Initial Model

**Last updated:** 2026-12-06  
**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Scope:** 272-topic catalogue and current typed prerequisite model  
**Result:** STRUCTURAL PASS — SUBJECT-MATTER REVIEW CONTINUES DURING CHAPTER RESEARCH

## 1. Current model size

| Measure | Result |
|---|---:|
| Catalogue topics | 272 |
| Unique topic IDs | 272 |
| Parent/domain groups | 40 |
| Topic-to-topic prerequisite edges | 492 |
| Topics with at least one direct edge | 264 |
| Topics with no direct in-catalogue edge | 8 |
| Orphan prerequisite references | 0 |
| Self-edges | 0 |
| Duplicate target/prerequisite pairs | 0 |
| Cycles in detailed directed graph | 0 |
| Nodes covered by topological ordering | 272 |

The eight root topics are A01.001, A04.001, B01.001, B04.001, C01.001, K01.001, L01.001 and M01.001. Each is a valid introductory starting point; reasons are recorded in `M1-TAX-03_REVIEW.md`.

## 2. Dependency type distribution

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

## 3. Structural checks

- [x] All 272 catalogue IDs are unique.
- [x] Coverage matrix contains one row for every catalogue ID.
- [x] Every prerequisite review record maps to a catalogue topic.
- [x] Every prerequisite edge endpoint exists.
- [x] No orphan IDs, self-edges or duplicate edge pairs.
- [x] Detailed topic graph is acyclic.
- [x] High-level graph has 35 nodes and 73 edges; all endpoints exist and the graph is acyclic.
- [x] All 21 original request groups map only to valid topic IDs.

## 4. Material conceptual corrections

- ASIC architecture now has an explicit hardware/digital-logic prerequisite.
- Mining-pool/Stratum networking is based on networking and message-format foundations, not peer discovery/gossip.
- Atomic swaps do not universally require ECDH.
- Generic bridges do not universally require key agreement; bridge trust model is mechanism-specific.
- Light-client bridges are not assumed to require ZK proofs; header/Merkle/finality verification is primary.
- Optimistic rollups do not require ZK proof knowledge as a prerequisite.
- Validity rollups do require ZK/proof-system context.
- TLS is contextual for oracles rather than a universal prerequisite.
- Digital-signature abstraction, signature families and KEM have separate topic IDs.
- Custody models and jurisdictional regulation no longer form a circular prerequisite relation.
- Lightning routing and recovery are connected to the appropriate networking, cryptographic and backup concepts.

Full reasoning and limitations are in `M1-TAX-03_REVIEW.md`.

## 5. Interpretation

A structurally acyclic model is useful for constructing a learning sequence, but it does not prove that every edge is ideal. The current model must be checked against chapter content, standards and implementation variants. It remains revisable through documented changes.

The coverage matrix and edge register represent architecture planning, not completed research. A topic remains `NOT_STARTED` until a substantive chapter is created and reviewed.
