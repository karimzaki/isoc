# Sentinel case support, correlation and operational queries

Queries I use to support cases. Replace the placeholders, set the time range, and check that the table has data for that period. They are checked against the published schema but have not been run in your environment. Do not save results in Git.

| Query | Surface | Required telemetry | Provenance and interpretation |
|---|---|---|---|
| [incident-alert-evidence](incident-alert-evidence.kql) | Sentinel | SecurityIncident, SecurityAlert | The latest version of one incident with its alerts. If the alert list is empty, open the case in the Defender portal. |
| [incident-history-and-closure](incident-history-and-closure.kql) | Sentinel | SecurityIncident | Every change to one incident until it was closed. ModifiedBy can be an automation, so confirm the person in the audit log. |
| [irm-alert-source-discovery](irm-alert-source-discovery.kql) | Sentinel | SecurityAlert | Finds the exact product and provider names that your Insider Risk alerts use. Run it once before you write a rule. |
| [identity-risk-dismissal](identity-risk-dismissal.kql) | Sentinel | AADUserRiskEvents | Risk detections that someone dismissed for this user. The RiskDetail value was seen in one environment, so check it in yours. |
| [identity-risk-feedback-audit](identity-risk-feedback-audit.kql) | Sentinel | AuditLogs | Who dismissed the risk or marked the user as safe. |
| [hybrid-password-reset-by-actor](hybrid-password-reset-by-actor.kql) | Sentinel | SecurityEvent, AuditLogs | Many password resets by one person, in Active Directory or Entra ID. With password writeback one reset can appear in both, so do not add the two numbers together. |
| [windows-brute-force-by-account](windows-brute-force-by-account.kql) | Sentinel | SecurityEvent | Many wrong passwords for one account from one address. 30 in one hour is a starting value. Do not exclude domain controllers without checking, because they can pass on logons from other systems. |
| [mdi-repeat-alerts](mdi-repeat-alerts.kql) | Sentinel | SecurityAlert | Accounts or devices with several Defender for Identity brute force alerts in one hour. It counts alerts, not logon attempts. |
| [ip-cross-source-correlation](ip-cross-source-correlation.kql) | Sentinel | CommonSecurityLog, SigninLogs, AADNonInteractiveUserSignInLogs | One address in the firewall and in the sign-in logs. Remove a part if you do not collect that table. |
| [signin-follow-on](signin-follow-on.kql) | Sentinel | SigninLogs, AADNonInteractiveUserSignInLogs | All sign-ins of one user in the three days around failed logons. Look for a success from the same address. |
| [m365-audit-user-pivot](m365-audit-user-pivot.kql) | Sentinel | OfficeActivity | Microsoft 365 audit activity of one user. Opening a file does not prove that it was shared. |
| [identity-logon-timeline](identity-logon-timeline.kql) | XDR | IdentityLogonEvents | Logons of one user seen by Defender for Identity. For cloud sign-ins use the Entra ID sign-in tables. |
| [device-network-ioc](device-network-ioc.kql) | XDR | DeviceNetworkEvents | Devices that contacted one address. ActionType tells you if the connection succeeded or only was attempted. |
| [billable-ingestion-by-table](billable-ingestion-by-table.kql) | Sentinel | Usage | Billable volume per table for 30 days. It is an estimate of volume, not the invoice. |
| [dc-securityevent-volume](dc-securityevent-volume.kql) | Sentinel | SecurityEvent | Which events and servers create most of the SecurityEvent volume. |
| [analytics-rule-table-dependencies](analytics-rule-table-dependencies.kql) | Azure Resource Graph | resources | Run it in Azure Resource Graph Explorer, not in Logs. Lists the rules that read a table, before you filter the table or move it to cheaper storage. Tables used inside saved functions are not found. |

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
