# Security Detection Triage Checklist

## Overview

This checklist provides a structured approach
to endpoint security detection triage, based
on practical experience with CrowdStrike Falcon.

## 1. Initial Detection Review

- [ ] Review the detection name.
- [ ] Identify the detection severity.
- [ ] Review the detection description.
- [ ] Identify the affected endpoint.
- [ ] Identify the associated user account.
- [ ] Review the detection timestamp.
- [ ] Assign the detection for investigation.

## 2. Technical Analysis

- [ ] Review the process tree.
- [ ] Identify the parent process.
- [ ] Identify associated child processes.
- [ ] Examine executable names.
- [ ] Review file paths.
- [ ] Examine command-line arguments.
- [ ] Review available detection tables.
- [ ] Identify unusual process behaviour.
- [ ] Review associated network activity,
      where available.

## 3. Threat Research

- [ ] Research unfamiliar applications.
- [ ] Investigate suspicious executables.
- [ ] Assess whether the activity is expected.
- [ ] Identify potential malicious behaviour.
- [ ] Review relevant threat intelligence,
      where appropriate.
- [ ] Identify suspicious indicators.
- [ ] Validate findings using reliable sources.

## 4. User and Endpoint Verification

- [ ] Determine whether the activity is authorised.
- [ ] Assess the associated account privileges.
- [ ] Identify potentially unauthorised software.
- [ ] Confirm activity with relevant personnel,
      where necessary.
- [ ] Document discrepancies between observed
      activity and expected behaviour.

## 5. Risk Assessment

- [ ] Assess potential endpoint compromise.
- [ ] Assess potential account compromise.
- [ ] Consider potential data exposure.
- [ ] Evaluate the organisational impact.
- [ ] Determine whether immediate escalation
      is required.

## 6. Response and Escalation

- [ ] Escalate suspicious activity promptly.
- [ ] Communicate relevant investigation findings.
- [ ] Recommend appropriate containment measures.
- [ ] Perform authorised remediation where required.
- [ ] Document completed response actions.
- [ ] Identify outstanding actions.

## 7. Detection Classification

Select the appropriate investigation outcome:

- [ ] True Positive
- [ ] False Positive
- [ ] Benign Positive
- [ ] Inconclusive

Provide evidence supporting the classification.

## 8. Investigation Documentation

- [ ] Record investigation findings.
- [ ] Add relevant detection comments.
- [ ] Document supporting evidence.
- [ ] Record research findings.
- [ ] Document escalation details.
- [ ] Record the justification for the outcome.
- [ ] Identify unresolved concerns.

## 9. Detection Closure

- [ ] Confirm sufficient investigation has
      been completed.
- [ ] Confirm required response actions
      have been addressed.
- [ ] Ensure investigation comments are complete.
- [ ] Close the detection where appropriate.
- [ ] Retain unresolved detections for
      further investigation.

## 10. Continuous Monitoring

- [ ] Monitor for recurring suspicious activity.
- [ ] Review newly generated detections.
- [ ] Identify related security events.
- [ ] Escalate emerging security concerns.

## Core Investigation Principles

- Never assume a detection is a false positive.
- Validate findings before reaching conclusions.
- Distinguish confirmed facts from assumptions.
- Escalate suspicious activity promptly.
- Maintain accurate investigation documentation.
- Protect confidential organisational information.
- Operate within authorised access permissions.

## Disclaimer

This checklist is an independently developed
portfolio resource inspired by practical
endpoint security investigation experience.

It is not an official employer procedure.
Additional industry-standard investigation
steps are included where appropriate.

No confidential organisational information
or internal security evidence is included.
