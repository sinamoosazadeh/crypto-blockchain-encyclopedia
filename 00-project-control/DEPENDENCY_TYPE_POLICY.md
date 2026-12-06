# Dependency Type Policy

A dependency edge means that a learner should encounter one topic before another to understand the latter reliably. It does not necessarily mean that the target protocol technically depends on the prerequisite at runtime.

## Types

- `MATHEMATICAL`: algebra, number theory, probability or formal mathematical concepts.
- `CRYPTOGRAPHIC`: cryptographic primitive, construction or security assumption.
- `NETWORK_PROTOCOL`: networking, communication, replication or distributed-systems behavior.
- `CONSENSUS_STATE`: ledger, transaction, validation, execution, consensus or settlement behavior.
- `IMPLEMENTATION`: computer science, data structures, programming, OS, storage or implementation knowledge.
- `HISTORICAL_CONTEXT`: chronological or historical concepts that explain origin and motivation.
- `ECONOMIC`: monetary, market, incentive, game-theoretic or mechanism-design concepts.
- `CONCEPTUAL`: a neighboring definition or general model that must be understood first.
- `OPTIONAL_CONTEXT`: useful background that improves interpretation but is not required for core comprehension.

## Necessity

- `REQUIRED`: without this prerequisite, the target's central mechanism or definition is likely to be materially misunderstood.
- `RECOMMENDED`: improves historical, comparative or contextual understanding but is not strictly necessary for the core mechanism.

## Edge direction

In `TOPIC_DEPENDENCIES.csv`, `topic_id` is the target topic and `prerequisite_topic_id` is the prior topic. An edge is logically read:

`prerequisite_topic_id -> topic_id`

The graph must not contain a self-edge. Duplicate pairs are disallowed. A cycle is not automatically to be deleted: determine whether it reflects an actual mutual-learning cluster or an incorrectly modeled dependency. Any retained mutual-learning cluster must be described in DEPENDENCY_AUDIT.md.

## Scope and caution

The dependency graph is a pedagogical model, not a formal proof of protocol necessity. A prerequisite may be external to the catalogue (for example elementary algebra, computer literacy or basic English technical reading). Such prerequisites must be named in the chapter or an external-prerequisite register rather than silently assumed.

All initial edges generated during M1 are models pending topic-author and technical review. A label of `INITIAL_MODEL` is not equivalent to expert validation.
