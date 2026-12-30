# False positives, benign activity and detection tuning

**Initial priority:** As assigned (adjust to confirmed impact)  
**MITRE ATT&CK:** Not applicable  
**Trigger:** Recurring alert, suspected expected business activity, duplicate alerts or inconsistent detection.

## Investigation

1. Retrieve original alert metadata and evidence; review raw telemetry and rule query, schedule, lookback, aggregation and entity mapping.
2. Validate authorization with asset/account owner and cross-source records; distinguish benign true positive, false positive and insufficient data.
3. Test proposed narrow exclusions against historical positives and missed detection risk; document expiry, owner and approval.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [alert-evidence-review](../../hunting/false-positive-and-tuning/alert-evidence-review.kql) | XDR | AlertInfo, AlertEvidence |
| [repeated-alerts](../../hunting/false-positive-and-tuning/repeated-alerts.kql) | XDR | AlertInfo |

## Containment and escalation

Do not disable rules or suppress detections without risk review and approval; if uncertain, retain detection and monitor. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Record verdict, confidence, evidence, limitations, tuning test and approval; no blanket exclusion for internal IPs, VPN, DCs or service accounts. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [AlertInfo](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertinfo-table)
- [AlertEvidence](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertevidence-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Detection/platform engineer + relevant technical owner | Validate representative events, rule behavior and test bounded tuning. |
| Incident coordinator / SecOps lead | Escalate uncertainty or material coverage loss; never suppress without approval. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
