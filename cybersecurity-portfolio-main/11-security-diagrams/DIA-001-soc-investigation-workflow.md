# DIA-001 | SOC Investigation Workflow

## Overview

A generalised workflow demonstrating security alert monitoring, investigation, validation, documentation and escalation.

## Investigation Workflow

```mermaid
flowchart TD
    A[Security Alert Detected] --> B[Review Detection Details]
    B --> C[Analyse Process Tree and Events]
    C --> D[Research and Validate Activity]
    D --> E{Activity Classification}
    E -->|Legitimate| F[Document Findings]
    E -->|Uncertain| G[Further Investigation]
    E -->|Suspicious| H[Escalate to Security Team]
    G --> D
    H --> I[Authorised Security Response]
    I --> J[Document Outcome]
    F --> K[Close When Authorised]
    J --> K

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef orange fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    classDef green fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C,D blue
    class E,G orange
    class H,I red
    class F,J,K green
```

## Skills Demonstrated

- Security alert triage
- Threat investigation
- Process tree analysis
- Security research
- Incident escalation
- Security documentation
- Analytical decision-making

## Relevant Technologies

- CrowdStrike Falcon
- Endpoint Detection and Response (EDR)

## Disclaimer

This is a generalised educational workflow informed by practical cybersecurity experience. It does not represent official employer procedures or disclose confidential organisational information.
