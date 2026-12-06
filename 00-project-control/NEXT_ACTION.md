# Next Action — M2-FOUND-05

**Milestone:** M2 — Foundations, history and core primitives  
**Work package:** M2-FOUND-05 — Probability, entropy, randomness and key generation  
**Status:** `IN_PROGRESS`

## Objective

Explain the probabilistic and information-theoretic foundations of secure key generation, random-number systems and wallet entropy. Distinguish true randomness, pseudorandomness, entropy estimates, statistical tests and cryptographic unpredictability.

## Primary deliverable

`02-foundations/05_PROBABILITY_ENTROPY_RANDOMNESS_AND_KEY_GENERATION_FA.md`

## Required scope

1. Probability spaces, events, sample spaces, conditional probability, independence and Bayes' theorem.
2. Random variables; discrete and continuous distributions; expectation, variance and standard deviation.
3. Uniform distributions, sampling with and without replacement, rejection sampling and modulo bias.
4. Shannon entropy, min-entropy, conditional entropy and mutual information; explain why these measures are not interchangeable.
5. Entropy per sample and joint entropy; explain independence assumptions.
6. Physical entropy sources: thermal noise, oscillator jitter, electronic noise and other source types; include health tests and failure modes at a conceptual level.
7. Entropy estimation, conditioning functions and approved random-bit generator designs.
8. Deterministic Random Bit Generators (DRBGs), seed material, reseeding, state compromise and backtracking resistance.
9. CSPRNG versus PRNG versus TRNG; distinguish algorithmic unpredictability from statistical appearance.
10. Nonce, salt, IV, counter and seed: different roles and required properties.
11. Key generation lifecycle: source entropy, conditioning, seed expansion, key derivation, storage, backup, rotation and destruction.
12. Wallet seed/mnemonic systems: entropy size, checksum concepts, word mapping and why human-chosen phrases are unsafe compared with generated entropy.
13. Signature nonce failures: reuse, bias and partial leakage in ECDSA/Schnorr; explain mathematically without offering exploit procedures.
14. Worked examples: entropy of a fair bit, biased coin, independent samples, 128/192/256-bit random values, modulo bias, rejection sampling and seed-space size.
15. Threat model: compromised OS RNG, VM snapshots/cloning, weak boot entropy, mobile-device entropy, hardware RNG failure, malicious dependencies and implementation bugs.
16. Separate entropy generation from deterministic key derivation: a KDF does not create entropy absent from its input.

## Evidence requirements

- Use NIST SP 800-90A/B/C and applicable FIPS guidance for DRBGs, entropy sources and constructions.
- Use Shannon's 1948/1949 information-theoretic work for entropy foundations.
- Use BIP-32, BIP-39 and relevant wallet specifications for the Bitcoin wallet context, distinguishing normative status and actual adoption.
- Use RFC 4086 or current IETF guidance for randomness requirements where appropriate.
- Use peer-reviewed work or official postmortems for RNG failures; distinguish documented incidents from hypothetical risks.
- Register every source ID and material claim.
- Record source version, access date and relevant section.

## Required deliverables

- `02-foundations/05_PROBABILITY_ENTROPY_RANDOMNESS_AND_KEY_GENERATION_FA.md`
- `02-foundations/diagrams/ENTROPY_TO_KEY_LIFECYCLE.mmd`
- `02-foundations/diagrams/RANDOM_GENERATOR_ARCHITECTURE.mmd`
- `02-foundations/M2-FOUND-05_QA.md`
- Source and claim register updates.
- Coverage matrix updates for B03.001–B03.006, I01.002 and relevant L03 topics only where actually covered.

## QA requirements

- Independently recalculate entropy examples.
- Check that Shannon entropy and min-entropy are not conflated.
- Verify assumptions of independence and uniformity.
- Test modulo-bias examples with exact counts.
- Distinguish randomness statistical tests from cryptographic security proofs.
- Verify DRBG/entropy-source terminology against NIST.
- Check seed and mnemonic math against BIP specifications.
- Check source IDs, claim IDs, local links, diagram structure and coverage paths.
- Do not mark the chapter COMPLETE without independent mathematical and cryptographic review.

## Following work package

M2-FOUND-06 — Cryptographic goals, threat models and security notions.
