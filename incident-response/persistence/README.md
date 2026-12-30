# Persistence and suspicious configuration changes

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1547, T1053, T1543  
**Trigger:** Unexpected startup registration, scheduled task, service or persistence alert.

## Investigation

1. Identify exact change, initiating process, user and time; compare approved installation/change tickets.
2. Inspect linked execution and startup registry changes; check related hosts for the same indicator.
3. Review signing, service/task owner and repeated execution after reboot where evidence exists.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [registry-startup-review](../../hunting/persistence/registry-startup-review.kql) | XDR | DeviceRegistryEvents |
| [windows-persistence-events](../../hunting/persistence/windows-persistence-events.kql) | Sentinel | SecurityEvent |

## Containment and escalation

Remove only verified unauthorized persistence after preserving evidence and coordinating endpoint remediation. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Unauthorized changes remediated or approved as expected; verify no reappearance and document scope. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [DeviceRegistryEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceregistryevents-table)
- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
