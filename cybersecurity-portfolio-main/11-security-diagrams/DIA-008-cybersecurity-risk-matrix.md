# DIA-008 | Cybersecurity Risk Matrix

## Overview

A generalised cybersecurity risk assessment framework
demonstrating how security risks can be identified,
evaluated, prioritised, treated and monitored.

## Risk Assessment Workflow

```mermaid
flowchart TD
    A[Identify Security Risk] --> B[Identify Affected Assets]
    B --> C[Identify Threats and Vulnerabilities]
    C --> D[Review Existing Security Controls]
    D --> E[Assess Likelihood]
    E --> F[Assess Business Impact]
    F --> G[Calculate Risk Score]
    G --> H{Risk Classification}
    H -->|Low| I[Monitor or Accept with Approval]
    H -->|Medium| J[Plan Risk Mitigation]
    H -->|High| K[Prioritise Risk Treatment]
    H -->|Critical| L[Immediate Escalation]
    L --> K
    K --> M[Implement Authorised Controls]
    J --> M
    M --> N[Assess Residual Risk]
    N --> O{Residual Risk Acceptable?}
    O -->|No| J
    O -->|Yes| P[Document Risk Assessment]
    I --> P
    P --> Q[Continuous Monitoring and Review]

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D,E,F,G,N blue
    class H,J,O yellow
    class K,L,M red
    class I,P,Q green
```

## Risk Scoring Methodology

Risk Score = Likelihood x Impact

Both likelihood and impact are rated on a scale
from 1 to 5.

### Risk Matrix

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 - Almost Certain | 5 | 10 | 15 | 20 | 25 |
| 4 - Likely | 4 | 8 | 12 | 16 | 20 |
| 3 - Possible | 3 | 6 | 9 | 12 | 15 |
| 2 - Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 - Rare | 1 | 2 | 3 | 4 | 5 |

### Risk Classification

| Score | Classification |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

## Illustrative Cybersecurity Risk Register

| Risk | Likelihood | Impact | Score | Classification |
|---|---|---|---|---|
| Credential phishing | 4 | 5 | 20 | Critical |
| Unauthorised software | 3 | 3 | 9 | Medium |
| Account compromise | 4 | 5 | 20 | Critical |
| Weak authentication | 3 | 4 | 12 | High |
| Unpatched endpoints | 4 | 4 | 16 | High |
| Accidental data exposure | 3 | 5 | 15 | High |
| Temporary VPN disruption | 2 | 2 | 4 | Low |

## Risk Treatment Options

- Mitigate: Implement controls to reduce risk.
- Avoid: Discontinue the activity creating the risk.
- Transfer: Allocate certain risk consequences to another party.
- Accept: Formally acknowledge the risk with appropriate approval.

## Potential Security Controls

- Multi-factor authentication
- Endpoint detection and response
- Cybersecurity awareness training
- Access control management
- Security monitoring
- Vulnerability management
- Software installation restrictions
- Incident response procedures
- Security policy reviews

## Skills Demonstrated

- Cybersecurity risk identification
- Risk assessment and prioritisation
- Security control evaluation
- Governance, Risk and Compliance awareness
- Business impact analysis
- Risk treatment planning
- Security documentation

## Disclaimer

This document presents an illustrative cybersecurity
risk assessment methodology for educational and
professional portfolio purposes.

All risk scores, classifications and examples are
hypothetical and do not represent an actual
organisational risk assessment.

Risk thresholds and treatment decisions must be
adapted to organisational requirements, risk appetite
and appropriate management approval.
