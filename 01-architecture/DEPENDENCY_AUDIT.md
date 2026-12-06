# Topic Dependency Audit — Initial Model

**Date:** 2026-12-06  
**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Scope:** M1-TAX-02 initial prerequisite model  
**Result:** STRUCTURAL PASS — SUBJECT-MATTER REVIEW PENDING

## 1. Model size

| Measure | Result |
|---|---:|
| Catalogue topics | 261 |
| Unique topic IDs | 261 |
| Parent/domain groups | 40 |
| Topic-to-topic prerequisite edges | 439 |
| Topics with at least one direct edge | 247 |
| Topics with no direct in-catalogue edge | 14 |
| Orphan prerequisite references | 0 |
| Self-edges | 0 |
| Duplicate target/prerequisite pairs | 0 |
| Cycles in detailed directed graph | 0 |
| Nodes covered by topological ordering | 261 |

## 2. Dependency type distribution

| Type | Edges |
|---|---:|
| CONSENSUS_STATE | 150 |
| ECONOMIC | 57 |
| IMPLEMENTATION | 53 |
| CONCEPTUAL | 50 |
| CRYPTOGRAPHIC | 44 |
| MATHEMATICAL | 45 |
| NETWORK_PROTOCOL | 29 |
| HISTORICAL_CONTEXT | 11 |
| **Total** | **439** |

Necessity:
- REQUIRED: 428
- RECOMMENDED: 11

The edge list records a rationale for every dependency. The type definitions and direction rules are in `00-project-control/DEPENDENCY_TYPE_POLICY.md`.

## 3. Validation results

- [x] All catalogue topic IDs are unique.
- [x] The coverage matrix contains one row per catalogue topic.
- [x] The prerequisite review register contains one row per catalogue topic.
- [x] Every prerequisite ID in the matrix exists in the catalogue.
- [x] Every edge endpoint exists in the catalogue.
- [x] No self-dependency exists.
- [x] No duplicate directed dependency pair exists.
- [x] The detailed graph is acyclic under the current initial edge set.
- [x] The high-level graph has 35 declared nodes and 73 edges.
- [x] All high-level graph edge endpoints are declared.
- [x] The high-level graph is acyclic under the current model.
- [x] The coverage matrix uses a consistent nine-column schema.

## 4. Interpretation and limitations

1. The model is an initial pedagogical dependency graph, not a formal statement that one protocol implementation requires another.
2. The edge list was constructed from the taxonomy and known conceptual relationships. It has not yet received independent subject-matter expert review.
3. Some topics have no direct in-catalogue prerequisite. This does not mean a reader needs no prior knowledge at all; general literacy and external foundation topics may still apply.
4. The high-level Mermaid graph represents domain relationships and learning flow; the CSV edge list is the detailed source for topic-level dependencies.
5. Acyclicity shows that the current graph supports a topological learning order. It does not prove that every edge is pedagogically optimal or that the taxonomy has no omissions.
6. Source strategy remains a domain-level starting point. Each research chapter must identify specific primary sources and claim provenance.
7. The parent/domain count expanded after the initial 230-topic QA when economic, computing, security-engineering and research-method prerequisites were added. This report describes the current 261-topic state.

## 5. Decision

**M1-TAX-02 — Initial topic-level prerequisite model: COMPLETE WITH LIMITATIONS.**

**M1 overall: IN_PROGRESS.**

Next: M1-TAX-03 — review external prerequisites and verify cross-domain dependency assumptions before large-scale chapter drafting.
