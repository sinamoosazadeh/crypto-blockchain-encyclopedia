# External Prerequisites and Reader Assumptions

**Status:** INITIAL BASELINE — subject to review during chapter development  
**Purpose:** State honestly what the encyclopedia expects from a reader and what it undertakes to teach.

## 1. Design commitment

The encyclopedia is intended to be understandable without prior knowledge of cryptocurrency, Bitcoin, blockchain, programming, cryptographic engineering, financial markets or quantum computing. Those subjects are part of the curriculum, not prerequisites that the reader is expected to know already.

Where a technical track requires deeper mathematics, programming or system knowledge, the prerequisite must be taught in an earlier foundation topic and linked directly.

## 2. Minimal external baseline

| External ID | Baseline | Necessity | How the project handles it |
|---|---|---|---|
| EXT-001 | Ability to read ordinary Persian prose and follow structured explanations | REQUIRED | Primary explanatory language is Persian; chapters define terminology progressively |
| EXT-002 | Elementary numeracy (whole numbers, fractions and reading simple equations) | REQUIRED BASELINE | Refresher and formal treatment in B01.006; notation introduced before advanced use |
| EXT-003 | Ordinary use of a computer or phone, files and a web browser | REQUIRED FOR DIGITAL STUDY | Digital literacy and command-line/developer tooling are introduced in L01.008 |
| EXT-004 | Basic English technical-term recognition | RECOMMENDED | Canonical English terms are retained, defined at first use and indexed in a bilingual glossary; fluent English is not assumed |
| EXT-005 | Internet access to open linked primary sources and current standards | RECOMMENDED FOR SOURCE FOLLOW-UP | Main text should remain readable offline; source links and version metadata are retained |
| EXT-006 | Prior programming experience | NOT REQUIRED FOR CONCEPTUAL TRACK | Programming foundations are taught in L01.003 and tooling in L01.008; code-intensive exercises may require following that track |
| EXT-007 | Prior financial/economic knowledge | NOT REQUIRED | Money/payment and economics foundations are taught in A01–A05 |
| EXT-008 | Prior blockchain, crypto-wallet or exchange knowledge | NOT REQUIRED | These are core subjects of the encyclopedia and are introduced from first principles |
| EXT-009 | Prior advanced mathematics or cryptography knowledge | NOT REQUIRED | Mathematics, probability, information theory and cryptographic primitives are taught in B01–B05 |
| EXT-010 | Prior quantum mechanics or AI expertise | NOT REQUIRED | Quantum foundations and quantum-security concepts are developed in J02; AI security foundations are in J03 |

## 3. Internal foundation mapping

The following internal topics are intended to remove hidden specialist assumptions:

- Arithmetic, algebra, logarithms and functions: B01.006
- Linear algebra, vectors, matrices and complex numbers: B01.007
- Proof methods and mathematical rigor: B01.008
- Calculus and optimization: B01.009
- Probability, entropy and information theory: B03.001–B03.006
- Programming, data structures, serialization and algorithms: L01.001–L01.008
- Computer architecture, operating systems, databases and infrastructure: L02.001–L02.007
- Security engineering and key-management principles: L03.001–L03.005
- Scientific method, statistics, experimental design and source evaluation: M01.001–M01.007
- Economic reasoning and incentives: A01 and A05
- Quantum-mechanics foundations: J02.009

## 4. No silent assumptions in advanced chapters

An advanced chapter must declare:
- Required internal topic IDs.
- Recommended internal topic IDs.
- Any external baseline it uses.
- Whether a code example assumes a particular language or operating environment.
- Whether a mathematical derivation assumes results proved in an earlier chapter.
- Whether a source or tool is necessary to reproduce an experiment.

If a chapter introduces a new prerequisite not currently represented, add it to the catalogue and coverage matrix before marking the chapter complete.

## 5. Open questions

- Whether the curriculum should include a fully optional programming lab track in addition to conceptual chapters.
- Whether elementary physics should be taught as a standalone foundation or only inside the quantum-computing track.
- Whether English source-reading support should include translated abstracts and annotated excerpts, subject to copyright constraints.

These are open design questions, not hidden prerequisites.
