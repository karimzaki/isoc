# Lateral movement — RDP, SMB and remote logons

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1021  
**Trigger:** New RDP destination, lateral movement alert, unexpected network logon or remote administration.

## Investigation

1. Identify source IP, authenticated account and destination independently; a domain controller recording an event is not necessarily the source.
2. Compare the account/destination pair with a 14-day baseline and approved helpdesk or jump-host activity.
3. Correlate successful logons with endpoint process and file evidence; check for further destinations.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [rare-rdp](../../hunting/lateral-movement/rare-rdp.kql) | Sentinel | SecurityEvent |
| [remote-logon-pivot](../../hunting/lateral-movement/remote-logon-pivot.kql) | XDR | DeviceLogonEvents |

## Containment and escalation

If unauthorized, isolate affected endpoints and restrict compromised accounts after coordinating with the incident lead; preserve remote access and authentication logs. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Explain source, destination and logon outcome; verify scope and follow-on activity. Approved support sessions need recorded authorization and corroboration. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [SecurityEvent](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [DeviceLogonEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Identity/AD owner + endpoint owner | Verify source, target, account and authorized remote support; validate endpoint follow-on. |
| Incident coordinator / SecOps lead | Escalate unauthorized success, privilege or growing host scope. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
