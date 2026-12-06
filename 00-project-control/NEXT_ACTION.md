# Next Action — Single Source of Immediate Work

**Current phase:** M0 — Repository foundation  
**Status:** `IN_PROGRESS`  
**Next work package:** M0-QA-01 — Validate bootstrap and close M0

## Required sequence

1. Verify all control files listed in README.md exist in this repository.
2. Check internal relative Markdown links in README.md and control documents.
3. Check that COVERAGE_MATRIX.csv has a consistent header and valid row shape.
4. Check that all statuses use the controlled vocabulary in SESSION_RESUME.md.
5. Check that ROADMAP, WORK_STATE, and this file agree on the current milestone.
6. Confirm SESSION_RESUME explicitly restricts activity to this exact repository.
7. Record actual validation results in `00-project-control/BOOTSTRAP_QA.md`.
8. If all M0 exit conditions pass, set M0 to complete and queue M1; otherwise list each blocker and its exact remediation.

## After M0 closes

Begin **M1-TAX-01 — Dependency-aware master taxonomy**:
- Decompose each major volume into chapters and subtopics.
- Identify prerequisite concepts for each chapter.
- Build a directed dependency map (DAG where feasible; explicitly record cycles or mutually dependent subjects).
- Distinguish shared foundations from domain-specific prerequisites.
- Assign stable topic IDs.
- Map every topic to a planned source strategy and acceptance criteria.
- Update COVERAGE_MATRIX.csv with topic-level rows.
- Do not begin long-form chapter drafting until the taxonomy is coherent enough to prevent major omissions and duplicated explanations.

## Done criteria for the immediate work package

- QA file committed with truthful pass/fail results.
- M0 exit decision documented.
- WORK_STATE and ROADMAP updated.
- NEXT_ACTION points to one exact next task.
- A Git commit exists on `main` and the files have been re-read from the target repository.
