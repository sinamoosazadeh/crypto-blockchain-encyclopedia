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


---

## M2 foundation claims — Money, payment and settlement

### CLM-MONEY-0001
- **Claim:** Introductory economic accounts commonly present three core functions of money (medium of exchange, unit of account and store of value), while the IMF Monetary and Financial Statistics Manual also explicitly identifies standard of deferred payment as a basic function.
- **Type:** conceptual / source-backed
- **Scope:** General monetary theory and IMF statistical/manual framing; not a claim that all textbooks use an identical taxonomy.
- **Status:** supported
- **Sources:** SRC-MONEY-0005
- **Last checked:** 2026-12-06
- **Limitations:** The three-function and four-function presentations are alternative educational classifications; the additional function should not be treated as a disagreement about observed monetary systems.
- **Related topics:** A01.001, A01.005

### CLM-MONEY-0002
- **Claim:** A commercial-bank deposit is a liability/claim of the customer against the commercial bank, while central-bank reserves are liabilities of the central bank held by eligible institutions; the two are not the same account or settlement asset.
- **Type:** conceptual / institutional fact
- **Scope:** General two-tier banking architecture; exact account access and legal forms depend on jurisdiction.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0005, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** Do not imply that every country's monetary aggregates or access rules are identical.
- **Related topics:** A01.002, A01.003, A01.005, A02.003

### CLM-MONEY-0003
- **Claim:** The ECB describes T2 as a Eurosystem-owned and operated real-time gross settlement system used for euro payments between central banks and commercial banks, with settlement effected by debiting one bank's central-bank account and crediting the other's.
- **Type:** implemented system behavior / official description
- **Scope:** Eurosystem T2 system, as described in the ECB page published 2025-07-24 and accessed 2026-12-06.
- **Status:** supported
- **Sources:** SRC-MONEY-0007
- **Last checked:** 2026-12-06
- **Limitations:** This claim concerns T2 and must not be generalized to all payment systems or all retail payment flows.
- **Related topics:** A02.002, A02.003, A02.005

### CLM-MONEY-0004
- **Claim:** PFMI Principle 9 states that an FMI should conduct money settlements in central-bank money where practical and available; if commercial-bank money is used, credit and liquidity risks must be minimized and controlled.
- **Type:** normative standard
- **Scope:** Financial Market Infrastructures within the scope of PFMI.
- **Status:** supported
- **Sources:** SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** PFMI is not a universal payment law and does not directly define blockchain consensus finality.
- **Related topics:** A01.005, A02.003, A02.005

### CLM-MONEY-0005
- **Claim:** In payment-system terminology, clearing and settlement are distinguishable functions: clearing includes the processes that establish, check or calculate payment obligations, while settlement is the discharge of an obligation according to the underlying arrangements.
- **Type:** conceptual / standards terminology
- **Scope:** CPMI terminology for payment, clearing, settlement and related arrangements.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** Actual system architectures can combine stages or use different process names; the chapter must specify the system context.
- **Related topics:** A02.002, A02.003

### CLM-MONEY-0006
- **Claim:** Netting reduces multiple gross obligations to net positions, but the calculation of a net position is not itself the final transfer of the settlement asset.
- **Type:** conceptual / arithmetic illustration
- **Scope:** General bilateral or multilateral netting model.
- **Status:** supported
- **Sources:** SRC-MONEY-0001, SRC-MONEY-0006
- **Last checked:** 2026-12-06
- **Limitations:** The example in the chapter is a simplified arithmetic illustration and does not specify a real clearing house's default-management rules.
- **Related topics:** A02.003, A02.005

### CLM-MONEY-0007
- **Claim:** Correspondent banks provide local account and payment services to banks located abroad; a single cross-border payment can require multiple intermediary correspondent relationships and account updates.
- **Type:** observed institutional architecture
- **Scope:** Correspondent banking as described by CPMI/BIS; actual routing depends on corridor, banks and payment arrangement.
- **Status:** supported
- **Sources:** SRC-MONEY-0010, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** Do not imply that every cross-border payment uses correspondent banking; linked payment systems and other arrangements also exist.
- **Related topics:** A02.004, A02.006

### CLM-MONEY-0008
- **Claim:** ISO 20022 is a financial messaging standard that structures data exchanged among financial institutions and payment infrastructures; it is not itself a settlement asset, consensus protocol or payment system.
- **Type:** standard classification
- **Scope:** ISO 20022 use in financial messaging and cross-border payments.
- **Status:** supported
- **Sources:** SRC-MONEY-0012, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** The benefits of adoption depend on harmonized data requirements and implementation; use of a common message standard alone does not guarantee faster settlement.
- **Related topics:** A02.001, A02.004, A02.006

