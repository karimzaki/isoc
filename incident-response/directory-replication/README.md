# Domain controller attacks and suspicious directory replication

**Initial priority:** Critical (adjust to confirmed impact)  
**MITRE ATT&CK:** T1003.006  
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
