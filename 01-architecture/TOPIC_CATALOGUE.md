# Topic Catalogue — M1 Draft 0.1

**Purpose:** Convert the high-level taxonomy into stable research units and expose prerequisites before long-form writing begins.

## 1. Stable topic ID convention

- Existing parent IDs such as `A01`, `B05`, and `E09` remain stable domain/cluster identifiers.
- A research unit uses the format `<PARENT>.<NNN>`, for example `B05.001`.
- IDs are permanent. Retitling a topic does not change its ID. A true split/merge is documented in the decision log and crosswalk.
- One ID should represent one research question or a tightly coupled group that cannot be meaningfully separated.
- Topic IDs are independent of folder names, page order, and publication volume.

## 2. Domain A — Money, payment and economic foundations

### A01 Money and monetary systems
- **A01.001** Functions and properties of money: medium of exchange, unit of account, store of value.
- **A01.002** Commodity money, representative money, fiat money and credit money.
- **A01.003** Monetary aggregates, base money, commercial-bank money and deposits.
- **A01.004** Issuance, supply, scarcity, inflation, deflation and monetary policy.
- **A01.005** Credit creation, debt, collateral, settlement asset and finality.
- **A01.006** Seigniorage, monetary incentives and network effects.
- **A01.007** Currency denomination, exchange rates and purchasing power.

### A02 Payment systems and settlement
- **A02.001** Cash, cheques, cards, ACH, wire and instant payment systems.
- **A02.002** Authorization, clearing, settlement and reconciliation.
- **A02.003** Gross versus net settlement; deferred versus real-time settlement.
- **A02.004** Correspondent banking, payment intermediaries and remittance rails.
- **A02.005** Payment finality, reversibility, chargebacks and dispute resolution.
- **A02.006** Cross-border payment costs, liquidity and messaging networks.

### A03 Digital money and monetary representations
- **A03.001** Electronic money, stored value and account balances.
- **A03.002** Virtual currencies, cryptocurrencies and crypto-assets: terminology and legal/economic distinctions.
- **A03.003** Central bank digital currencies and tokenized deposits.
- **A03.004** Bearer-like digital assets versus account-based claims.
- **A03.005** Digital scarcity, double-spending and replay problems.
- **A03.006** Custodial versus self-custodial monetary representations.

## 3. Domain A04 — History of cryptographic money

- **A04.001** Cryptology before public-key cryptography.
- **A04.002** Public-key cryptography and the emergence of digital signatures.
- **A04.003** Cypherpunk movement, privacy technologies and electronic cash.
- **A04.004** Chaumian e-cash and DigiCash.
- **A04.005** Hashcash and proof-of-work precursors.
- **A04.006** b-money and Bit Gold.
- **A04.007** Bitcoin Whitepaper: historical context, design goals and limitations.
- **A04.008** Bitcoin launch, early network, issuance history and major upgrades.
- **A04.009** Altcoin history, smart-contract platforms and modern crypto ecosystem.
- **A04.010** Stablecoin, DeFi, NFT, rollup and modular-blockchain development timeline.

## 4. Domain B — Mathematics and cryptographic foundations

### B01 Discrete mathematics
- **B01.001** Sets, functions, relations, mappings and equivalence classes.
- **B01.002** Logic, predicates, proofs and computational statements.
- **B01.003** Graphs, trees, directed acyclic graphs and graph properties.
- **B01.004** Combinatorics and counting arguments.
- **B01.005** Asymptotic notation, complexity and computational feasibility.
- **B01.006** Arithmetic and elementary algebra: fractions, ratios, exponents, logarithms, equations and functions.
- **B01.007** Vectors, matrices, complex numbers, vector spaces and linear transformations.
- **B01.008** Proof methods, induction, contradiction, invariants and mathematical rigor.
- **B01.009** Calculus, derivatives, optimization and continuous mathematical models.

### B02 Number theory and algebra
- **B02.001** Integers, divisibility, primes and factorization.
- **B02.002** Modular arithmetic, congruences and inverses.
- **B02.003** Groups, cyclic groups, generators and discrete logarithms.
- **B02.004** Rings, fields, finite fields and field arithmetic.
- **B02.005** Elliptic curves, point addition, scalar multiplication and curve parameters.
- **B02.006** Security assumptions: factoring, discrete logarithm and elliptic-curve discrete logarithm.

### B03 Probability, entropy and randomness
- **B03.001** Probability distributions and conditional probability.
- **B03.002** Shannon entropy, min-entropy and entropy estimation.
- **B03.003** Physical entropy sources and entropy conditioning.
- **B03.004** Pseudorandom generators and cryptographically secure randomness.
- **B03.005** Random-number failures, bias, reuse and seed compromise.
- **B03.006** Information theory: entropy, conditional entropy, mutual information and coding concepts.

