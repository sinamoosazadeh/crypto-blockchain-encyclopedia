# Domain Boundaries and Category-Error Guardrails

This document prevents common classification errors throughout the encyclopedia. The boundaries below are analytical distinctions; real protocols may combine layers or use terminology differently. Every use must be contextualized.

## 1. Blockchain, protocol, network and cryptocurrency

- **Blockchain:** A data structure or ledger architecture in which blocks are linked cryptographically and ordered under a rule set. It does not, by itself, specify a complete currency, network or governance model.
- **Distributed ledger technology (DLT):** A broader category of replicated or shared ledgers; not every DLT is a blockchain.
- **Protocol:** The rules and message/state-transition definitions followed by participants. A protocol may have networking, data, consensus, execution, application and governance components.
- **Network:** The deployed participant and communication environment running one or more protocol implementations.
- **Cryptocurrency/crypto-asset:** A broad and context-dependent asset category. A native coin, issued token, stablecoin claim and wrapped asset are not interchangeable.
- **Client/node software:** An implementation that follows some protocol rules. Software is not the protocol itself.

## 2. Consensus, validation, fork choice and mining

- **Validation:** Checking whether transactions, blocks or state transitions satisfy the applicable rules.
- **Consensus:** A mechanism/process by which distributed participants agree on an ordered history or state under a fault/adversary model.
- **Fork choice:** A rule for selecting among competing valid histories.
- **Finality:** The protocol's guarantee or probability that a confirmed history will not be reversed, under stated assumptions.
- **Mining:** In Proof of Work systems, searching for a block header satisfying a target and participating in block production. Mining is not synonymous with all consensus.
- **Staking/validation:** Participation in a Proof of Stake or related protocol. It is not simply another name for mining.

## 3. Bitcoin protocol layers

For Bitcoin, distinguish at least:
- P2P communication and relay.
- Transaction and block serialization.
- Consensus validation and chain selection.
- Script and spending conditions.
- Wallet/key management and signing.
- Application/payment protocols.
- External services and custodial infrastructure.

SegWit and Taproot modify Bitcoin consensus/transaction/script behavior through deployed soft-fork rules; they do not create separate blockchains or parallel mainnets. Schnorr is a signature scheme used by Taproot. Lightning is a distinct payment-channel protocol that uses Bitcoin transactions for on-chain funding and settlement.

## 4. Layer terminology is not universal

"Layer 0", "Layer 1", "Layer 2" and "Layer 3" are useful shorthand but have different meanings across ecosystems and marketing materials. Do not classify a system by label alone. Record:
- What state it maintains.
- Who validates it.
- Where data is available.
- What security it inherits, if any.
- Where disputes are resolved.
- How withdrawals/exits work.
- Whether users rely on a bridge, sequencer, federation or custodian.

## 5. Sidechain versus rollup versus channel

- **Sidechain:** A separate chain with its own consensus/security assumptions and a bridge/peg relationship to another chain.
- **Rollup:** A system that executes or batches transactions outside the base layer and posts data/proofs or commitments to a base layer, relying on defined verification and data-availability assumptions.
- **Payment/state channel:** Participants transact off-chain using signed state updates and enforceable settlement paths on a base chain.
- **Validium:** A validity-proof design where data availability may be provided outside the base layer, changing the trust model.
These are not synonyms for "fast blockchain".

## 6. Transfer, exchange, swap, atomic swap, bridge and cross-layer

- **Transfer:** Moving an asset or representation between addresses/accounts under one ledger or system.
- **Exchange:** Trading one asset for another through a venue or market mechanism.
- **Swap:** A broad term for exchanging assets through a defined contract or mechanism; it may occur within one chain or across chains.
- **Atomic swap:** A protocol intended to make exchange legs conditional so one party cannot unilaterally complete only its favorable leg, subject to the protocol assumptions and timeout conditions.
- **Bridge:** Infrastructure that communicates across chains and may lock/mint, burn/mint, rely on liquidity, federations, MPC, validators, or light-client proofs.
- **Cross-layer transfer:** Movement between layers of one ecosystem, such as L1-to-L2 deposit or L2-to-L1 withdrawal.
- **Cross-chain transfer:** Movement or representation transfer between distinct chains. It often involves distinct consensus/finality domains and additional trust assumptions.
A bridge is not automatically an atomic swap; a swap is not automatically cross-chain; a wrapped token is not the same asset as the native asset under every legal or technical interpretation.

## 7. Wallet, key store, signer and custody

- **Wallet:** User-facing and/or protocol software that manages addresses, transaction construction and key references. A wallet may not directly store private keys.
- **Key store:** Component that stores encrypted key material or derivation secrets.
- **Signer:** Component that authorizes/signs transactions.
- **Hardware wallet:** A device designed to isolate signing keys or signing operations; security depends on firmware, supply chain, display, transport and user verification.
- **Custody:** The legal, operational and technical arrangement for controlling or safeguarding assets/keys.
- **Self-custody:** User retains control of signing authority; this does not eliminate malware, coercion, backup or operational risks.

## 8. Cryptographic primitives are not interchangeable

- A **hash function** does not encrypt data and has no decryption key.
- **Encryption** provides confidentiality; it does not by itself prove who authorized a transaction.
- A **digital signature** provides verifiable authorization under a public-key scheme; it is not encryption.
- **Key agreement/KEM** establishes shared secret material; it is not a transaction signature.
- **KDF** derives keys from input keying material.
- **MPC/threshold signing** distributes control or computation; it is not a new blockchain consensus mechanism.
- **Zero-knowledge proof** proves a statement under a formal system; it does not automatically hide all metadata or guarantee application privacy.

## 9. AI and quantum computing

- AI improvements may automate discovery, phishing, malware, data analysis or attack planning. They do not automatically solve a mathematically hard cryptographic problem.
- Shor's algorithm threatens specific public-key hardness assumptions if a sufficiently capable fault-tolerant quantum computer exists.
- Grover's algorithm changes generic search complexity and must not be described as the same threat as Shor.
- Post-quantum cryptography means classical algorithms designed to resist known quantum attacks; it is not synonymous with quantum cryptography.
- Quantum key distribution is a separate physical-layer family and is not a drop-in replacement for blockchain signatures.

## 10. Required classification in every chapter

Each chapter must identify the level(s) being discussed: primitive, algorithm, data structure, protocol, implementation, network, application, custody service, economic mechanism or legal arrangement. If a topic spans multiple levels, describe the boundaries and dependencies explicitly.
