# Investigation KQL catalog

Each scenario contains independent read-only KQL files. Copy only the selected file, replace `<PLACEHOLDERS>` within the investigation environment, and set the UTC time range to the incident. Defaults are relative windows and may be changed. Never commit live input values or query output.

- **XDR:** Microsoft Defender portal > Advanced Hunting; requires appropriate workload licensing, RBAC and telemetry. Uses Timestamp.
- **Sentinel:** Microsoft Sentinel workspace Logs/Hunting; requires connected/retained tables. Uses TimeGenerated. In the unified Defender portal, verify accessible workspace and data source. Microsoft Sentinel support in the Azure portal ends after March 31, 2027; use the Defender portal.
- **Event collection:** `SecurityEvent` holds only what the data collection rule collects. Check each required event ID against the [Sentinel event set reference](https://learn.microsoft.com/azure/sentinel/windows-security-event-id-reference) before relying on a query.
- Run a basic table count/availability check for the same time window before interpreting no matches; confirm event type names via built-in schema. A query with multiple tables requires all named tables. Investigative results are not production custom detections; validate schema and thresholds and review entity mappings and required rule outputs before deployment.
- All queries pass the Kusto language parser against columns published on Microsoft Learn (December 2026), except the Azure Resource Graph query, which the parser does not cover. None has been run on live telemetry; `ActionType` values and JSON field names still need checking in the portal schema. Zero hits only describe the covered data and window.

- [Lateral movement — RDP, SMB and remote logons](lateral-movement/README.md)
- [Ransomware and destructive activity](ransomware/README.md)
- [Malware, suspicious file and execution](malware/README.md)
- [Phishing, malicious links and attachments](phishing-email/README.md)
- [Password spray and brute force](password-spray-brute-force/README.md)
- [Compromised identity, risky sign-in and impossible travel](identity-compromise/README.md)
- [Suspicious downloads, uploads and cloud exfiltration](data-exfiltration/README.md)
- [Privileged changes and abnormal password resets](privilege-password-changes/README.md)
- [Malicious IP and threat-intelligence correlation](ioc-threat-intelligence/README.md)
- [Persistence and suspicious configuration changes](persistence/README.md)
- [Command and control and suspicious outbound connections](command-and-control/README.md)
- [Business email compromise and mailbox abuse](business-email-compromise/README.md)
- [Domain controller attacks and suspicious directory replication](directory-replication/README.md)
- [Unauthorized remote access tools](remote-access-tools/README.md)
- [False positives, benign activity and detection tuning](false-positive-and-tuning/README.md)

[Defender schema](https://learn.microsoft.com/defender-xdr/advanced-hunting-schema-tables) · [Azure Monitor tables](https://learn.microsoft.com/azure/azure-monitor/reference/tables/)

## Additional libraries

- [Insider risk investigation queries](insider-risk/README.md)
- [Sentinel case support and cross-source operational queries](sentinel-case-support/README.md)