### B04 Symmetric cryptography and hashing
- **B04.001** Security goals: confidentiality, integrity, authenticity and non-repudiation limits.
- **B04.002** Block ciphers, modes of operation and AEAD.
- **B04.003** Stream ciphers and nonce requirements.
- **B04.004** Cryptographic hash functions and security properties.
- **B04.005** HMAC, KDF, password hashing and domain separation.
- **B04.006** Merkle trees, Merkle proofs and authenticated data structures.
- **B04.007** Commitments, salts, nonces and cryptographic accumulators.

### B05 Public-key cryptography and protocol primitives
- **B05.001** Public/private key pairs and mathematical relationship.
- **B05.002** Key agreement: Diffie–Hellman, ECDH and key confirmation.
- **B05.003** Digital-signature abstraction: signing, verification, unforgeability intuition and public-key authorization.
- **B05.009** Signature-scheme families: ECDSA, Schnorr, EdDSA and comparative design properties.
- **B05.010** Key-encapsulation mechanisms (KEM): interfaces, encapsulation/decapsulation and distinction from key agreement and signatures.
- **B05.004** Signature malleability, deterministic nonces and nonce-reuse failure.
- **B05.005** Threshold signatures, multisignatures and MPC distinctions.
- **B05.006** Zero-knowledge proofs: completeness, soundness and zero knowledge.
- **B05.007** SNARKs, STARKs, polynomial commitments and proof systems.
- **B05.008** Protocol composition, domain separation and implementation pitfalls.

## 5. Domain C — Networks and distributed systems

### C01 Computer networks and P2P
- **C01.001** TCP/IP, UDP, routing, DNS, NAT and network addressing.
- **C01.002** TLS, authenticated channels and transport security.
- **C01.003** Peer discovery, gossip, relaying and peer scoring.
- **C01.004** P2P topology, eclipse exposure and network partitions.
- **C01.005** Message framing, serialization and protocol version negotiation.
- **C01.006** Time, clocks, timestamps and synchronization limits.

### C02 Distributed systems
- **C02.001** Replication, consistency and convergence.
- **C02.002** Fault models: crash, omission, Byzantine and malicious behavior.
- **C02.003** FLP result and limits of deterministic consensus in asynchronous systems.
- **C02.004** Byzantine fault tolerance and quorum assumptions.
- **C02.005** Distributed state machines, ordering and deterministic execution.
- **C02.006** Data availability, archival, pruning and state synchronization.
- **C02.007** Liveness, safety, finality and recovery.

## 6. Domain D — Blockchain and ledger architecture

### D01 Ledger and state models
- **D01.001** Centralized database, replicated ledger and distributed ledger.
- **D01.002** Hash-linked logs, blockchains, DAG ledgers and hybrids.
- **D01.003** UTXO, account-based, object-based and resource-oriented state models.
- **D01.004** Transaction ordering, state transition function and validity.
- **D01.005** Blocks, headers, Merkle roots, state roots and commitments.
- **D01.006** Mempool, transaction propagation and fee markets.
- **D01.007** Full nodes, light clients, archival nodes and indexing services.

### D02 Consensus and chain selection
- **D02.001** Consensus versus validation versus fork-choice.
- **D02.002** Proof of Work and accumulated work.
- **D02.003** Proof of Stake, validators, attestations and slashing.
- **D02.004** BFT families, leader-based and committee-based protocols.
- **D02.005** Finality, probabilistic confirmation and deterministic finality.
- **D02.006** Forks, reorgs, checkpoints and long-range attacks.
- **D02.007** Economic security, bribery, censorship and incentive compatibility.
- **D02.008** Upgrade and activation mechanisms: soft fork, hard fork and client coordination.

### D03 Layered and modular architecture
- **D03.001** Layer terminology and why layer numbering is not universal.
- **D03.002** Base layer, execution layer, consensus layer and data-availability layer.
- **D03.003** Layer 2 definitions, settlement dependency and trust assumptions.
- **D03.004** Sidechains versus rollups versus validiums versus channels.
- **D03.005** Modular versus monolithic design.
- **D03.006** Interoperability and shared-security models.

## 7. Domain E — Bitcoin protocol and operations

