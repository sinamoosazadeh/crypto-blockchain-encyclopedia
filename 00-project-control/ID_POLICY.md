# Identifier Policy

## 1. Topic IDs

- Top-level domains use the existing parent ID such as `A01`, `E06` or `J02`.
- Individual research units use `<PARENT>.<NNN>`, e.g. `E06.003`.
- The parent code identifies the classification cluster; the numeric suffix identifies a stable research unit.
- IDs are immutable. A title change does not cause an ID change.
- A split creates new IDs and retires the old unit with a crosswalk entry.
- A merge creates a new ID or retains a clearly justified canonical ID; all retired identifiers remain in the crosswalk.
- IDs must not be recycled.

## 2. Source IDs

Format: `SRC-<AREA>-<NNNN>`.

Examples: `SRC-BTC-0001`, `SRC-PQC-0001`, `SRC-REG-0001`.

Area codes should be short and stable. Assign the next unused number; never reuse a retired source ID.

## 3. Claim IDs

Format: `CLM-<AREA>-<NNNN>`.

A claim ID represents one concise, testable claim. Compound or conditional claims should be split.

## 4. Decision IDs

Format: `DEC-NNNN`. Decisions remain in DECISION_LOG even when superseded.

## 5. Incident/case-study IDs

Format: `CASE-<AREA>-<NNNN>`. The identifier points to a case record; it must not imply facts not established by evidence.

## 6. Status vocabulary

Use only:
- NOT_STARTED
- IN_PROGRESS
- BLOCKED
- DRAFTED
- SOURCE_REVIEWED
- TECHNICALLY_REVIEWED
- AUDITED
- COMPLETE

Status progression is not necessarily linear. For example, a technically reviewed chapter may return to IN_PROGRESS after a material protocol change.

## 7. Coverage matrix

The canonical topic coverage file is `00-project-control/COVERAGE_MATRIX.csv`. Its columns are:
`topic_id,parent_id,topic,status,direct_prerequisites,primary_source_strategy,chapter_path,prerequisite_model_status,notes`.

Direct prerequisites are initially modeled in `01-architecture/TOPIC_DEPENDENCIES.csv`; every topic is assessed in `01-architecture/TOPIC_PREREQUISITE_REVIEW.csv`. The initial model is not independent subject-matter review and must be verified during chapter research. A topic with no direct catalogue prerequisite is explicitly labeled; do not invent a self-edge.
