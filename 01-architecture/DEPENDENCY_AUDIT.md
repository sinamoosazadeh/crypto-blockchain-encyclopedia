# Topic Dependency Audit — Current Initial Model

**Last updated:** 2026-12-06  
**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Scope:** M1-TAX-02 initial prerequisite model, expanded after foundation-gap review  
**Result:** STRUCTURAL PASS — SUBJECT-MATTER REVIEW PENDING

## 1. Current model size

| Measure | Result |
|---|---:|
| Catalogue topics | 269 |
| Unique topic IDs | 269 |
| Parent/domain groups | 40 |
| Topic-to-topic prerequisite edges | 455 |
| Topics with at least one direct edge | 261 |
| Topics with no direct in-catalogue edge | 8 |
| Orphan prerequisite references | 0 |
| Self-edges | 0 |
| Duplicate target/prerequisite pairs | 0 |
| Cycles in detailed directed graph | 0 |
| Nodes covered by topological ordering | 269 |

The eight topics with no direct in-catalogue prerequisite are: A04.001, B01.001, B04.001, C01.001, K01.001, L01.001, M01.001 and any future additions explicitly identified by the current prerequisite review register. Their lack of an internal predecessor does not remove the external baseline listed in EXTERNAL_PREREQUISITES.md.

## 2. Dependency type distribution

| Type | Edges |
|---|---:|
| CONSENSUS_STATE | 150 |
| ECONOMIC | 63 |
| IMPLEMENTATION | 54 |
| CONCEPTUAL | 51 |
| CRYPTOGRAPHIC | 44 |
| MATHEMATICAL | 35 |
| NETWORK_PROTOCOL | 29 |
| OPTIONAL_CONTEXT | 18 |
| HISTORICAL_CONTEXT | 11 |
| **Total** | **455** |

Necessity:
- REQUIRED: 426
- RECOMMENDED: 29

The edge list records a rationale for every dependency. Definitions and direction rules are in `00-project-control/DEPENDENCY_TYPE_POLICY.md`.

## 3. Validation results

- [x] All 269 catalogue topic IDs are unique.
- [x] The coverage matrix contains one row per catalogue topic.
- [x] The prerequisite review register contains one row per catalogue topic.
- [x] Every prerequisite ID in the matrix exists in the catalogue.
- [x] Every dependency edge endpoint exists in the catalogue.
- [x] No self-dependency exists.
- [x] No duplicate directed dependency pair exists.
- [x] The detailed graph is acyclic under the current initial edge set.
- [x] The high-level graph has 35 declared nodes and 73 edges.
- [x] All high-level graph edge endpoints are declared.
- [x] The high-level graph is acyclic under the current model.
- [x] The coverage matrix uses a consistent nine-column schema.
- [x] The external reader baseline is recorded.
- [x] The original requested concepts are mapped in REQUEST_TRACEABILITY_MATRIX.csv.

## 4. Foundational expansion

The initial 230-topic draft was extended to 269 topics after identifying additional prerequisites:
- Elementary algebra, linear algebra, complex numbers, proof methods and calculus.
- Information theory.
- Command-line and developer-tool literacy.
- Technical and scholarly reading.
- Quantum-mechanics foundations.
- Economic, computer-science, operating-system/database, security-engineering and research-method foundations.

The previous M1-TAX-01 QA report remains a historical snapshot of the first 230-topic state. This report is the current structural audit.

## 5. Interpretation and limitations

1. The model is a pedagogical dependency graph, not a formal assertion that one protocol implementation requires another at runtime.
2. The edges were initially modeled from the taxonomy and conceptual relationships. They have not yet received independent subject-matter expert review.
3. Some prerequisite rationales are concise and must be refined against the actual chapter content.
4. Eight topics have no direct in-catalogue predecessor. Basic literacy, numeracy and ordinary device use remain external baseline assumptions; advanced math, crypto, programming, finance and quantum expertise are not assumed.
5. The high-level Mermaid graph represents domain relationships; the CSV edge list is the detailed source for topic-level dependencies.
6. Acyclicity shows that the current model supports a topological learning order. It does not prove every edge is pedagogically optimal or that no topic is missing.
7. Source strategies are starting points. Each actual chapter must identify and review specific primary sources.
8. The topic traceability matrix maps the original user requirements to IDs; it does not imply that those subjects have been researched.

## 6. Decision

**M1-TAX-02 — Initial topic-level prerequisite model: COMPLETE WITH DOCUMENTED LIMITATIONS.**

**M1 overall: IN_PROGRESS.**

Next: M1-TAX-03 — review external assumptions, verify critical dependency chains and correct over-broad or missing edges before large-scale chapter drafting.
