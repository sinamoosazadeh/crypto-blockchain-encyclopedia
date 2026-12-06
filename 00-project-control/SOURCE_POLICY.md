# Source Policy and Provenance

## 1. Source hierarchy

Prioritize sources in this order, while judging relevance claim by claim:

1. Normative standards and primary protocol specifications: BIP, BOLT, EIP, RFC, ISO, NIST and equivalent standards.
2. Original papers, whitepapers and peer-reviewed scientific publications.
3. Official implementation repositories, immutable releases, tagged source, test vectors and developer specifications.
4. Official incident reports, audits and engineering postmortems.
5. Independent academic and specialist security analyses.
6. Reputable secondary explainers and journalism for context only.

A source's official status does not prove the implementation is deployed, secure, widely adopted or correctly configured.

## 2. Required provenance fields

For each source, capture:
- Stable source ID (e.g. SRC-BTC-0001)
- Title
- Author/organization
- Canonical URL
- Source type and evidence grade
- Publication/revision date
- Access date
- Version, tag, commit, standard number or document identifier
- Relevant section/page/line where practical
- Topics and claims supported
- Status (current, superseded, draft, withdrawn, historical)
- Notes on limitations

## 3. Required claim provenance

High-impact claims must point to one or more source IDs. Examples include:
- Protocol validity rules
- Security assumptions
- Cryptographic strength and quantum resource estimates
- Asset supply or fee mechanics
- Activation and deployment status
- Legal obligations
- Attack feasibility and incident details

Claims with no suitable source must be labeled as analysis, hypothesis or unresolved rather than stated as fact.

## 4. Citation format

Use inline Markdown links or a stable source ID that resolves to the source register. For long chapters, include a References section at the end and precise section/paragraph pointers. Do not cite search-result snippets when the underlying source can be opened. Archive a local snapshot only when licensing permits and the snapshot adds durable value.

## 5. Version discipline

Use immutable URLs whenever possible:
- Git commit or tag
- Versioned standards document
- DOI
- Numbered BIP/BOLT/EIP/RFC
- Official release identifier

For rolling documentation, capture access date and, where possible, a version or commit. Do not imply that a moving page is historically stable.

## 6. Conflicts and corrections

If sources disagree:
1. Identify whether they describe different versions or time periods.
2. Prefer normative primary text for protocol rules.
3. Compare implementation behavior and test results separately.
4. Record the conflict in the chapter.
5. Do not silently choose the source that supports a preferred conclusion.

If a source is superseded, retain its historical record and mark its status; do not delete the audit trail.

## 7. Copyright and reuse

Write original explanations and analysis. Use short quotations only where necessary and attribute them. Do not copy full books, paid reports, proprietary documentation or large source passages without permission. Prefer citations and links to original sources.
