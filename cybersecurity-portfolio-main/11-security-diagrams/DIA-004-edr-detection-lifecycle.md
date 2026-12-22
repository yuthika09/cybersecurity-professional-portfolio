# DIA-004 | EDR Detection Lifecycle

## Overview

A generalised Endpoint Detection and Response (EDR) lifecycle demonstrating how endpoint activity is monitored, detected, investigated, escalated and resolved.

## EDR Detection Lifecycle

```mermaid
flowchart TD
    A[Endpoint Activity] --> B[EDR Sensor Collects Telemetry]
    B --> C[Security Detection Analysis]
    C --> D{Suspicious Activity Detected?}
    D -->|No| E[Continue Monitoring]
    E --> A
    D -->|Yes| F[Generate Security Alert]
    F --> G[Review Detection Severity]
    G --> H[Analyse Process Tree and Events]
    H --> I[Research and Validate Activity]
    I --> J{Investigation Outcome}
    J -->|Legitimate| K[Document Findings]
    J -->|Uncertain| L[Further Investigation]
    L --> I
    J -->|Suspicious| M[Escalate Detection]
    M --> N[Authorised Containment and Remediation]
    N --> O[Validate Response Outcome]
    O --> K
    K --> P[Close Detection When Authorised]
    P --> E

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,F,G,H,I blue
    class D,J,L yellow
    class M,N red
    class E,K,O,P green
```

## Technologies and Concepts

- CrowdStrike Falcon
- Endpoint Detection and Response (EDR)
- Endpoint telemetry
- Behavioural detection
- Process tree analysis
- Security alert triage
- Incident response

## Skills Demonstrated

- Continuous security monitoring
- Detection severity assessment
- Endpoint activity investigation
- Process and event analysis
- Threat validation
- Security documentation
- Incident escalation
- Detection lifecycle management

## Security Considerations

- Detection severity alone does not confirm malicious activity.
- Review available evidence before determining an investigation outcome.
- Escalate suspicious or unresolved activity.
- Perform containment and remediation only with appropriate authorisation.
- Maintain accurate investigation records.

## Disclaimer

This diagram represents a generalised EDR lifecycle for educational and professional portfolio purposes. It does not disclose confidential organisational procedures, detection rules or production security configurations.
