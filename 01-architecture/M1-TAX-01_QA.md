# M1-TAX-01 QA — Initial 230-Topic Snapshot

**Date:** 2026-12-06  
**Snapshot note:** This QA records the original 230-topic catalogue before the later addition of economic, computing, security-engineering and research-method foundations. Current coverage is 261 topics; see DEPENDENCY_AUDIT.md for the latest structural audit.  
**Repository:** `sinamoosazadeh/crypto-blockchain-encyclopedia`  
**Branch:** `main`  
**Work package:** M1-TAX-01  
**Result:** PASS WITH DOCUMENTED LIMITATIONS

## 1. Artefacts included

- `01-architecture/TOPIC_CATALOGUE.md`
- `01-architecture/DOMAIN_BOUNDARIES.md`
- `01-architecture/DEPENDENCY_MAP.mmd`
- `01-architecture/RESEARCH_SEQUENCE.md`
- `01-architecture/README.md`
- Updated `00-project-control/MASTER_TAXONOMY.md`
- Expanded `00-project-control/COVERAGE_MATRIX.csv`
- `00-project-control/ID_POLICY.md`

## 2. Measured checks

| Check | Result |
|---|---:|
| Granular catalogue topics | 230 |
| Unique topic IDs | 230 |
| Parent/domain groups represented | 35 |
| Coverage matrix topic rows | 230 |
| Coverage matrix fields per row | 8 |
| Catalogue IDs missing from matrix | 0 |
| Orphaned parent-level prerequisite references | 0 |
| High-level dependency graph nodes | 28 |
| High-level dependency graph edges | 56 |
| Edges with undeclared endpoints | 0 |
| Cycles in parsed high-level dependency graph | 0 |
| Broken local links in inspected Markdown entry points | 0 |

## 3. Checks performed

- Fetched files from the target repository after commit.
- Parsed topic IDs from the catalogue and verified uniqueness.
- Parsed the coverage CSV with quoted-field support.
- Compared catalogue IDs to matrix IDs.
- Verified that every listed parent-level prerequisite points to a topic ID present in the matrix.
- Parsed Mermaid node and edge declarations.
- Checked that every graph edge references declared nodes.
- Ran a directed-acyclic-graph check on the parsed high-level graph.
- Resolved local Markdown links in README.md, architecture README and master taxonomy against the repository file listing.
- Corrected a relative-link issue in the master taxonomy before this report.

## 4. Limitations — not covered by this pass

1. The dependency map is a high-level domain graph, not yet a complete topic-by-topic DAG.
2. The matrix currently applies a parent-domain prerequisite baseline to child topics. Fine-grained prerequisites, dependency types and explanations are the next work package.
3. Source strategies are assigned at parent-domain level; specific source records have not yet been collected for all 230 topics.
4. Mermaid source was structurally parsed by checking declarations and edges; it has not yet been rendered by an independent Mermaid renderer.
5. No long-form research chapters have been drafted, source-reviewed or technically reviewed.
6. No external factual claims are being certified by this taxonomy QA.

## 5. Decision

**M1-TAX-01 — Initial topic decomposition and architecture: COMPLETE.**

**M1 overall: IN_PROGRESS.**

The next required work package at the time of this snapshot was M1-TAX-02. That work package has since been completed as an initial dependency model; current continuation is M1-TAX-03 as recorded in WORK_STATE.md and NEXT_ACTION.md.
