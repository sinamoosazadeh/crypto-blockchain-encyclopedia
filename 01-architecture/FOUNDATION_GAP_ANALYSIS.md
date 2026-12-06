# Foundation Gap Analysis — Taxonomy Expansion

**Status:** IN_PROGRESS  
**Purpose:** Identify knowledge required to understand blockchain and cryptographic systems that was absent or underrepresented in the first taxonomy draft.

## 1. Why this analysis exists

The first 230-topic taxonomy included mathematics, cryptography, networking, distributed systems, protocol architecture and economics embedded in blockchain-specific domains. Review showed that this was not enough to teach the subject without hidden assumptions.

A reader may understand neither protocol data structures nor signing implementations without some computer-science foundations. Similarly, a rigorous analysis of mining, fees, staking, MEV and token incentives requires economic reasoning; a credible security or quantum claim requires statistics, measurement and evidence appraisal.

The gaps below have therefore been added before finalizing the prerequisite graph.

## 2. Added domains

### A05 — Economic foundations
Added supply/demand, opportunity cost, elasticity, game theory, equilibrium, mechanism design, principal-agent problems, auction theory, externalities, public goods and economic modeling.

### L01 — Computer science, programming and algorithms
Added binary representation, data structures, programming and type systems, serialization, algorithms/complexity, software engineering/testing, concurrency and synchronization.

### L02 — Computer architecture, operating systems and data systems
Added CPU/memory/storage concepts, processes/threads, databases and ACID, replicated storage, hardware security, virtualization and cloud/infrastructure operations.

### L03 — Security engineering foundations
Added security objectives, asset/actor/trust-boundary modeling, secure development and supply-chain controls, key lifecycle, vulnerability disclosure and incident response lifecycle.

### M01 — Research methods and empirical reasoning
Added scientific method, statistics, experimental design, confounding, reproducible computing, literature review, evidence appraisal, uncertainty and measurement error.

## 3. Implications for the rest of the encyclopedia

These are cross-domain prerequisites:
- Serialization and canonical encoding influence transaction and message format explanations.
- Data structures and graph/tree knowledge support Merkle trees, UTXO sets, transaction graphs and authenticated data structures.
- OS, concurrency and database knowledge support node implementations, mempool behavior, validator/client operation, wallet security and persistence.
- Hardware architecture supports secure elements, HSMs, side channels and quantum-computer resource discussion.
- Economic foundations support issuance, fees, mining incentives, staking, MEV, stablecoin mechanisms, liquidity and security budgets.
- Research methods support interpretation of hash rate, adoption, security incidents, empirical performance and quantum-resource estimates.

## 4. Current limitations

- These new topics have been added to the catalogue and coverage matrix.
- Detailed topic-level edges remain under M1-TAX-02.
- Some prerequisites may be external to the catalogue (for example, elementary literacy in algebra, basic computer usage or general reading of technical English). These will be explicitly labeled rather than silently assumed.
- This expansion is a reasoned architecture update, not proof that no other foundational gaps exist. The taxonomy should remain revisable as chapter research exposes new prerequisites.

## 5. Review criteria

During M1-TAX-02, verify that each advanced topic has the necessary mathematics, computing, protocol, economic and research-method prerequisites. Add a new foundation topic when a recurring prerequisite cannot be explained economically within the dependent chapter without disrupting its structure.
