# Ransomware and destructive activity

**Initial priority:** Critical (adjust to confirmed impact)  
**MITRE ATT&CK:** T1486, T1490  
**Trigger:** Ransomware alert, rapid file modifications, ransom note or unexpected recovery changes.

## Investigation

1. Escalate immediately; preserve alert evidence and coordinate containment in parallel with investigation.
2. Identify first affected endpoint, executing process, account and other systems with matching indicators; distinguish encryption from ordinary batch operations.
3. Check backup integrity and access, lateral movement, exfiltration and remediation action results.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [file-activity-burst](../../hunting/ransomware/file-activity-burst.kql) | XDR | DeviceFileEvents |
| [suspected-device-processes](../../hunting/ransomware/suspected-device-processes.kql) | XDR | DeviceProcessEvents |
| [recovery-inhibition-commands](../../hunting/ransomware/recovery-inhibition-commands.kql) | XDR | DeviceProcessEvents |

## Containment and escalation

Isolate affected endpoints when safe; protect backup infrastructure, restrict compromised identities and coordinate recovery with approved IR leadership. Do not restore until containment is confirmed. Obtain incident lead approval and verify response outcomes.

## Closure criteria

No evidence of continuing encryption or spread in covered telemetry; recovery and backup integrity validated; document affected data, systems and residual gaps. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [DeviceFileEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicefileevents-table)
- [DeviceProcessEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
- [Microsoft ransomware response](https://learn.microsoft.com/defender-xdr/playbook-responding-ransomware-m365-defender)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Endpoint + infrastructure/backup + identity owners | Verify isolation, recovery readiness, affected assets and persistence/exfiltration scope. |
| Incident coordinator / SecOps lead | Activate incident coordination immediately; obtain material decision authority. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
