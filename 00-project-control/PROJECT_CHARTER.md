# Project Charter

## 1. Mission

Build a Persian-first, technically rigorous, source-grounded encyclopedia covering the conceptual foundations, history, mathematics, cryptography, distributed systems, blockchain architectures, digital assets, protocol layers, economic mechanisms, custody systems, interoperability, privacy, and security of the cryptocurrency ecosystem.

The Bitcoin SegWit/Taproot/Lightning and quantum-security research that initiated the project remains a major specialized track, but it is embedded within the complete prerequisite knowledge architecture rather than treated as an isolated subject.

## 2. Intended audience

The encyclopedia must support multiple levels without diluting technical depth:
- New learners who need a carefully ordered conceptual foundation.
- Technical readers who need protocol-level explanations.
- Developers who need implementation details, standards, code references, and test vectors.
- Security researchers who need threat models, assumptions, attack surfaces, and failure analysis.
- Researchers who need source provenance, version history, and explicit uncertainty.

## 3. Scope

The scope includes money and payment history; cryptography and mathematics; networks and distributed systems; blockchain and DLT; Bitcoin; mining and consensus; transactions and scripting; wallets and custody; Layer 2; smart contracts; other chains; tokens and stablecoins; scaling; exchanges and DeFi; swaps, bridges and cross-chain protocols; privacy; security; quantum computing; AI-assisted threats; token economics; governance; standards; and regulation.

The scope is intentionally broad but not unbounded. Every proposed addition must be classified, linked to prerequisites, and justified by its relevance to understanding the ecosystem.

## 4. Non-negotiable owner constraints

1. Work exclusively in `sinamoosazadeh/crypto-blockchain-encyclopedia`.
2. Do not inspect, search, read, compare, clone, or modify any other repository unless the owner explicitly authorizes that exact action.
3. Keep the project recoverable after complete loss of chat history.
4. Store decisions, status, next actions, source provenance, and review state in Git.
5. Do not claim completion without passing documented acceptance criteria.
6. Do not silently omit requested scope; record exclusions and reasons.
7. Do not fabricate facts, sources, citations, test results, implementation status, or metrics.
8. Protect secrets and personal data. The repository is not a wallet backup or credential vault.

## 5. Research quality principles

- Accuracy before breadth; breadth before decorative presentation.
- Explain from prerequisites to advanced mechanisms.
- Separate terminology, architecture, mechanism, implementation, economics, governance, and security.
- Prefer primary sources and immutable versions.
- Present competing designs fairly and explain trade-offs.
- Record historical context without confusing it with current operation.
- Make every important conclusion traceable.
- State what is not known and what has not been tested.
- Keep Persian explanations clear while preserving canonical English technical vocabulary.

## 6. Deliverables

The target deliverables are:
- Multi-volume Markdown encyclopedia.
- Master taxonomy and dependency graph.
- Bilingual glossary.
- Standards and protocol atlas.
- Comparative architecture matrices.
- Security threat-model catalogue.
- Case studies and incident analyses.
- Diagrams in editable Mermaid plus renderable SVG/PNG when useful.
- Research source registry, claim registry, and version log.
- Automated structural validation and repeatable QA.
- Optional static documentation website generated from committed source.

## 7. Out of scope unless separately approved

- Custody or storage of real private keys, seeds, credentials, or exchange API keys.
- Financial recommendations or investment-performance claims.
- Legal advice for a specific person or case.
- Exploit instructions that facilitate theft, unauthorized access, or evasion.
- Republishing copyrighted books or paid research in full.
- Claims of exhaustive coverage of all extant tokens, chains, or legal systems without a defined dataset and time boundary.

## 8. Definition of project success

The project can be called a completed release only when:
- Scope and version date are explicit.
- Planned topics are mapped to files and statuses.
- Critical claims have traceable sources.
- Technical and historical distinctions are correct.
- The glossary and cross-links are coherent.
- Chapter reviews and release QA are recorded.
- Known gaps and unverified areas are visible.
- A new session can recover and continue without prior chat context.
