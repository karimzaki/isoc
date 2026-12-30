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

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Endpoint + network owner | Validate destination, process chain, connection outcome and verified restriction. |
| Incident coordinator / SecOps lead | Escalate corroborated C2 and expanding destination/host scope. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
