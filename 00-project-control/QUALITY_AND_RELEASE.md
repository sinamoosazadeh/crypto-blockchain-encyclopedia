# Quality Assurance and Release Policy

## 1. QA layers

### Structural QA
- File and directory naming
- Markdown parsing
- Internal relative links
- Image and diagram references
- Mermaid syntax where validator available
- CSV/JSON/YAML validity
- Duplicate headings and broken anchors
- Encoding and line-ending consistency

### Source QA
- Citation target resolves
- Source identity and version recorded
- Publication and access dates present where required
- Claim/source relationship is explicit
- Superseded or draft documents are labeled
- No unsupported citations or fabricated sources

### Scientific QA
- Definitions and equations correct
- Prerequisites explained
- No category errors between protocol, consensus, script, payment, network, custody and economics layers
- Assumptions and uncertainty explicit
- Competing explanations handled fairly
- Claims match stated time/version boundary

### Technical QA
- Protocol flows and state transitions consistent with primary specifications
- Data formats and field meanings correct
- Code examples reviewed and safe
- Test vectors or reproducibility evidence included where applicable
- Implementation behavior distinguished from normative specification

### Security QA
- Threat model and adversary capability explicit
- Trust boundaries documented
- Mitigations and residual risks stated
- Theoretical and practical attack claims distinguished
- No secrets or harmful operational material exposed
- Security conclusions independently reviewed where possible

### Editorial QA
- Clear Persian prose
- Canonical English terms retained
- Acronyms defined
- No circular explanations or unnecessary duplication
- Tables and diagrams add genuine value
- Cross-links lead to prerequisites and related subjects

## 2. Severity model

- **Blocker:** A critical false claim, unsafe instruction, invalid core protocol explanation, leaked secret, or broken project recovery mechanism.
- **Major:** Significant missing prerequisite, incorrect technical detail, unsupported high-impact assertion, or broken essential cross-reference.
- **Minor:** Local terminology, formatting or non-critical source issue.
- **Editorial:** Readability or presentation improvement.

A release cannot pass with unresolved Blockers. Major issues require explicit disposition; they cannot be silently ignored.

## 3. Status rules

- NOT_STARTED: no substantive work.
- IN_PROGRESS: active research or drafting.
- BLOCKED: dependent on unavailable evidence, permission or unresolved issue.
- DRAFTED: prose exists but reviews are incomplete.
- SOURCE_REVIEWED: references and provenance checked.
- TECHNICALLY_REVIEWED: mechanism and claims technically checked.
- AUDITED: all applicable QA layers completed.
- COMPLETE: acceptance criteria met and recorded.

## 4. Release contents

Each release should include:
- Scope and cutoff date
- Changelog
- Commit/tag identifier
- Chapter coverage/status matrix
- Source and claim register versions
- QA report
- Known gaps and limitations
- Build/reproduction instructions if a site or generated artifact is included

## 5. No false completion

A large number of files, words or diagrams does not constitute completeness. A release is a reviewed snapshot of a defined scope at a defined date, not a claim that the entire universe of cryptocurrency knowledge has been exhausted.