### E01 Bitcoin foundations
- **E01.001** Whitepaper system model and design goals.
- **E01.002** Bitcoin Core, node software and validation architecture.
- **E01.003** Mainnet, test environments, Signet and Regtest.
- **E01.004** Bitcoin P2P messages, peer discovery and synchronization.
- **E01.005** Consensus rules, policy rules and relay policy distinction.
- **E01.006** BIP process, deployment mechanisms and upgrade history.

### E02 Bitcoin transactions and UTXO
- **E02.001** Transaction serialization, inputs, outputs and witness.
- **E02.002** UTXO set, outpoints, input selection and change outputs.
- **E02.003** Transaction identifiers, witness identifiers and malleability.
- **E02.004** Fee rate, weight units, virtual size and fee estimation.
- **E02.005** Locktime, sequence, relative timelocks and replaceability.
- **E02.006** PSBT and offline transaction signing workflow.

### E03 Bitcoin Script
- **E03.001** Script execution model, stack and opcodes.
- **E03.002** ScriptPubKey and scriptSig roles.
- **E03.003** P2PK, P2PKH, P2SH, P2WPKH and P2WSH.
- **E03.004** Timelocks, hashlocks and conditional spending.
- **E03.005** Miniscript and policy compilation.
- **E03.006** Script validation and consensus edge cases.

### E04 Mining
- **E04.001** Header hashing, target and difficulty.
- **E04.002** Nonce search, extranonce and mining templates.
- **E04.003** ASIC architecture, energy and operational constraints.
- **E04.004** Mining pools, payout methods and Stratum protocols.
- **E04.005** Difficulty adjustment and hashrate estimation.
- **E04.006** Subsidy, halving, fees and miner revenue.
- **E04.007** 51% attacks, selfish mining, block withholding and censorship.
- **E04.008** Mining centralization and economic/security trade-offs.

### E05 SegWit
- **E05.001** Transaction malleability problem and historical context.
- **E05.002** Witness serialization and txid/wtxid distinction.
- **E05.003** Block weight, virtual size and witness discount.
- **E05.004** P2WPKH and P2WSH spending conditions.
- **E05.005** Nested SegWit and compatibility.
- **E05.006** BIP-141, BIP-143, BIP-144 and activation context.

### E06 Taproot and Schnorr
- **E06.001** Schnorr signature mathematics and BIP-340.
- **E06.002** Taproot output key and key-path spending.
- **E06.003** Script trees, Merkle branches and script-path spending.
- **E06.004** Tapscript and BIP-342.
- **E06.005** BIP-341 validation and sighash design.
- **E06.006** MuSig-style aggregation versus threshold signing distinctions.
- **E06.007** Privacy/efficiency properties and limits.
- **E06.008** Quantum exposure of public keys and output-type distinctions.

### E07 Lightning Network
- **E07.001** Payment channels and layer-2 settlement model.
- **E07.002** Funding transactions, commitment transactions and channel states.
- **E07.003** HTLC, timeout, penalty and revocation mechanisms.
- **E07.004** Routing, onion messages and path selection.
- **E07.005** Channel liquidity, inbound/outbound balance and rebalancing.
- **E07.006** BOLT protocol family and implementation differences.
- **E07.007** Watchtowers, backups, force-close and recovery.
- **E07.008** PTLC, Taproot integration and protocol evolution.
- **E07.009** Custodial versus non-custodial Lightning models.
- **E07.010** Lightning security assumptions and operational failure modes.

## 8. Domain F — Other chains and smart contracts

### F01 Other blockchain families
- **F01.001** Ethereum account/state model and execution architecture.
- **F01.002** EVM, bytecode, gas and transaction lifecycle.
- **F01.003** Solana account model, runtime and parallel execution.
- **F01.004** Cosmos SDK, CometBFT and app-chain design.
- **F01.005** Substrate/Polkadot architecture and parachain concepts.
- **F01.006** Other L1 families and objective comparison criteria.

### F02 Smart contracts
- **F02.001** Contract lifecycle, deployment, execution and upgrade patterns.
- **F02.002** Languages, compilers, ABI and bytecode.
- **F02.003** Storage layout, events, calls and reentrancy surfaces.
- **F02.004** Gas accounting and denial-of-service considerations.
- **F02.005** Formal verification, fuzzing and property-based testing.
- **F02.006** Oracles, external calls and trust assumptions.

## 9. Domain G — Assets, markets and DeFi

### G01 Digital assets and token standards
- **G01.001** Native coin versus issued token versus off-chain claim.
- **G01.002** Fungible tokens and balance/allowance models.
- **G01.003** NFTs, semi-fungible and multi-token standards.
- **G01.004** Stablecoin models: fiat-backed, crypto-collateralized and algorithmic.
- **G01.005** Wrapped assets, tokenized securities and RWA.
- **G01.006** Supply, mint, burn, freeze, pause and upgrade authority.

