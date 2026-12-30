# Insider risk investigation queries

These queries are sanitized, schema-reviewed reference drafts; not executed against live telemetry. Historical query text was recovered where available, adapted with placeholders or reconstructed from summarized logic. New query templates are labeled. Run individually in the listed query surface, replace placeholders only in the authorized case environment and adjust UTC time windows and retention. Never commit results or real identifiers. All referenced source tables must be available; remove unavailable branches deliberately and record the coverage gap. No query output alone establishes malicious intent or complete containment.

| Query | Surface | Required telemetry | Provenance and interpretation |
|---|---|---|---|
| [alert-evidence](alert-evidence.kql) | XDR | AlertInfo, AlertEvidence | New; scope an existing IRM alert and related entities. Confirm ServiceSource in the alert rather than assuming a provider string. |
| [behavior-timeline](behavior-timeline.kql) | XDR | DataSecurityBehaviors | New; summarized behavioral context; ActivityCount is not a count of unique files or proof of transfer. |
| [activity-timeline](activity-timeline.kql) | XDR | DataSecurityEvents | New; review the actual recorded activity, policy match, destination and sensitivity; no conclusion about intent. |
| [dlp-policy-outcomes](dlp-policy-outcomes.kql) | XDR | DataSecurityEvents | Adapted from prior DLP investigations; documented enforcement mode is not proof of subsequent transfer or final outcome. |
| [external-removable-print](external-removable-print.kql) | XDR | DataSecurityEvents | New from previously discussed endpoint DLP and departure-monitoring use cases. Location type 3 is removable; verify event details and authorization. |
| [cloud-context](cloud-context.kql) | XDR | CloudAppEvents | Adapted from earlier cloud-app investigations; verify supported ActionType values, operation result and business purpose. |

## Microsoft schema references

- [AlertInfo](https://learn.microsoft.com/defender-xdr/advanced-hunting-alertinfo-table)
- [AlertEvidence](https://learn.microsoft.com/defender-xdr/advanced-hunting-alertevidence-table)
- [DataSecurityBehaviors](https://learn.microsoft.com/defender-xdr/advanced-hunting-datasecuritybehaviors-table)
- [DataSecurityEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-datasecurityevents-table)
- [CloudAppEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-cloudappevents-table)

[Runbook](../../incident-response/insider-risk/README.md) · [Integration](../../integrations/insider-risk/README.md)
