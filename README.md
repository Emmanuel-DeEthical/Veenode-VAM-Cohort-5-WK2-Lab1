# Week 2 · Lab 1: Investigate an Unfamiliar Sign-in

**Author:** Afunanya Emmanuel Chukwuebuka  
**Track:** VAM-Cohort-5 · Foundation  
**Result:** 80/80 (Passed — Attempt 1, Gold Medal)  
**Date:** 21 Dec 2026  

## Overview
Offline SOC identity-triage lab investigating repeated sign-in failures followed by a successful session (`S22`) for `mira`[cite: 8, 9, 13]. Focused on separating suspicious telemetry from confirmed authorization outcomes, checking MFA controls, and escalating proportionately[cite: 8, 9, 12, 13].

## Triage & Escalation Flow

```mermaid
flowchart LR
    B[Baseline: Office Egress 192.0.2.10<br/>Device AC-LT-4 · Role course_assistant] --> F[Failures: I02–I04 (3x)<br/>From 198.51.100.24 · unknown]
    F --> S[Session S22 (I05): Success<br/>MFA: not_required]
    S --> A[Actions: A01 read allowed<br/>A02 payroll export: denied]
    A --> E[Escalation: E2 Preserve & Verify<br/>Person Identified: No]