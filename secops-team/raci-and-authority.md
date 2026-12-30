# Responsibility and decision authority

Draft reference RACI; validate against local governance before adoption. Columns are functions, not named individuals. One A per row. A=accountable, R=responsible, C=consulted, I=informed; A/R combines accountability and execution. MD=delegated material decision owner (e.g., business service owner, executive or risk authority, depending on the decision).

| Activity | SecOps lead | Triage | Investigator | Incident coordinator | Detection/platform engineer | Technical owner | MD | Legal/privacy/comms |
|---|---|---|---|---|---|---|---|---|
| Alert qualification | A | R | C | I | C | I | — | — |
| Incident investigation and scope | A | C | R | C | C | C | I | — |
| Incident coordination and status | A | I | C | R | I | C | I | C |
| Routine authorized containment | A | C | R | C | C | R | I | — |
| Material service disruption | C | I | C | R | C | R | A | C |
| Technical recovery execution | C | I | C | C | C | A/R | C | — |
| Material recovery sequencing | C | I | C | R | I | R | A | C |
| Detection changes | A | C | C | I | R | C | I | — |
| Telemetry and platform reliability | A | I | C | I | R | C | I | — |
| External statements/reporting | C | I | C | R | I | C | A | R |
| Residual-risk acceptance | C | I | C | R | I | C | A | C |
| Lessons learned and improvement | A | C | R | R | R | R | I | C |

## Decision rights

| Decision | Proposed authority |
|---|---|
| Read-only hunting and approved triage | Assigned analyst |
| Pre-authorized, reversible containment | Delegated responder within documented limits; log and verify |
| Isolation of critical systems, disabling major identities, broad network blocks | Delegated material decision owner with service owner and incident coordinator |
| External notification | Authorized legal/privacy/communications and executive decision process |
| Material recovery prioritization | Delegated business/recovery decision owner |
| Acceptance of unremediated risk | Authorized risk owner only |

If authority is uncertain, escalate promptly; do not treat a RACI assignment as unlimited authority. Record decision, rationale, approver, timestamp, expected impact, verification and rollback. For urgent active threats, follow pre-approved emergency procedures. Human authority remains necessary for material decisions even if automation executes the action.

Reference: [Microsoft SecOps roles](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-roles) · [Microsoft incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents)
