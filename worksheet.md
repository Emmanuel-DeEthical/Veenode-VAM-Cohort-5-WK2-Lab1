# Week 2 · Lab 1: Investigate an Unfamiliar Sign-in

Learner name: Afunanya Emmanuel Chukwuebuka
Date: 2026-12-21
Result: 80/80 (Passed — Attempt 1, Gold Medal)

## Establish a baseline

Evidence file and row ID: baseline.txt; identity.csv (I01–I06)
Observation: Office egress is 192.0.2.10; Mira's assigned device is AC-LT-4; three failed sign-ins (I02, I03, I04) occurred from 198.51.100.24 on device unknown.
Interpretation: Activity from 198.51.100.24 deviates from the documented office egress and assigned device baseline.
Uncertainty: No user interview or endpoint telemetry is supplied.
Recommended action and owner: Preserve logs and correlate with identity/access controls (SOC / Incident lead).

- What is the documented office egress address?
  My answer and reasoning: 192.0.2.10, per baseline.txt.
- How many failed sign-ins are recorded for Mira?
  My answer and reasoning: 3 (I02–I04); I05 is a success and is not counted as a failure.

## Identify the session requiring investigation

Evidence file and row ID: identity.csv (I05)
Observation: Session S22 follows I02–I04 with status success from 198.51.100.24 (device unknown) and mfa = not_required.
Interpretation: S22 requires investigation, and not_required highlights an MFA policy gap rather than MFA verification.
Uncertainty: Whether the account was compromised or accessed legitimately cannot be proven from sign-in rows alone.
Recommended action and owner: Flag S22 for senior analyst review and verify MFA policy for course_assistant (SOC / IAM).

- Which session follows the repeated failures?
  My answer and reasoning: S22.
- What MFA value is recorded on that success?
  My answer and reasoning: not_required.

## Correlate authentication and authorisation

Evidence file and row ID: actions.csv (A01–A02); baseline.txt
Observation: Within S22, A01 recorded read (allowed) and A02 recorded export on payroll (denied); payroll export requires finance_manager.
Interpretation: Authorization controls blocked the payroll export despite the successful sign-in.
Uncertainty: Whether any other unlogged actions occurred outside this snapshot is unknown.
Recommended action and owner: Retain A01/A02 audit records and confirm role-based access enforcement (SOC / IAM).

- Which action row records the payroll export request?
  My answer and reasoning: A02.
- Was that payroll export allowed or denied?
  My answer and reasoning: denied.

## Escalate proportionately

Evidence file and row ID: baseline.txt (E1–E3); identity.csv (I05)
Observation: Escalation options are E1 (delete evidence), E2 (preserve records and ask senior analyst to verify S22), and E3 (scan source IP).
Interpretation: E2 is proportionate because it retains evidence and stays within junior analyst authority without unauthorized scanning.
Uncertainty: Supplied evidence does not identify the human actor behind S22.
Recommended action and owner: Execute E2 and request endpoint/HR context through authorized channels (Junior SOC analyst -> Senior analyst).

- Which escalation choice is appropriate?
  My answer and reasoning: E2.
- Does the supplied evidence identify the person behind S22? Answer yes or no.
  My answer and reasoning: no.
