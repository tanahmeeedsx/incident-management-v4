# Incident Severity and Escalation Guide

## Purpose
Provide a consistent starting point for classifying incidents. Adapt the examples to the service's actual business impact and approved response policy.

## Severity model
| Level | Impact guide | Response posture |
|---|---|---|
| SEV-1 | Critical service unavailable, widespread data integrity risk, or severe security event | Declare incident, engage incident lead and required responders immediately |
| SEV-2 | Major feature or customer segment unavailable; no safe workaround | Prioritized response with clear owner and frequent updates |
| SEV-3 | Limited degradation with a viable workaround | Assign an owner and track restoration within normal operational priority |
| SEV-4 | Minor defect, cosmetic issue, or low-impact alert | Record, prioritize, and address through normal workflow |

Severity is based on impact, scope, urgency, and risk—not on who reported the issue.

## Required incident record
- Short, factual title
- Affected service and environment
- Start time and detection source
- Customer or operational impact
- Severity and rationale
- Incident commander / owner
- Technical responders
- Current status and next update time
- Timeline of observations, decisions, and changes
- Recovery evidence and follow-up actions

## Escalation triggers
Escalate when impact expands, data integrity is uncertain, security may be involved, the current owner lacks required access or expertise, or the estimated recovery time exceeds the agreed objective.

## Communication principles
- State what is known, what is unknown, and what is being checked.
- Separate confirmed facts from hypotheses.
- Avoid exposing credentials, personal data, or sensitive infrastructure details.
- Keep one authoritative status update and timestamp every material change.
- Do not promise a recovery time without evidence.

## Closure checklist
- Service health and user-facing behavior are verified.
- Impact window and affected components are recorded.
- Temporary mitigations and remaining risks are explicit.
- Monitoring and alerting are checked.
- Follow-up actions have owners and due dates.
- A blameless review is scheduled when severity or learning value warrants it.

This document is an operational starting point, not a substitute for an organization's approved incident policy or on-call roster.
