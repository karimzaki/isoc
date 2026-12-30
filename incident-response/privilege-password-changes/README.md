# Privileged changes and abnormal password resets

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1098, T1078  
**Trigger:** Unexpected role or group membership change, multiple password resets or authentication-method changes.

## Investigation

1. Record actor and target separately; distinguish self-service password changes, administrative resets and service automation.
2. Compare with approved support and PIM records, and inspect successful versus failed audit outcomes.
3. Check subsequent privileged sign-ins or changes and revoke unauthorized privileges.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [windows-password-change-reset](../../hunting/privilege-password-changes/windows-password-change-reset.kql) | Sentinel | SecurityEvent |
| [entra-directory-changes](../../hunting/privilege-password-changes/entra-directory-changes.kql) | Sentinel | AuditLogs |
| [windows-group-membership-changes](../../hunting/privilege-password-changes/windows-group-membership-changes.kql) | Sentinel | SecurityEvent |

## Containment and escalation

Reverse confirmed unauthorized changes through approved owners; preserve audit records and contain compromised identities. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Actor, target, approval, outcome and subsequent access verified; no unexplained privileged changes remain. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [AuditLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Identity/AD owner | Validate actor/target, authorization and downstream privilege; verify reversal if approved. |
| Incident coordinator / SecOps lead | Escalate unauthorized high-impact change or continuing access. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
