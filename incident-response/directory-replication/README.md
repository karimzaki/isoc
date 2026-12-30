# Domain controller attacks and suspicious directory replication

**Initial priority:** Critical (adjust to confirmed impact)  
**MITRE ATT&CK:** T1003.006 (DCSync), T1207 (rogue domain controller)  
**Trigger:** Defender for Identity suspicious replication alert or unusual directory access.

## Investigation

1. Review MDI alert evidence, source identity and originating device; distinguish authorized replication, identity synchronization and unexpected actors.
2. Inspect domain controller object-access evidence and confirm replication-specific rights/operation with raw event and sensor context; 4662 alone is not sufficient.
3. Scope related privileged actions, logons and impacted domain controllers; coordinate with directory owners.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [directory-access-review](../../hunting/directory-replication/directory-access-review.kql) | Sentinel | SecurityEvent |
| [identity-directory-pivot](../../hunting/directory-replication/identity-directory-pivot.kql) | XDR | IdentityDirectoryEvents |

## Containment and escalation

Escalate promptly to identity incident lead; restrict confirmed unauthorized accounts and access with AD recovery planning. Avoid disrupting replication indiscriminately. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Replication actor and authorization validated; credential exposure scope assessed; approved recovery, monitoring and follow-up documented. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [IdentityDirectoryEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-identitydirectoryevents-table)
- [MDI monitored activities](https://learn.microsoft.com/defender-for-identity/monitored-activities)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| AD/identity owner + incident coordinator | Validate replication rights, actor source, possible credential exposure and recovery plan. |
| Incident coordinator / SecOps lead | Escalate credible unauthorized replication immediately. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
