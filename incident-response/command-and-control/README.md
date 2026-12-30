# Command and control and suspicious outbound connections

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1071  
**Trigger:** Unusual outbound destination, repeated connections, C2 alert or unexpected remote access protocol.

## Investigation

1. Determine initiating process, destination role, connection outcome and frequency; compare firewall and proxy records.
2. Correlate process origin, hash and other endpoints accessing the same destination.
3. Differentiate legitimate administration, monitoring and update traffic from unauthorized communications.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [outbound-device-connections](../../hunting/command-and-control/outbound-device-connections.kql) | XDR | DeviceNetworkEvents |
| [destination-prevalence](../../hunting/command-and-control/destination-prevalence.kql) | XDR | DeviceNetworkEvents |

## Containment and escalation

Isolate affected endpoint or restrict verified malicious destination following impact review; preserve connection timeline. Obtain incident lead approval and verify response outcomes.

## Closure criteria

C2 hypothesis validated or disproved with process, network and ownership evidence; verify no ongoing callbacks. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [DeviceNetworkEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicenetworkevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
