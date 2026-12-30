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

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Identity/AD owner | Validate source, accounts, success after failures and expected service activity. |
| Incident coordinator / SecOps lead | Escalate successful suspicious sign-ins, privilege risk or wide scope. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
