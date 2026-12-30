# Incident operations and escalation

## Lifecycle and handoffs

| Stage | Primary owner | Exit evidence |
|---|---|---|
| Readiness | SecOps leadership/platform | Roles, coverage, playbooks, escalation and decision boundaries approved |
| Detection and qualification | Triage | Signal validated, priority assigned, evidence and next owner recorded |
| Investigation | Investigator | Scope, activity outcome, impact and proposed response documented |
| Coordination and containment | Incident coordinator | Action decisions and execution verified; ongoing activity assessed |
| Recovery | Technical/service owner | Restoration validated, persistence addressed, monitoring and residual risk recorded |
| Improvement | SecOps leadership | Assigned corrective actions, detection/posture changes and verification tracked |

Stages may overlap; urgent containment can occur during investigation within delegated authority.

## Escalation policy (illustrative, calibrate locally)

| Priority | Trigger | Routing |
|---|---|---|
| P1 Critical | Active ransomware, privileged identity compromise, critical service disruption, material data risk | Immediate incident coordination, delegated authority and affected technical owners |
| P2 High | Credible compromise with limited or uncertain scope | Investigator and applicable technical owner; coordinator if scope expands |
| P3 Medium | Suspicious behavior requiring validation without confirmed material impact | Triage/investigator within capacity; escalate on evidence |
| P4 Low | Informational or likely benign activity | Triage and documented disposition; detection feedback if appropriate |

Escalate when scope grows, evidence is insufficient, specialist skills are needed, actions exceed authority, or contractual/regulatory obligations may apply. Set response targets by operating hours, business impact and approved SLAs; this draft does not promise 24/7 coverage or fixed timelines.

## Handoff record

Use a secure case system. Record incident ID, UTC window, priority, observed behavior, confidence, affected asset categories, action outcomes, coverage gaps, next owner, next decision and due time. Preserve a separate monitoring queue during major incidents. After closure, route findings to detection engineering, security posture, architecture and service owners; verify fixes.

[Runbook library](../incident-response/README.md) · [Case template](../reporting/case-template.md)

Reference: [Microsoft incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents)

## Case execution

Apply the [case handling and task ownership SOP](../case-management/README.md) and [closure approval standard](../case-management/closure-standard.md) for every case. Review [anonymized examples](../case-studies/README.md) for practical handoff patterns.
