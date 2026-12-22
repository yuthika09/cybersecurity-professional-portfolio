# DIA-002 | Phishing Incident Response

## Overview

A generalised workflow demonstrating the identification,
assessment, escalation and response to suspected
phishing incidents.

## Objective

Illustrate how suspicious emails can be investigated
and how potential account compromise can be addressed
through authorised security response activities.

## Phishing Response Workflow

```mermaid
flowchart TD
    A[Suspicious Email Reported] --> B[Review Email Indicators]
    B --> C[Assess Links and Attachments]
    C --> D{Phishing Suspected?}
    D -->|No| E[Document Findings]
    D -->|Uncertain| F[Further Investigation]
    F --> B
    D -->|Yes| G[Escalate to Security Team]
    G --> H[Identify and Warn Recipients]
    H --> I{Possible Account Compromise?}
    I -->|Yes| J[Authorised Containment and Recovery]
    I -->|No| K[Authorised Preventive Actions]
    J --> L[Document Incident Outcome]
    K --> L
    E --> M[Close When Authorised]
    L --> M

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef orange fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C blue
    class D,F,I orange
    class G,H,J,K red
    class E,L,M green
```

## Phishing Indicators

- Suspicious sender addresses
- Unexpected attachments
- Misleading or suspicious URLs
- Urgent or threatening language
- Requests for credentials
- Unexpected authentication requests

## Key Response Principles

- Avoid interacting with suspicious links or attachments.
- Review available evidence using approved security tools.
- Escalate suspected phishing incidents promptly.
- Identify potentially affected recipients with authorised personnel.
- Communicate appropriate security warnings.
- Prioritise containment when account compromise is suspected.
- Document findings and response outcomes.

## Relevant Technologies

- CrowdStrike Falcon
- Microsoft Entra ID
- Microsoft Authenticator
- Email security platforms, including indirect exposure
  to Mimecast through administrator-provided evidence

## Skills Demonstrated

- Phishing identification
- Threat analysis
- Social engineering awareness
- Incident escalation
- Security communication
- Identity security
- Incident response documentation

## Confidentiality Disclaimer

This independently developed educational workflow
is informed by practical cybersecurity experience.

It does not represent official employer procedures,
actual incident evidence or confidential organisational
information.

Response activities are illustrative and subject to
appropriate authorisation.
