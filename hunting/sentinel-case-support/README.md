# Sentinel case support, correlation and operational queries

These queries are sanitized, schema-reviewed reference drafts; not executed against live telemetry. Historical query text was recovered where available, adapted with placeholders or reconstructed from summarized logic. New query templates are labeled. Run individually in the listed query surface, replace placeholders only in the authorized case environment and adjust UTC time windows and retention. Never commit results or real identifiers. All referenced source tables must be available; remove unavailable branches deliberately and record the coverage gap. No query output alone establishes malicious intent or complete containment.

| Query | Surface | Required telemetry | Provenance and interpretation |
|---|---|---|---|
| [incident-alert-evidence](incident-alert-evidence.kql) | Sentinel | SecurityIncident, SecurityAlert | New. Latest incident and alert snapshots; empty AlertIds may reflect connector/integration limitations. Use Defender case if appropriate. |
| [incident-history-and-closure](incident-history-and-closure.kql) | Sentinel | SecurityIncident | New from closure and who-dismissed investigations; ModifiedBy may be a system, not the responsible individual; check the audit trail. |
| [irm-alert-source-discovery](irm-alert-source-discovery.kql) | Sentinel | SecurityAlert | New. Discover actual provider/product names for IRM alert ingestion; a missing match is not proof of no alert. |
| [identity-risk-dismissal](identity-risk-dismissal.kql) | Sentinel | AADUserRiskEvents | Adapted from retrieved historical risk query. Use documented RiskState and treat the previously observed RiskDetail value as conditional, not guaranteed. |
| [identity-risk-feedback-audit](identity-risk-feedback-audit.kql) | Sentinel | AuditLogs | Adapted from retrieved historical audit KQL. Search candidate operation names plus broad risk terms; use exact audit name and actor in original record. |
| [hybrid-password-reset-by-actor](hybrid-password-reset-by-actor.kql) | Sentinel | SecurityEvent, AuditLogs | Reconstructed from prior hybrid reset rule design. Actor and target are not necessarily normalized across AD and Entra; password writeback may duplicate one operation. Do not combine counts blindly. |
| [windows-brute-force-by-account](windows-brute-force-by-account.kql) | Sentinel | SecurityEvent | Reconstructed from previous 4625 rule design (1h/30 starting point). Scope source-account pairs; do not blindly exclude DCs/internal IPs. |
| [mdi-repeat-alerts](mdi-repeat-alerts.kql) | Sentinel | SecurityAlert | Adapted from prior Defender for Identity brute-force alert aggregation. Product/provider names vary, inspect raw alert source. Counts distinct alerts, not authentication attempts. |
| [ip-cross-source-correlation](ip-cross-source-correlation.kql) | Sentinel | CommonSecurityLog, SigninLogs, AADNonInteractiveUserSignInLogs | Reconstructed from previous IOC investigation; preserve IP roles and authentication outcome. All 3 sources required; use only available branches if necessary. |
| [signin-follow-on](signin-follow-on.kql) | Sentinel | SigninLogs, AADNonInteractiveUserSignInLogs | Reconstructed from prior failed-logon follow-up; inspect successful events after failures, without implying compromise. |
| [m365-audit-user-pivot](m365-audit-user-pivot.kql) | Sentinel | OfficeActivity | New; Microsoft 365 audit activity by approved target. Review actual operation and ResultStatus; file events are not proof of disclosure. |
| [identity-logon-timeline](identity-logon-timeline.kql) | XDR | IdentityLogonEvents | Adapted from retrieved historical identity investigation. This is Defender/MDI telemetry; not a replacement for full Entra sign-in logs. |
| [device-network-ioc](device-network-ioc.kql) | XDR | DeviceNetworkEvents | Adapted from exact historical IOC query; replace IP, retain observed connection type rather than asserting success. |
| [billable-ingestion-by-table](billable-ingestion-by-table.kql) | Sentinel | Usage | Adapted from prior Sentinel cost inquiry. Decimal GB estimate (MB/1000), not invoice cost; check plan and actual pricing. |
| [dc-securityevent-volume](dc-securityevent-volume.kql) | Sentinel | SecurityEvent | Adapted from prior ingest analysis. Count by source, not necessarily unique underlying activity. |
| [analytics-rule-table-dependencies](analytics-rule-table-dependencies.kql) | Azure Resource Graph | resources | Adapted from exact historic rule dependency query. Run in Resource Graph Explorer, not Log Analytics. Text matching cannot find all indirect function dependencies. |

## Microsoft schema references

- [SecurityIncident](https://learn.microsoft.com/azure/azure-monitor/reference/tables/securityincident)
- [SecurityAlert](https://learn.microsoft.com/azure/azure-monitor/reference/tables/securityalert)
- [AADUserRiskEvents](https://learn.microsoft.com/azure/azure-monitor/reference/tables/aaduserriskevents)
- [AuditLogs](https://learn.microsoft.com/azure/azure-monitor/reference/tables/auditlogs)
- [SecurityEvent](https://learn.microsoft.com/azure/azure-monitor/reference/tables/securityevent)
- [CommonSecurityLog](https://learn.microsoft.com/azure/azure-monitor/reference/tables/commonsecuritylog)
- [SigninLogs](https://learn.microsoft.com/azure/azure-monitor/reference/tables/signinlogs)
- [AADNonInteractiveUserSignInLogs](https://learn.microsoft.com/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs)
- [OfficeActivity](https://learn.microsoft.com/azure/azure-monitor/reference/tables/officeactivity)
- [IdentityLogonEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-identitylogonevents-table)
- [DeviceNetworkEvents](https://learn.microsoft.com/defender-xdr/advanced-hunting-devicenetworkevents-table)
- [Usage](https://learn.microsoft.com/azure/azure-monitor/reference/tables/usage)
- [resources](https://learn.microsoft.com/azure/governance/resource-graph/overview)

[Case workflow](../../case-management/README.md) · [Closure standard](../../case-management/closure-standard.md)
