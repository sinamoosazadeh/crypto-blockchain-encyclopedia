# Architecture and Research Decision Log

Decisions are immutable historical records. A superseding decision should be added with a link to the earlier entry; do not erase history.

## DEC-0001 — Repository isolation
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** The only authorized repository for this project is `sinamoosazadeh/crypto-blockchain-encyclopedia`.
- **Rationale:** The owner explicitly prohibited inspection of other repositories.
- **Consequence:** Do not enumerate or search other repositories. All project state and deliverables go into this repository unless the owner explicitly authorizes another destination.

## DEC-0002 — Repository as durable source of truth
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Project state, next action, decisions, sources, coverage and QA results must be committed to Git.
- **Rationale:** The project must survive complete loss of any chat session.
- **Consequence:** Chat-only progress is not a durable checkpoint.

## DEC-0003 — Persian-first, canonical English terminology
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Explanatory prose is written in Persian; canonical English terminology, identifiers and standard names are retained.
- **Rationale:** Preserve accessibility without sacrificing technical precision.
- **Consequence:** Glossary and first-use terminology rules are mandatory.

## DEC-0004 — Evidence-led, version-aware research
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Material claims require traceable evidence; standards and implementation status must be distinguished.
- **Rationale:** Avoid stale, misleading or unsupported technical statements.
- **Consequence:** Source/claim provenance and access dates are maintained.

## DEC-0005 — Taxonomy before large-scale drafting
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Complete the dependency-aware topic taxonomy before producing large volumes of long-form chapters.
- **Rationale:** Prevent prerequisite gaps, duplication and structural omissions.
- **Consequence:** M1 is the next research milestone after M0.

## DEC-0006 — No unbounded volume target
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Do not use gigabytes, word count or file count as quality targets.
- **Rationale:** Quality derives from coverage, evidence, depth, clarity and review.
- **Consequence:** Large binary assets are separated from text; duplicated or filler content is rejected.

## DEC-0007 — Explicit maturity states
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Proposal, Draft, Specification, Implementation, Activation, Deployment and Adoption must be distinguished.
- **Rationale:** The same label is often incorrectly used for different maturity states.
- **Consequence:** Every evolving standard or protocol status is dated and source-backed.

## DEC-0008 — Add general computing, economic and research foundations
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Extend the taxonomy with A05, L01, L02, L03 and M01 to cover recurring prerequisites not adequately represented in the initial 230-topic draft.
- **Rationale:** Blockchain research depends on computer science, operating systems, databases, software engineering, security engineering, economics and research-method literacy in addition to mathematics and cryptography.
- **Consequence:** The catalogue and coverage matrix now contain 261 topic units across 40 parent/domain groups.

## DEC-0009 — Label dependency relationships as an initial pedagogical model
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Store topic-level prerequisite edges with dependency type, necessity and rationale, while clearly marking the current model as initial and pending subject-matter verification.
- **Rationale:** A structurally acyclic graph is useful for learning design but does not prove that each edge is pedagogically optimal or protocol-mandatory.
- **Consequence:** Dependency audit results must separate structural validation from expert review.

## DEC-0010 — Separate generic signature abstraction, signature families and KEM
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Model digital signatures, specific signature families (ECDSA/Schnorr/EdDSA) and key-encapsulation mechanisms as distinct topic units.
- **Rationale:** These interfaces and security purposes are different. A KEM establishes shared secret material; it is not a transaction signature.
- **Consequence:** The catalogue includes B05.003, B05.009 and B05.010; PQC analysis must not conflate ML-KEM with ML-DSA/SLH-DSA.

## DEC-0011 — Avoid universal ECDH/ZK/TLS assumptions in interoperability and L2 models
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Treat ECDH, ZK proof systems and TLS as mechanism-specific rather than universal prerequisites for generic atomic swaps, bridges, light-client bridges, optimistic rollups or oracle designs.
- **Rationale:** Different protocol families use different trust models, proofs and messaging stacks.
- **Consequence:** Dependencies are typed by the actual mechanism; chapter-level designs must state their concrete trust assumptions.

## DEC-0012 — M1 closure is architecture baseline, not research completion
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Close M1 as an initial dependency-aware architecture baseline and begin M2 source-backed chapter research.
- **Rationale:** The structure is adequate to begin writing while remaining explicitly revisable as chapter research discovers missing prerequisites.
- **Consequence:** No topic is considered researched merely because it is present in the taxonomy.

## DEC-0013 — Preserve money/payment chapter as DRAFTED until independent review
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** M2-FOUND-01 is marked DRAFTED after source-reference and structural QA, but not SOURCE_REVIEWED, AUDITED or COMPLETE.
- **Rationale:** Structural integrity and registry traceability do not substitute for independent economic, legal and technical review.
- **Consequence:** Revisit the chapter during M2 integration and record review evidence before changing status.

## DEC-0014 — Use source and claim registries as separate provenance layers
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** The Source Register records documents and their provenance; the Claims Register records individual factual/analytical statements supported by one or more source IDs.
- **Rationale:** A bibliography alone does not demonstrate which source supports which claim.
- **Consequence:** Each foundation chapter must cite source IDs and register material claims separately.

## DEC-0018 — Separate conceptual math from implementation-specific behavior
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Computer-science chapters explain general concepts and explicitly qualify platform/language/database-specific behavior.
- **Rationale:** Serialization, integer overflow, concurrency and persistence semantics differ among languages, runtimes, operating systems and implementations.
- **Consequence:** Claims about actual clients must be tied to a version/tag/commit; general textbook concepts must not be used as evidence for one implementation.

## DEC-0019 — Coverage matrix is topic-scope evidence, not keyword occurrence
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Mark a topic DRAFTED only when the chapter provides meaningful coverage of its defined scope; a passing mention does not qualify.
- **Rationale:** Prevent inflated completeness metrics.
- **Consequence:** Partial contextual mentions such as A04.008 in the history chapter remain NOT_STARTED until a dedicated early-Bitcoin-history treatment exists.

## DEC-0020 — Toy cryptographic examples are educational and never operational parameters
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Small RSA and elliptic-curve examples may be used to teach arithmetic but must be explicitly labeled insecure and unsuitable for deployment.
- **Rationale:** Small parameter examples aid comprehension but can be dangerously misread as recommended cryptographic settings.
- **Consequence:** Every toy example must state its non-secure status and be checked independently.

## DEC-0021 — Mathematical chapter distinguishes theorem, assumption and security proof
- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision:** Mathematical theorems, computational hardness assumptions, cryptographic constructions and formal security reductions must be described as separate claim types.
- **Rationale:** A theorem about modular arithmetic does not itself prove a cryptographic implementation secure.
- **Consequence:** Claims and chapters must identify which level of reasoning supports each conclusion.