### CLM-MONEY-0009
- **Claim:** The G20/CPMI cross-border payments programme identifies payment-system interoperability and access, cross-border data/message standards, and legal/regulatory/supervisory frameworks as important work areas.
- **Type:** official programme statement
- **Scope:** CPMI cross-border payments programme as recorded on the source page accessed 2026-12-06.
- **Status:** supported
- **Sources:** SRC-MONEY-0009, SRC-MONEY-0011
- **Last checked:** 2026-12-06
- **Limitations:** A programme's goals and published progress are not proof that all end-user cost/speed/access targets have been achieved.
- **Related topics:** A02.004, A02.006, K02.002


### CLM-MONEY-0010
- **Claim:** IMF's monetary and financial statistics framework distinguishes monetary base/reserve money, broad money, liquidity, credit and debt; the exact boundaries of monetary aggregates depend on the statistical framework and national compilation.
- **Type:** statistical framework
- **Scope:** IMF monetary and financial statistics guidance.
- **Status:** supported
- **Sources:** SRC-MONEY-0005
- **Last checked:** 2026-12-06
- **Limitations:** Do not transfer a country's M1/M2 definitions to another country without checking the national methodology.
- **Related topics:** A01.003, A01.004

### CLM-MONEY-0011
- **Claim:** The ECB describes Eurosystem open-market operations as tools for signaling the policy stance, managing banking-system liquidity and steering short-term interest rates.
- **Type:** institutional policy description
- **Scope:** Eurosystem operational framework as described by ECB at access date.
- **Status:** supported
- **Sources:** SRC-MONEY-0015, SRC-MONEY-0014
- **Last checked:** 2026-12-06
- **Limitations:** Other central banks may use different operating frameworks and instruments.
- **Related topics:** A01.004, A05.006

### CLM-MONEY-0012
- **Claim:** In foreign-exchange settlement, principal risk can arise when one party's currency payment becomes final before the counterparty's corresponding currency payment is received.
- **Type:** financial risk definition
- **Scope:** Deliverable FX transactions with two settlement payment flows.
- **Status:** supported
- **Sources:** SRC-MONEY-0016, SRC-MONEY-0017
- **Last checked:** 2026-12-06
- **Limitations:** Risk exposure depends on the settlement arrangement, unilateral cancellation deadlines, product, currency and counterparty.
- **Related topics:** A02.005, A02.006

### CLM-MONEY-0013
- **Claim:** A PvP arrangement conditions final transfer in one currency on final transfer in the other currency, reducing the principal risk of asymmetric FX settlement; it does not eliminate all liquidity or replacement-cost risk.
- **Type:** settlement mechanism
- **Scope:** PvP arrangements as described in BIS FX settlement guidance.
- **Status:** supported
- **Sources:** SRC-MONEY-0016, SRC-MONEY-0017
- **Last checked:** 2026-12-06
- **Limitations:** PvP does not guarantee that settlement conditions will be met or that a participant receives needed liquidity at the required time.
- **Related topics:** A02.005, A02.006

### CLM-MONEY-0014
- **Claim:** ISO 20022 standardizes structured financial messaging data; its adoption alone does not determine the settlement asset, create payment finality or guarantee that payment outcomes become faster.
- **Type:** standard classification
- **Scope:** ISO 20022 use in financial messaging and cross-border payments.
- **Status:** supported
- **Sources:** SRC-MONEY-0012, SRC-MONEY-0009
- **Last checked:** 2026-12-06
- **Limitations:** Benefits depend on harmonized data requirements and implementation across participants and infrastructures.
- **Related topics:** A02.001, A02.004, A02.006


### CLM-MONEY-0015
- **Claim:** In the Bank of England's explanatory account of modern banking, commercial-bank lending can create a matching deposit at the time the loan is made; deposit creation is constrained by profitability, solvency, prudential regulation, borrower demand and the monetary-policy environment.
- **Type:** institutional economic explanation
- **Scope:** Modern commercial banking as explained by the Bank of England in its 2014 Quarterly Bulletin article; national operating frameworks differ.
- **Status:** supported
- **Sources:** SRC-MONEY-0018
- **Last checked:** 2026-12-06
- **Limitations:** This is not a claim that banks can create unlimited money or that every loan in every institutional structure creates deposits in the same way.
- **Related topics:** A01.003, A01.005, A01.006
