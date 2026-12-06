# Next Action — M2-FOUND-04

**Milestone:** M2 — Foundations, history and core primitives  
**Work package:** M2-FOUND-04 — Mathematics, discrete structures, number theory and algebra for cryptography  
**Status:** `IN_PROGRESS`

## Objective

Provide the mathematical foundation needed to understand cryptographic algorithms, finite groups, discrete logarithms, modular arithmetic, elliptic curves and later quantum-security analysis. The chapter must be understandable without assuming advanced mathematics and must show each important derivation step.

## Primary deliverable

`02-foundations/04_MATHEMATICS_NUMBER_THEORY_AND_ALGEBRA_FA.md`

## Required scope

1. Set theory, subsets, Cartesian products, relations, equivalence relations/classes and functions (injective, surjective, bijective).
2. Propositional logic, predicates, quantifiers and basic mathematical notation.
3. Proof methods: direct proof, contrapositive, contradiction, induction, invariants and counterexamples.
4. Counting, permutations/combinations, pigeonhole principle and basic combinatorial reasoning.
5. Integers, divisibility, prime numbers, factorization, gcd and the Euclidean algorithm.
6. Modular arithmetic: residues, congruences, addition/multiplication, exponentiation, inverses and solving modular equations.
7. Extended Euclidean algorithm and a fully worked modular inverse.
8. Fermat's little theorem and Euler's theorem with exact conditions and examples; distinguish theorem statements from cryptographic security assumptions.
9. Euler's totient function and the mathematical basis of RSA key construction; do not imply factorization hardness is a proof of RSA security in every scheme.
10. Groups, operation closure, identity, inverse, associativity, cyclic groups, generators and order.
11. Rings, fields and finite fields; distinguish arithmetic modulo a prime from arithmetic modulo a composite.
12. Binary fields and the intuition behind GF(2^m), with polynomial representation at an introductory but exact level.
13. Vectors, matrices, linear transformations and complex numbers as prerequisites for selected cryptographic/quantum topics.
14. Elliptic-curve group intuition: curve equation, point-at-infinity identity, point addition/doubling, scalar multiplication and discrete logarithm.
15. Worked connections: RSA, finite-field Diffie–Hellman, elliptic-curve Diffie–Hellman and signature verification concepts.
16. Common misconceptions: modulo vs remainder in programming languages, prime vs coprime, field vs ring, point multiplication vs coordinate multiplication, and theorem vs hardness assumption.

## Evidence requirements

- Prefer university mathematics materials, algebra/number-theory textbooks and original/standard cryptography documents.
- For finite-field and elliptic-curve definitions, use standards such as NIST FIPS and SEC 1/SEC 2 where applicable.
- For RSA, DH and elliptic-curve examples, cite the algorithm standards or original documents already indexed in the Source Register.
- Record exact assumptions and domains for every theorem.
- All numerical examples must be independently recalculated.

## Required deliverables

- `02-foundations/04_MATHEMATICS_NUMBER_THEORY_AND_ALGEBRA_FA.md`
- `02-foundations/diagrams/MODULAR_ARITHMETIC_AND_GROUPS.mmd`
- `02-foundations/diagrams/ELLIPTIC_CURVE_GROUP_OPERATION.mmd`
- `02-foundations/M2-FOUND-04_QA.md`
- Source and claim registry updates.
- Coverage matrix updates for the relevant B01/B02 topic IDs.

## QA requirements

- Recalculate every modular arithmetic and inverse example.
- Verify Euclidean/extended Euclidean algorithm outputs.
- Check theorem hypotheses and edge cases.
- Verify field/group axioms for each worked example.
- Validate scalar-multiplication examples on a small curve by direct point addition.
- Verify diagrams, internal links, source IDs, claim IDs and coverage paths.
- Do not mark topics COMPLETE without independent mathematical/cryptographic review.

## Following work package

M2-FOUND-05 — Probability, entropy, randomness and key generation.
