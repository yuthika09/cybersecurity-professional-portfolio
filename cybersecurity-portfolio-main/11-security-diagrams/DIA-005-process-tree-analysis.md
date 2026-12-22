# DIA-005 | Process Tree Analysis

## Overview

A generalised investigation workflow demonstrating how process relationships, executable activity and endpoint events are analysed during a security investigation.

## Process Tree Analysis Workflow

```mermaid
flowchart TD
    A[Endpoint Detection Received] --> B[Open Process Tree]
    B --> C[Identify Parent Process]
    C --> D[Examine Child Processes]
    D --> E[Review Command Line Arguments]
    E --> F[Review File Paths and Associated Events]
    F --> G[Research Process Behaviour]
    G --> H{Activity Classification}
    H -->|Legitimate| I[Document Supporting Evidence]
    H -->|Uncertain| J[Investigate Additional Events]
    J --> G
    H -->|Suspicious| K[Identify Potential Threat Indicators]
    K --> L[Escalate to Security Team]
    L --> M[Authorised Security Response]
    M --> N[Document Investigation Outcome]
    I --> O[Close When Authorised]
    N --> O

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D,E,F,G blue
    class H,J yellow
    class K,L,M red
    class I,N,O green
```

## Illustrative Process Tree

The following synthetic example demonstrates parent-child process relationships. It does not represent an actual workplace detection.

```mermaid
flowchart TD
    A[explorer.exe] --> B[cmd.exe]
    B --> C[powershell.exe]
    C --> D[Script Execution]

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B blue
    class C,D yellow
```

## Investigation Considerations

- What initiated the parent process?
- Are the child processes expected?
- What command line arguments were used?
- Is the executable located in an expected directory?
- Are there associated file, registry or network events?
- Does the activity align with legitimate business operations?
- Is further investigation or escalation required?

## Technologies and Concepts

- CrowdStrike Falcon
- Endpoint Detection and Response
- Windows processes
- Parent-child process relationships
- Command line analysis
- Endpoint telemetry
- Behavioural analysis

## Skills Demonstrated

- Process tree investigation
- Executable behaviour analysis
- Security event correlation
- Threat research
- Detection validation
- Investigation documentation
- Security escalation

## Security Considerations

Legitimate Windows processes can be abused by threat actors. A process name alone is insufficient to determine whether activity is malicious.

Investigation conclusions should be supported by available evidence, behavioural context and associated security events.

## Disclaimer

This document presents a generalised investigation methodology and a synthetic process tree for educational and professional portfolio purposes. No confidential organisational information or production security evidence is included.
