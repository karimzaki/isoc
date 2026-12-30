# Staffing options and capability roadmap

These are examples for adapting Microsoft's functional model, not Microsoft's prescribed headcount. Size coverage using alert workload, service criticality, required operating hours, skills and contractual requirements.

## Example operating models

| Function group | Lean internal team (three people as an example) | Expanded SOC |
|---|---|---|
| Leadership, incident coordination | SecOps lead with delegated decision escalation | SecOps manager + incident manager |
| Triage and investigation | Analyst A primary; analyst B backup; both cross-trained | Dedicated triage and investigators |
| Hunting, threat intelligence | Analyst B primary; analyst A backup | Dedicated hunting and intelligence specialists |
| Detection/platform engineering | Shared analyst B / engineering partner; protected improvement time | Dedicated detection and platform engineers |
| Simulation, reverse engineering, forensics | Shared specialists or contracted capability | Assigned internal specialists and external surge capacity |
| After-hours, surge, leave | Documented on-call/shared service or explicitly limited coverage | Staffed shifts, handover and surge plan |

Do not equate shared roles with unlimited capacity. Maintain backup owners, separation of duties and access review. Establish formal support agreements with technical teams and specialist providers.

## Build sequence

1. **Foundation:** define service scope, roles, decision boundaries, inventory and telemetry coverage. Approve severity and escalation rules.
2. **Operational readiness:** validate priority scenario runbooks, evidence handling, case workflow and partner contact channels. Test escalation and coverage.
3. **Engineering:** prioritize detection quality and data health, develop reusable queries, test tuning and establish automation approvals.
4. **Maturity:** introduce recurring hunts, controlled exercises, specialist response capability and measured continuous improvement.

## Readiness gates

- Primary and backup role assignment approved.
- Material response and risk acceptance authorities documented.
- Priority playbooks exercised; response channels tested.
- Coverage limitations and after-hours model understood.
- Metrics and review cadence agreed.
- Improvement backlog tracked to verified completion.

Reference: [Microsoft SecOps roles](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-roles) · [Microsoft incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents)
