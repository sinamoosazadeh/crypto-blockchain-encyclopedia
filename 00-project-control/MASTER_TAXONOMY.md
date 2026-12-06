# Master Taxonomy — Version 0.2

This is the top-level classification. Granular child topics and stable IDs are defined in [TOPIC_CATALOGUE.md](../01-architecture/TOPIC_CATALOGUE.md); category boundaries are controlled by [DOMAIN_BOUNDARIES.md](../01-architecture/DOMAIN_BOUNDARIES.md); the high-level dependency view is [DEPENDENCY_MAP.mmd](../01-architecture/DEPENDENCY_MAP.mmd). This map is not a claim that the topics have been researched. M1 continues with topic-level prerequisite edges and chapter-level acceptance criteria.

## A. Money, value, and payment foundations
- A01 Money: functions, forms, monetary aggregates, commodity money, fiat, credit
- A02 Payment systems: cash, cards, bank transfers, clearing, settlement
- A03 Digital money: electronic money, stored value, virtual currency, CBDC
- A04 Economic primitives: scarcity, issuance, inflation, incentives, monetary policy
- A05 History: cryptography, cypherpunks, e-cash, DigiCash, Hashcash, b-money, Bit Gold, Bitcoin

## B. Mathematics and cryptographic foundations
- B01 Discrete mathematics, sets, functions, relations, graphs
- B02 Number theory, modular arithmetic, finite fields, groups, rings
- B03 Probability, entropy, randomness, pseudorandomness
- B04 Symmetric cryptography: block ciphers, stream ciphers, AEAD, key derivation
- B05 Hash functions, MAC, commitments, Merkle trees
- B06 Public-key cryptography: DH, ECDH, RSA, elliptic curves
- B07 Digital signatures: ECDSA, Schnorr, EdDSA and security properties
- B08 Zero-knowledge proofs, SNARKs, STARKs, MPC, threshold cryptography
- B09 Cryptographic protocol composition and implementation pitfalls

## C. Networks and distributed systems
- C01 OSI/TCP-IP, routing, DNS, TLS, time and network identity
- C02 Peer-to-peer overlays, gossip, discovery, relaying
- C03 Replication, consistency, ordering and synchronization
- C04 Byzantine faults, crash faults, adversary models
- C05 Distributed state machines and event ordering
- C06 Data availability, storage, archival and pruning
- C07 Distributed systems performance and failure recovery

## D. Blockchain and ledger architecture
- D01 Ledger models: account-based, UTXO, object-based, DAG and hybrids
- D02 Blocks, transactions, state roots, Merkle structures
- D03 Mempool, transaction propagation, fee markets
- D04 Execution environments and state transitions
- D05 Consensus families: PoW, PoS, BFT variants and hybrids
- D06 Fork choice, finality, reorgs, checkpoints
- D07 Nodes, clients, validators, sequencers and archival roles
- D08 Governance, protocol upgrades and social coordination
- D09 Layer taxonomy and modular architecture

## E. Bitcoin system
- E01 Origins, Whitepaper, design goals and historical development
- E02 P2P network, node roles, validation and synchronization
- E03 Transactions, inputs, outputs, UTXO and fee calculation
- E04 Script, script validation, timelocks and spending conditions
- E05 Blocks, chain selection, difficulty adjustment and issuance
- E06 Mining hardware, pools, Stratum, energy, incentives and attacks
- E07 BIP process, soft forks, hard forks and activation
- E08 SegWit, witness serialization, weight and malleability
- E09 Schnorr, Taproot, Tapscript and script trees
- E10 Lightning channels, HTLC/PTLC, routing and channel liquidity
- E11 Wallets, descriptors, PSBT, backup and custody

## F. Smart-contract and application platforms
- F01 Account/state models and transaction lifecycle
- F02 Virtual machines, bytecode, execution and gas
- F03 Smart-contract languages, compilers and toolchains
- F04 Contract standards and token interfaces
- F05 Oracles, off-chain computation and external data
- F06 Application protocols and composability
- F07 Contract verification, formal methods and testing

## G. Assets, markets, and protocol economics
- G01 Native coins, tokens, tokenization and asset representation
- G02 Fungible/non-fungible/multi-token standards
- G03 Stablecoins and collateralized assets
- G04 Token issuance, supply schedules, vesting and burns
- G05 Exchanges, brokers, custodians, market structure
- G06 Order books, AMMs, liquidity, slippage and MEV
- G07 DeFi: lending, borrowing, staking, yield, liquidation
- G08 Incentives, security budgets, fee markets and game theory

## H. Scaling and interoperability
- H01 Payment/state channels
- H02 Sidechains and federation/peg models
- H03 Rollups: optimistic, validity/ZK and fraud/proof systems
- H04 Data availability layers and modular design
- H05 Bridges: lock/mint, burn/mint, liquidity, light-client verification
- H06 Cross-chain messaging and interoperability
- H07 Atomic swaps, HTLCs and trust-minimized exchange
- H08 Cross-layer deposits, withdrawals, exits and settlement
- H09 Sequencers, shared sequencing and interoperability assumptions

## I. Wallets, identity, privacy, and custody
- I01 Key lifecycle, entropy, derivation paths and address generation
- I02 HD wallets, mnemonic schemes, descriptors and script policies
- I03 Hot, warm, cold, hardware and air-gapped signing
- I04 Multisig, MPC, threshold signatures and HSM
- I05 Custody models, recovery, inheritance and operational controls
- I06 Privacy, pseudonymity, address reuse and metadata leakage
- I07 Coin selection, CoinJoin, stealth/address privacy and chain analysis
- I08 Identity, attestations and credentials

## J. Security, quantum, and AI
- J01 Threat modeling and security engineering
- J02 Cryptographic attacks and implementation vulnerabilities
- J03 Network, consensus, mining and economic attacks
- J04 Wallet, custody and supply-chain attacks
- J05 Smart-contract, bridge and oracle exploits
- J06 Incident response, postmortems and vulnerability disclosure
- J07 Quantum computing: physical qubits, logical qubits, error correction
- J08 Shor/Grover implications and resource estimates
- J09 Post-quantum KEMs/signatures and hybrid migration
- J10 AI-assisted attack/defense, automation and limits
- J11 Crypto-agility, migration governance and long-term archival risks

## K. Governance, regulation, and evidence
- K01 Protocol governance and BIP/EIP/RFC processes
- K02 Standards bodies and formal standardization
- K03 Regulatory frameworks and jurisdiction-specific analysis
- K04 Compliance vocabulary: KYC, AML, sanctions and travel rule
- K05 Research ethics, reproducibility, source quality and claim provenance

## L. General computer science and systems foundations
- L01 Programming, data structures, algorithms, serialization and software engineering
- L02 Computer architecture, operating systems, databases, virtualization and infrastructure
- L03 Security engineering, threat modeling, key management and vulnerability lifecycle

## M. Research methods and empirical reasoning
- M01 Scientific method, statistics, experimental design, reproducibility, systematic review and uncertainty analysis

## A05. Economic foundations
- A05 Supply/demand, incentives, game theory, mechanism design, auctions, externalities and economic modeling

## Cross-cutting dimensions

Every topic must consider, where applicable:
- Conceptual definition and neighboring terms
- Historical development and version timeline
- Data structures and message formats
- State machine and protocol lifecycle
- Cryptographic primitives and assumptions
- Trust boundaries and threat model
- Economics, incentives and fee flows
- Governance and upgrade process
- Implementation and interoperability
- Performance, scalability and failure modes
- Privacy and metadata
- Current status, adoption, and unresolved questions
