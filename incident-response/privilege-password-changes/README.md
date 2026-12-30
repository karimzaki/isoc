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

## Containment and escalation

Reverse confirmed unauthorized changes through approved owners; preserve audit records and contain compromised identities. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Actor, target, approval, outcome and subsequent access verified; no unexplained privileged changes remain. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [AuditLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
