# DIA-006 | Account Compromise Response

## Overview

A generalised incident response workflow demonstrating the identification, investigation, containment and recovery of potentially compromised user accounts.

## Account Compromise Response Workflow

```mermaid
flowchart TD
    A[Suspicious Account Activity Detected] --> B[Review Identity Security Alert]
    B --> C[Review Sign-in Activity and Available Evidence]
    C --> D[Validate User Activity]
    D --> E{Compromise Suspected?}
    E -->|No| F[Document Supporting Evidence]
    E -->|Uncertain| G[Further Investigation]
    G --> C
    E -->|Yes| H[Immediately Escalate to Security Team]
    H --> I[Authorised Account Containment]
    I --> J[Revoke Active Sessions]
    J --> K[Reset Compromised Credentials]
    K --> L[Review Registered Authentication Methods]
    L --> M[Remove Unauthorised Methods]
    M --> N[Require MFA Re-registration if Needed]
    N --> O[Review Potential Account Impact]
    O --> P{Account Secure?}
    P -->|No| Q[Continue Investigation and Remediation]
    Q --> O
    P -->|Yes| R[Authorised Account Recovery]
    R --> S[Monitor for Recurring Suspicious Activity]
    S --> T[Document Incident Outcome]
    T --> U[Close When Authorised]
    F --> U

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D,O blue
    class E,G,P,Q yellow
    class H,I,J,K,L,M,N red
    class F,R,S,T,U green
```

## Potential Indicators of Account Compromise

- Unexpected authentication requests
- Unrecognised sign-in locations
- Suspicious IP addresses
- Unauthorised authentication methods
- Unexpected privilege changes
- Unusual application access
- Reported credential phishing
- Abnormal account behaviour

Individual indicators do not necessarily confirm account compromise. Findings must be evaluated using available evidence and appropriate context.

## Technologies and Concepts

- Microsoft Entra ID
- Active Directory
- Microsoft Authenticator
- CrowdStrike Falcon
- Identity and Access Management
- Multi-Factor Authentication
- Session revocation
- Identity threat detection

## Skills Demonstrated

- Identity security monitoring
- Suspicious account activity investigation
- Credential compromise awareness
- Incident escalation
- Session revocation
- Authentication method administration
- Account recovery coordination
- Security documentation

## Security Considerations

- Escalate suspected account compromise promptly.
- Verify user identity through trusted channels.
- Preserve relevant investigation evidence.
- Perform containment actions only when authorised.
- Review authentication methods before restoring access.
- Consider application sessions and tokens that may require additional revocation.
- Monitor account activity following recovery.
- Document all administrative actions.

## Disclaimer

This diagram represents a generalised account compromise response methodology for educational and professional portfolio purposes.

It does not represent an official organisational incident response procedure or disclose confidential workplace information. Administrative actions depend on appropriate permissions and authorisation.
