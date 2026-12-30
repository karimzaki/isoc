# Insider risk investigation queries

Use these only after the investigation is approved, for the approved person and period. They show recorded activity, not intent. They are checked against the published schema but have not been run in your environment. Do not save results in Git.

| Query | Surface | Required telemetry | Provenance and interpretation |
|---|---|---|---|
| [alert-evidence](alert-evidence.kql) | XDR | AlertInfo, AlertEvidence | One Insider Risk alert with the accounts, devices and files that belong to it. |
| [behavior-timeline](behavior-timeline.kql) | XDR | DataSecurityBehaviors | Summarized behavior for one approved user. ActivityCount counts activities, not files. |
| [activity-timeline](activity-timeline.kql) | XDR | DataSecurityEvents | Everything Purview recorded for one approved user, in time order. It shows what happened. It says nothing about why. |
| [dlp-policy-outcomes](dlp-policy-outcomes.kql) | XDR | DataSecurityEvents | Which DLP policies matched, and if the policy audited, warned or blocked. A later copy by another path is not visible here. |
| [external-removable-print](external-removable-print.kql) | XDR | DataSecurityEvents | The three usual ways out: a web domain, a removable drive or a printer. |
| [cloud-context](cloud-context.kql) | XDR | CloudAppEvents | Cloud app activity around the same period. Check with the manager if the work explains it. |

## Microsoft schema references

- [AlertInfo](https://learn.microsoft.com/defender-xdr/advanced-hunting-alertinfo-table)
- [AlertEvidence](https://learn.microsoft.com/defender-xdr/advanced-hunting-alertevidence-table)
- [DataSecurityBehaviors](https://learn.microsoft.com/defender-xdr/advanced-hunting-datasecuritybehaviors-table)
- [DataSecurityEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-datasecurityevents-table)
- [CloudAppEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-cloudappevents-table)

[Runbook](../../incident-response/insider-risk/README.md) · [Integration](../../integrations/insider-risk/README.md)
