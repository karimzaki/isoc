# Password spray and brute force

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1110.003, T1110.001  
**Trigger:** Multiple failed credentials from an IP, targeted accounts or repeated authentication failures.

## Investigation

1. Distinguish many accounts from repeated attempts against one account; inspect actual failure codes and logon types.
2. Identify client versus authentication server, shared VPN/NAT, stale credentials and authorized scanners.
3. Correlate successful sign-ins after failures and assess MFA/CA and downstream resource activity.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [entra-spray](../../hunting/password-spray-brute-force/entra-spray.kql) | Sentinel | SigninLogs |
| [windows-failed-logons](../../hunting/password-spray-brute-force/windows-failed-logons.kql) | Sentinel | SecurityEvent |

## Containment and escalation

Protect affected accounts and restrict confirmed malicious sources; avoid blanket IP or service-account exclusions. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Account scope, failures and successes evaluated; stale credentials or approved service behavior independently verified before benign closure. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SigninLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)
- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
