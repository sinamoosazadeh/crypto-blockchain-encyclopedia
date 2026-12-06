# Research Methodology

## 1. Research unit

The fundamental unit is a **claim-supported topic**, not an arbitrary word count. Each chapter must state:
- What question it answers.
- What it assumes the reader already knows.
- What it excludes.
- Which primary sources govern the description.
- Which implementations or versions are being described.
- What evidence supports each material conclusion.
- What remains uncertain or disputed.

## 2. Research sequence

1. Define topic boundaries and prerequisites.
2. Search for primary specifications, standards, papers, source code, test vectors and official design documents.
3. Establish a version and date boundary.
4. Read the relevant source sections and inspect diagrams, tables, normative keywords and change history.
5. Identify independent implementations, audits, known incidents and scholarly analyses.
6. Extract claims into a claim register before drafting high-impact conclusions.
7. Draft in Persian with canonical English terms.
8. Add diagrams and examples where they clarify a mechanism.
9. Cross-check terminology and claims against sources.
10. Review technical accuracy, completeness, uncertainty and internal consistency.
11. Record source and review state.
12. Commit and update the checkpoint.

## 3. Evidence grading

Use these labels in the claim/source registry:
- **E1 — Normative/primary:** standard, protocol specification, BIP/BOLT/EIP/RFC, official code or test vector.
- **E2 — Peer-reviewed:** peer-reviewed academic paper or established scientific publication.
- **E3 — Official technical:** official engineering documentation, audit, incident report or repository documentation.
- **E4 — Secondary expert:** reputable independent technical analysis.
- **E5 — Context only:** journalism, general educational explanation, forum or community discussion.

A claim may need multiple sources. A source's authority is claim-specific; official project documentation is not automatically independent evidence of security or adoption.

## 4. Claim classification

Every material claim should be identifiable as one of:
- Normative protocol rule
- Implemented behavior
- Observed network behavior
- Historical fact
- Measured empirical result
- Mathematical/theoretical result
- Economic model or incentive analysis
- Legal/regulatory statement
- Forecast or scenario
- Interpretation or contested hypothesis

Never present a forecast, interpretation or marketing statement as a verified fact.

## 5. Version and time control

For evolving systems, record:
- Publication date of the document.
- Date the described event occurred, if different.
- Specification version, release tag or commit.
- Deployment/activation date when relevant.
- Date the information was accessed.
- Whether the information is still current.

For a proposal, record its status and status-check date. A proposal is not an activated protocol rule. For code, cite a tag or commit rather than relying solely on a moving default branch.

## 6. Technical analysis requirements

Where relevant, explain:
- Inputs, outputs, preconditions and postconditions.
- Message or transaction structure.
- State transitions and validation rules.
- Serialization and canonical encodings.
- Algorithms, parameters and complexity.
- Trust assumptions and failure modes.
- Economic costs, incentives and attack profitability.
- Interactions with adjacent layers.
- Compatibility, upgrade and migration behavior.
- Known implementation divergence.

## 7. Security analysis requirements

Use a defined adversary model. Consider capabilities, access, resources, timing, persistence, collusion and visibility. Separate:
- Theoretical possibility
- Demonstrated proof of concept
- Practical exploit under stated conditions
- Active incident or observed abuse

For cryptographic security, state the hardness assumption, security parameter, algorithm family and relevant quantum/classical model. Do not use vague labels such as "unhackable" or "quantum-proof" without a precise, qualified explanation.

## 8. Reproducibility

For calculations or experiments, record dataset/version, code revision, environment, parameters, procedure, expected output, observed output and limitations. Keep executable examples safe and non-destructive. Do not include secrets.

## 9. Writing and translation

Persian must be natural and technically accurate. Retain canonical English terms at first use. Distinguish literal translation from accepted Persian technical usage. Include alternative names and common misconceptions in the glossary. Do not translate identifiers, opcodes, code, variable names, field names or standard identifiers.

## 10. Review

A chapter must receive:
- Source review
- Technical review
- Cross-chapter consistency review
- Citation/link review
- Security-sensitive claim review when applicable
- Final editorial review

If a review has not been performed, mark it pending.
