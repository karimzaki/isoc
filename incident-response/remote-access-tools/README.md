# Unauthorized remote access tools

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1219  
**Trigger:** Remote access software on a device without an approved deployment, or a user who does not recognize it.

## Investigation

1. Confirm whether the tool is approved, and whether IT deployed it. Ask the user about it, and about any unexpected support call, chat or MFA prompt.
2. Establish how it arrived: download origin, parent process, installing account, and service installation time.
3. Review child processes, connections and file transfers. Preserve the tool's own logs before cleanup; they can show session times and remote IDs that telemetry does not.
4. Check the user's sign-ins, MFA methods, inbox rules and app consents. Search the tenant for the same tool.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [remote-access-tool-scope](../../hunting/remote-access-tools/remote-access-tool-scope.kql) | XDR | DeviceProcessEvents |
| [remote-access-tool-origin](../../hunting/remote-access-tools/remote-access-tool-origin.kql) | XDR | DeviceFileEvents, DeviceEvents |
| [remote-access-tool-activity](../../hunting/remote-access-tools/remote-access-tool-activity.kql) | XDR | DeviceProcessEvents, DeviceNetworkEvents |

## Reading the origin evidence

| Observation | Likely path | Next check |
|---|---|---|
| Browser parent and a vendor download URL | User download, possibly after a fake support contact | Interview the user again; review chat and call records |
| Chat or mail client parent | Link or attachment delivered to the user | Scope the message to other recipients |
| Script host parent, or a remote logon just before installation | Another actor or process installed it | Treat as an earlier foothold; extend the timeline back |
| Management agent parent | Managed deployment | Confirm with the platform owner |
| No rows | Installation may predate retention | Uninstall registry key, System log event 7045, tool logs |

## Containment and escalation

Isolate the device, keep it powered on, and collect evidence before removing the tool. Contain the identity using the [hybrid credential containment order](../identity-compromise/README.md#hybrid-credential-containment). Prefer reimaging when an unknown party had interactive control. Block unapproved tools with App Control for Business, or mark them unsanctioned in Defender for Cloud Apps; the latter enforces on endpoints only with the Defender for Endpoint integration, custom network indicators and network protection in block mode. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Installer, installation time and session activity established or recorded as evidence gaps; identity checks complete; device rebuilt or cleared; tenant-wide scope checked. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [DeviceProcessEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
- [DeviceEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceevents-table)
- [IP and URL indicators](https://learn.microsoft.com/en-us/defender-endpoint/indicator-ip-domain)
- [Anonymized case](../../case-studies/unauthorized-remote-access-tool.md)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Endpoint owner + identity owner | Isolate and preserve evidence, rebuild the device, verify account recovery. |
| Incident coordinator / SecOps lead | Escalate confirmed remote control, privileged or executive users, or more than one device. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
