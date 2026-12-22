# DIA-003 | MFA Administration Workflow

## Overview

A generalised identity and access management workflow demonstrating multi-factor authentication troubleshooting, identity verification and authorised administrative actions using Microsoft Entra ID.

## MFA Administration Workflow

```mermaid
flowchart TD
    A[MFA Issue Reported] --> B[Verify User Identity]
    B --> C{Identity Verified?}
    C -->|No| D[Stop and Escalate]
    C -->|Yes| E[Review Authentication Issue]
    E --> F{Identify Issue Type}
    F -->|New or Lost Device| G[Review Registered Authentication Methods]
    F -->|Registration Issue| H[Require MFA Re-registration]
    F -->|Suspicious Activity| I[Escalate Possible Account Compromise]
    G --> J[Remove Obsolete Method When Authorised]
    J --> H
    I --> K[Revoke Sessions When Authorised]
    K --> L[Coordinate Account Recovery]
    L --> H
    H --> M[Guide User Through MFA Setup]
    M --> N[Test Authentication]
    N --> O{Access Restored?}
    O -->|No| P[Further Troubleshooting]
    P --> E
    O -->|Yes| Q[Document Administrative Actions]
    Q --> R[Close Request]

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,E,G,M,N blue
    class C,F,O,P yellow
    class D,H,I,J,K,L red
    class Q,R green
```

## Technologies

- Microsoft Entra ID
- Microsoft Authenticator
- Multi-Factor Authentication (MFA)
- Identity and Access Management (IAM)

## Skills Demonstrated

- Identity verification
- Authentication troubleshooting
- MFA administration
- Authentication method management
- MFA re-registration
- Session revocation
- Security escalation
- Administrative documentation

## Security Considerations

- Verify user identity before modifying authentication methods.
- Perform administrative actions only with appropriate authorisation.
- Never request a user's password or authentication code.
- Escalate suspected account compromise.
- Document administrative changes and outcomes.

## Disclaimer

This diagram represents a generalised MFA administration methodology for professional portfolio and educational purposes. It does not disclose confidential organisational procedures, employee information or production configurations.