### G02 Markets and exchange infrastructure
- **G02.001** CEX custody, ledger and matching engine.
- **G02.002** DEX architecture and settlement models.
- **G02.003** Order books, market/limit orders and matching rules.
- **G02.004** AMM curves, liquidity pools and impermanent loss.
- **G02.005** Slippage, spread, depth, liquidity and price impact.
- **G02.006** Market makers, arbitrage and MEV.

### G03 DeFi
- **G03.001** Lending and borrowing protocols.
- **G03.002** Collateral ratios, liquidation and oracle dependencies.
- **G03.003** Staking, liquid staking and restaking.
- **G03.004** Yield strategies, vaults and composability.
- **G03.005** Governance tokens, votes and incentive design.
- **G03.006** DeFi systemic risk and contagion.

## 10. Domain H — Scaling and interoperability

### H01 Scaling
- **H01.001** State/payment channels and settlement.
- **H01.002** Sidechains and peg/federation models.
- **H01.003** Optimistic rollups and fraud proofs.
- **H01.004** ZK/validity rollups and proof verification.
- **H01.005** Validium, plasma-like designs and data availability.
- **H01.006** Sequencers, decentralization and shared sequencing.
- **H01.007** L1/L2 deposits, withdrawals, exits and finality windows.

### H02 Cross-chain operations
- **H02.001** Transfer, exchange and swap: operational definitions.
- **H02.002** Atomic swaps and HTLC-based exchange.
- **H02.003** Bridge architectures: lock/mint, burn/mint, liquidity and native verification.
- **H02.004** Light-client bridges and proof verification.
- **H02.005** MPC/federation/validator bridges and trust assumptions.
- **H02.006** Cross-chain messaging versus asset bridging.
- **H02.007** Replay, message ordering, finality mismatch and bridge exploits.
- **H02.008** Cross-layer transfers within one ecosystem versus cross-chain transfers.

## 11. Domain I — Wallets, custody and privacy

### I01 Wallets and key management
- **I01.001** Wallet software versus key store versus signer versus address.
- **I01.002** Entropy, seed generation and mnemonic backup.
- **I01.003** HD derivation, paths, extended keys and descriptors.
- **I01.004** Address formats, script policies and network prefixes.
- **I01.005** Hot, warm, cold, hardware and air-gapped signing.
- **I01.006** Multisig, threshold signatures and MPC.
- **I01.007** HSM, secure elements and hardware threat models.
- **I01.008** Backup, recovery, inheritance and operational controls.
- **I01.009** Custodial, non-custodial and collaborative custody models.

### I02 Privacy
- **I02.001** Pseudonymity, linkability and address reuse.
- **I02.002** Transaction graph analysis and heuristics.
- **I02.003** Coin selection, CoinJoin and collaborative transactions.
- **I02.004** Network-layer metadata and IP correlation.
- **I02.005** Privacy limitations of L2, bridges and custodial systems.

## 12. Domain J — Security, quantum and AI

### J01 General security
- **J01.001** Threat modeling, assets, actors and trust boundaries.
- **J01.002** Key compromise, phishing, malware and supply-chain risk.
- **J01.003** Consensus, network, mining and economic attacks.
- **J01.004** Smart-contract, oracle, bridge and governance exploits.
- **J01.005** Incident response, disclosure and postmortem analysis.
- **J01.006** Formal verification, audits and assurance limits.

### J02 Quantum and post-quantum
- **J02.001** Qubit models, noise, logical qubits and error correction.
- **J02.002** Shor's algorithm and discrete-log implications.
- **J02.003** Grover's algorithm and symmetric/hash security margins.
- **J02.004** Resource estimation and the meaning of cryptographically relevant quantum computer.
- **J02.005** NIST PQC families: KEM versus signature schemes.
- **J02.006** Hybrid cryptography, crypto-agility and migration planning.
- **J02.007** Bitcoin key exposure by script/output type and lifecycle.
- **J02.008** PQ migration proposals, governance and backwards compatibility.
- **J02.009** Quantum-mechanics foundations: state vectors, superposition, measurement, amplitudes, unitary evolution and entanglement.

### J03 AI and automated security
- **J03.001** AI-assisted vulnerability discovery and code review.
- **J03.002** Limits of AI in cryptanalysis and key recovery.
- **J03.003** Automated phishing, social engineering and wallet compromise.
- **J03.004** AI-assisted defense, monitoring and incident triage.
- **J03.005** Model uncertainty, evaluation and reproducibility.

