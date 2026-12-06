# Source Register — Schema and Curation Rules

The source register is an indexed evidence catalogue. It is not a bibliography of everything ever published. A source is added when it supports a planned topic, claim, historical event, implementation detail, or review.

## Required record fields

```yaml
source_id: SRC-AREA-0001
title: "Canonical title"
authors_or_organization: "Author or issuing organization"
canonical_url: "https://..."
source_type: standard | protocol_spec | paper | whitepaper | code | test_vector | audit | incident_report | official_docs | secondary_analysis
evidence_grade: E1 | E2 | E3 | E4 | E5
identifier: "BIP number / RFC / DOI / version / commit / release"
published_or_revised: "YYYY-MM-DD or unknown"
event_date: "YYYY-MM-DD or not_applicable"
accessed: "YYYY-MM-DD"
status: current | draft | superseded | withdrawn | historical | unknown
topics:
  - "Topic ID"
claims_supported:
  - "CLAIM-ID"
locator: "Section, page, line, table, or commit path"
limitations: "Known scope or evidence limitations"
```

## Source quality checks

- The URL is canonical and opens the intended source.
- Author or issuing body is identified.
- Source type and evidence grade are appropriate.
- Version and status are not inferred from a title alone.
- A draft is not described as finalized.
- An implementation document is not treated as a normative standard unless it is one.
- Access date is recorded for living web documents.
- Relevant sections/locators are recorded for long sources.
- The claims supported are listed, not merely the chapter title.

## Stable identifiers

Use area-specific identifiers such as:
- SRC-HIST-xxxx
- SRC-CRYPTO-xxxx
- SRC-BTC-xxxx
- SRC-LN-xxxx
- SRC-ETH-xxxx
- SRC-SEC-xxxx
- SRC-PQC-xxxx
- SRC-REG-xxxx

Identifiers are never reused. If a source is superseded, retain its record and update its status.
