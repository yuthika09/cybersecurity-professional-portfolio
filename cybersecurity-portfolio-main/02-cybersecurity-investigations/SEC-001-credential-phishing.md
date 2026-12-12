# SEC-001 | Credential Phishing Investigation

## Case Overview

| Field | Details |
|---|---|
| Case ID | SEC-001 |
| Classification | Credential Phishing |
| Category | Incident Detection and Response |
| Platform | CrowdStrike Falcon |
| Case Type | Simulated Case Study |
| Potential Risk | Unauthorised Account Access |
| Scenario Outcome | Attempted Access Blocked |

## Executive Summary

This simulated case demonstrates the identification
and escalation of a credential phishing attack
involving user-approved multifactor authentication.

## Incident Description

A user receives a phishing email containing an
attachment that prompts the user to provide
authentication credentials.

The user submits their credentials and approves
an MFA authentication request, creating a risk
of unauthorised account access.

## Investigation Methodology

1. Identify suspicious security activity.
2. Review available detection information.
3. Examine relevant technical evidence.
4. Assess potential credential compromise.
5. Identify the need for immediate escalation.
6. Escalate the incident for authorised intervention.
7. Document findings and response outcomes.

## Incident Response

- Immediate identification of suspicious activity.
- Escalation to authorised security personnel.
- Intervention to block attempted unauthorised access.
- Assessment of potential account compromise.

## MITRE ATT&CK Mapping

| Technique | ID | Applicability |
|---|---|---|
| Phishing | T1566 | Applicable |
| Valid Accounts | T1078 | Potential |
| MFA Request Generation | T1621 | Requires verification |

## Security Recommendations

- Implement phishing-resistant MFA where possible.
- Educate employees about credential phishing.
- Encourage reporting of suspicious MFA requests.
- Maintain proactive security monitoring.
- Revoke compromised sessions where appropriate.
- Review authentication activity following incidents.

## Skills Demonstrated

- Security monitoring
- Threat identification
- Incident escalation
- Credential phishing analysis
- Identity security
- Security risk assessment
- Incident documentation

## Lessons Learned

Multifactor authentication does not eliminate
all phishing risks. Users may be manipulated
into disclosing credentials and approving
authentication requests.

Continuous security monitoring and timely
incident escalation are essential components
of effective security operations.

## Disclaimer

This is an illustrative simulation inspired by
professional learning and experience. It does
not reproduce an actual organisational incident
or disclose confidential security information.
