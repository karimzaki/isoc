# Suspicious downloads, uploads and cloud exfiltration

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1567, T1048  
**Trigger:** Unusual browser download, archive transfer, unsanctioned cloud activity or DLP alert.

## Investigation

1. Separate download, file creation, upload and successful remote transfer; endpoint file observation alone is not proof of exfiltration.
2. Review source, destination, file sensitivity, approval and process/network telemetry; use Purview audit evidence where available.
3. Interview user using neutral questions, correlate stated business purpose against logs and review related endpoints/cloud actions.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [cloud-file-activity](../../hunting/data-exfiltration/cloud-file-activity.kql) | XDR | CloudAppEvents |
| [device-network-and-file-pivots](../../hunting/data-exfiltration/device-network-and-file-pivots.kql) | XDR | DeviceFileEvents, DeviceNetworkEvents |

## Containment and escalation

Preserve evidence; restrict confirmed unauthorized transfer paths and apply approved DLP or network controls without destroying evidence. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Document actual activity and scope; establish whether sensitive content left the environment or remains unknown; distinguish business-authorized activity from policy exception. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [CloudAppEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table)
- [DeviceFileEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicefileevents-table)
- [DeviceNetworkEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
