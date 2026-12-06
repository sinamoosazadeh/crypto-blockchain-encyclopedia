# Next Action — M1-TAX-02

**Milestone:** M1 — Dependency-aware taxonomy  
**Work package:** M1-TAX-02 — Topic-level prerequisites and dependency audit  
**Status:** `IN_PROGRESS`

## Objective

Turn the high-level domain dependency graph into an explainable, topic-level prerequisite model for the 230 catalogue units.

## Required work

1. Read the 230 topic records and the prerequisite baseline currently recorded in COVERAGE_MATRIX.csv.
2. For every topic, determine whether it has required prerequisites, recommended context, or no prerequisite.
3. Use dependency types consistently:
   - `MATHEMATICAL`
   - `CRYPTOGRAPHIC`
   - `CONCEPTUAL`
   - `NETWORK_PROTOCOL`
   - `CONSENSUS_STATE`
   - `IMPLEMENTATION`
   - `ECONOMIC`
   - `HISTORICAL_CONTEXT`
   - `OPTIONAL_CONTEXT`
4. Explain each dependency in one precise sentence; do not add edges merely because subjects are related.
5. Distinguish direct prerequisites from transitive prerequisites.
6. Detect missing topic IDs, self-edges, duplicate edges and cycles.
7. Do not force a DAG where a genuine mutual dependency exists; document such cycles and choose an appropriate joint-learning cluster.
8. Create `01-architecture/TOPIC_DEPENDENCIES.csv`.
9. Create `01-architecture/DEPENDENCY_AUDIT.md` with counts, checks, unresolved edges and cluster notes.
10. Update DEPENDENCY_MAP.mmd where the topic-level model can be represented clearly without making the graph unreadable.
11. Update COVERAGE_MATRIX.csv to use the refined direct prerequisites and keep the column schema consistent.
12. Update WORK_STATE, this file and CHANGELOG.
13. Re-fetch committed files and run identifier, CSV, reference and graph checks.

## Required deliverable schema

`topic_id,prerequisite_topic_id,dependency_type,necessity,rationale`

- `necessity` must be `REQUIRED` or `RECOMMENDED`.
- A topic with no dependencies is represented in the coverage matrix, not by a fake self-edge.
- Every ID must exist in TOPIC_CATALOGUE.
- No duplicate (topic_id, prerequisite_topic_id) pair is allowed.

## Done criteria

- All 230 topics have been considered, including explicit no-prerequisite cases.
- Every edge has a dependency type, necessity and rationale.
- No unknown, self or duplicate edge remains.
- Cycles are either resolved or transparently documented.
- The model supports a sensible learning sequence.
- QA report committed and M1-TAX-02 reviewed.

## After M1

Proceed to M2 foundation research design, including a source-backed writing plan for money/payment history, cryptographic history, mathematics, cryptographic primitives and distributed systems.
