# SecOps team design and operating model

**Reference:** Microsoft Security Adoption Framework (SAF), SecOps discipline. This is a reusable proposed design, not an existing organization's structure or a mandatory staffing model.

## Purpose

Deliver effective detection, investigation and response, and turn incident learning into improved security controls. Assign named owners internally, without storing names or customer IDs in this repository. Allocate work according to complexity, risk, expertise and decision rights rather than requiring a fixed escalation hierarchy.

## Functional ownership

| Function | Accountability and deliverable |
|---|---|
| SecOps leadership | Service scope, staffing, quality, operational risk and continual improvement |
| Triage | Qualified alerts, priority, initial evidence and routing |
| Investigation | Evidence-led verdict, impact and entity scope, response recommendations |
| Threat hunting | Hypothesis-based hunts, validated findings and coverage gaps |
| Detection engineering | Reviewed detections, tuning, test results and playbook maintenance |
| SecOps platform and data engineering | Telemetry health, integrations, permissions, data quality and automation |
| Threat intelligence | Relevant indicator context, confidence and actionable assessment |
| Incident coordination | Single incident record, action tracking, escalations and stakeholder alignment |
| Attack simulation | Controlled readiness exercises and gaps requiring remediation |
| Reverse engineering | Specialist malware analysis and defensive findings |
| Digital forensics | Evidence preservation, authorized forensic analysis and custody records |

## Partner interfaces

- Identity and endpoint operations: telemetry, containment and restoration of affected identities or devices.
- Network, infrastructure and cloud operations: network evidence, approved control changes and recovery.
- Application/product/data teams: business context, service telemetry and secure fixes.
- Security posture and architecture: translate recurring findings into baseline, visibility and design improvements.
- Business leadership, risk, legal, privacy, communications, business continuity: decision rights and material impact management.

## Design principles

One accountable owner for each outcome; explicit delegated authority; documented cross-team handoffs. Automation and AI may support investigation and approved routine actions; accountable humans retain control over disruptive decisions. Map operational tasks to roles without mandating Tier 1/2/3 staffing.

## Implementation links

- [Responsibility and decision matrix](raci-and-authority.md)
- [Escalation and incident operations](escalation-operations.md)
- [Staffing options and capability roadmap](staffing-and-roadmap.md)
- [Performance measures](metrics.md)
- [Scenario runbooks](../incident-response/README.md)

References: [Microsoft SecOps roles](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-roles) · [Microsoft incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents)
