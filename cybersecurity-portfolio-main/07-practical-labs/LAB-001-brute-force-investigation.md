# LAB-001 | Brute Force Attack Investigation

## Lab Overview

| Field | Details |
|---|---|
| Lab ID | LAB-001 |
| Category | Security Operations |
| Difficulty | Beginner |
| Environment | Simulated |
| Attack Type | Suspected Brute Force |
| Status | Completed |

## Objective

Analyse simulated authentication logs to identify
suspicious login activity, determine potential
security threats and recommend appropriate
incident response actions.

## Investigation Findings

| Indicator | Observation |
|---|---|
| Usernames | smith, jsmith |
| Source IP | 10.0.0.99 |
| Failed Login Attempts | 5 |
| Successful Login | 09:17 |
| Suspected Threat | Brute Force Attack |

## Analysis

Multiple failed authentication attempts followed
by a successful login may indicate an attempt
to compromise user credentials.

The observed authentication pattern warrants
further investigation to determine whether
the successful login was authorised.

## Investigation Process

1. Review authentication logs.
2. Identify failed login attempts.
3. Identify the associated source IP address.
4. Examine successful authentication events.
5. Correlate suspicious login activity.
6. Assess potential account compromise.
7. Recommend appropriate response actions.

## MITRE ATT&CK Mapping

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Valid Accounts (Potential) | T1078 |

## Recommended Incident Response

- Verify the legitimacy of the successful login.
- Review additional authentication activity.
- Reset potentially compromised credentials.
- Revoke suspicious active sessions.
- Consider endpoint isolation if evidence
  indicates endpoint compromise.
- Escalate findings to authorised personnel.
- Document the investigation.

## Skills Demonstrated

- Authentication log analysis
- Security event correlation
- Threat identification
- Incident response planning
- Analytical thinking
- MITRE ATT&CK mapping
- SOC investigation methodology

## Lessons Learned

Repeated authentication failures followed by
a successful login can indicate potential
credential compromise.

Additional evidence is required before
confirming malicious activity.

## Disclaimer

This lab uses simulated authentication data
for educational purposes. No production
systems or real user accounts were involved.
