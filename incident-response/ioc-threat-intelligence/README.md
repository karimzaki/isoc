# Malicious IP and threat-intelligence correlation

**Initial priority:** Medium to high (adjust to confirmed impact)  
**MITRE ATT&CK:** Context dependent  
**Trigger:** TI indicator match, anonymous proxy, suspicious IP or known malicious infrastructure.

## Investigation

1. Determine source/destination role and public/private classification; confirm VPN/NAT, proxy or shared hosting before attributing.
2. Review current Microsoft TI and reliable dated reporting; never submit private indicators to public services.
3. Correlate sign-in and endpoint network observations, recurrence and action outcomes; reputation alone is not a verdict.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [ip-signin-pivot](../../hunting/ioc-threat-intelligence/ip-signin-pivot.kql) | Sentinel | SigninLogs |
| [ip-endpoint-pivot](../../hunting/ioc-threat-intelligence/ip-endpoint-pivot.kql) | XDR | DeviceNetworkEvents |

## Containment and escalation

Block only when supported by evidence and approved; consider shared infrastructure impact and expiry. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Record source/date/confidence, tenant match and role; explain recurrence and why block, monitor or close is justified. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SigninLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)
- [DeviceNetworkEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| TI analyst + network owner | Validate indicator role, reputation, connection outcome and action verification. |
| Incident coordinator / SecOps lead | Escalate corroborated malicious access; route tuning separately. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