## 13. Domain K — Governance, standards and regulation

- **K01.001** BIP/EIP/RFC and standardization workflows.
- **K01.002** Protocol governance, client diversity and coordination.
- **K01.003** Upgrade deployment, activation and adoption.
- **K01.004** Open-source governance and maintainer roles.
- **K02.001** KYC, AML, sanctions and travel-rule terminology.
- **K02.002** Custody, exchange, token and payment regulation by jurisdiction.
- **K02.003** Stablecoin, securities, commodities and consumer-protection frameworks.
- **K02.004** Legal uncertainty, effective dates and jurisdictional conflicts.


## 14. Domain A05 — Economic foundations

- **A05.001** Supply, demand, scarcity, opportunity cost and elasticity.
- **A05.002** Game theory, strategic interaction and equilibrium concepts.
- **A05.003** Mechanism design, incentive compatibility and principal-agent problems.
- **A05.004** Auction theory, fee auctions and resource allocation.
- **A05.005** Externalities, network effects, public goods and collective action.
- **A05.006** Economic models, assumptions, sensitivity analysis and simulation.

## 15. Domain L — General computer science and systems foundations

### L01 Computer science, programming and algorithms
- **L01.001** Binary representation, bits/bytes, numeric formats, character encoding and endianness.
- **L01.002** Data structures: arrays, maps, sets, linked structures, trees, heaps and graphs.
- **L01.003** Programming fundamentals, type systems, memory, references and error handling.
- **L01.004** Serialization, canonical encoding, parsing and data interchange formats.
- **L01.005** Algorithms, complexity, asymptotic analysis and practical performance.
- **L01.006** Software engineering, version control, testing, debugging and build/release systems.
- **L01.007** Concurrency, parallelism, race conditions and synchronization primitives.
- **L01.008** Command-line literacy, shell workflows, file systems, package tools and developer tooling.

### L02 Computer architecture, operating systems and data systems
- **L02.001** CPU, instruction execution, memory hierarchy, storage and I/O.
- **L02.002** Operating-system processes, threads, scheduling, virtual memory and permissions.
- **L02.003** Databases, transactions, indexes, ACID and query/storage models.
- **L02.004** Replicated databases, distributed storage and consistency trade-offs.
- **L02.005** Hardware security, secure elements, trusted execution and side-channel concepts.
- **L02.006** Virtualization, sandboxing, interpreters and virtual-machine architecture.
- **L02.007** Server, cloud and infrastructure operations: availability, backup, observability and deployment.
- **L02.008** Digital logic, semiconductor fundamentals, integrated circuits, ASIC architecture and hardware acceleration.

### L03 Security engineering foundations
- **L03.001** Security objectives: confidentiality, integrity, availability, authenticity and authorization.
- **L03.002** Assets, actors, trust boundaries, attack surfaces and threat-model construction.
- **L03.003** Secure development lifecycle, secure coding and software supply-chain controls.
- **L03.004** General key-management lifecycle, access control, rotation, backup and destruction.
- **L03.005** Vulnerability discovery, severity, disclosure, patching and incident response lifecycle.

## 16. Domain M — Research methods and empirical reasoning

- **M01.001** Scientific method, hypothesis formation, falsifiability and operational definitions.
- **M01.002** Descriptive statistics, distributions, sampling and inferential reasoning.
- **M01.003** Experimental design, controls, confounding, bias and causal inference.
- **M01.004** Reproducible computing, data provenance, versioning and research artefacts.
- **M01.005** Literature search, systematic review, peer review and evidence appraisal.
- **M01.006** Uncertainty, measurement error, risk models and sensitivity analysis.
- **M01.007** Technical reading and scholarly communication: specifications, standards, papers, citations and source criticism.

## 17. Cross-cutting analysis tags


Each topic should be tagged as applicable:
- `HISTORY`, `MATH`, `CRYPTO`, `NETWORK`, `DATA_MODEL`, `CONSENSUS`, `EXECUTION`, `PAYMENT`, `CUSTODY`, `ECONOMICS`, `GOVERNANCE`, `PRIVACY`, `SECURITY`, `QUANTUM`, `AI`, `REGULATION`, `IMPLEMENTATION`, `INTEROPERABILITY`.

## 15. M1 completion conditions

- All parent domains have stable IDs and boundaries.
- Child units are atomic enough to be researched and reviewed.
- Prerequisite edges are recorded in DEPENDENCY_MAP.
- ID collisions and orphaned prerequisites are checked.
- Every originally requested topic maps to one or more catalogue IDs.
- The coverage matrix is expanded to child-topic level in a subsequent M1 work package.
