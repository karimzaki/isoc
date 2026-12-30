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

## Containment and escalation

Isolate affected endpoints when safe; protect backup infrastructure, restrict compromised identities and coordinate recovery with approved IR leadership. Do not restore until containment is confirmed. Obtain incident lead approval and verify response outcomes.

## Closure criteria

No evidence of continuing encryption or spread in covered telemetry; recovery and backup integrity validated; document affected data, systems and residual gaps. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [DeviceFileEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicefileevents-table)
- [DeviceProcessEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
- [Microsoft ransomware response](https://learn.microsoft.com/defender-xdr/playbook-responding-ransomware-m365-defender)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
