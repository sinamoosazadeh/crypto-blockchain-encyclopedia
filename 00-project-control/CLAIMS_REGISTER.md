# Claims Register — Policy and Record Format

Use the claims register for material facts, security assertions, disputed interpretations and time-sensitive statements.

## Claim record template

```yaml
claim_id: CLM-BTC-0001
claim: "A single concise, falsifiable statement."
claim_type: protocol_rule | implementation_behavior | observed_behavior | historical_fact | empirical_measurement | theoretical_result | economic_analysis | legal_statement | forecast | interpretation
scope: "Network, implementation, version, period, and conditions."
status: supported | qualified | disputed | superseded | unverified
sources:
  - SRC-BTC-0001
last_checked: "YYYY-MM-DD"
confidence_note: "What the evidence supports and does not support."
limitations: "Caveats and counter-evidence."
related_topics:
  - "E01"
```

## Rules

1. Split compound statements into separately testable claims.
2. High-impact security and protocol claims require primary evidence wherever available.
3. Attach version, network and time qualifiers where relevant.
4. Never use confidence language as a substitute for sources.
5. Record counter-evidence and unresolved conflicts.
6. Update status when sources or protocol versions change.
7. Keep forecasts separate from observed facts.
