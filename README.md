# Integrated Security Operations (iSOC)

Runbooks, KQL and practical scenarios for security teams that use Microsoft Defender XDR, Microsoft Sentinel and Entra ID. I keep it as a reference for SOC analysts.

The scenarios are general examples. There is no customer data here: no real users, devices, tenant IDs, addresses or evidence. Every input value is a placeholder.

**New here?** Open the runbook that matches your alert, follow its steps, and run the KQL linked beside it. Then use the case template to record what you found.

## Portfolio and publishing

- [Project and concept showcase](portfolio/README.md) — curated project briefs, WordPress article outlines and LinkedIn descriptions.
- [Master portfolio catalog](https://github.com/karimzaki/Security-Architecture/blob/main/portfolio/catalog.md) — cross-repository project index and publication workflow.

Technical resources remain the source of truth. Portfolio entries are drafts for review, not claims of public release or production validation.

## Investigation catalog

| Runbook | Initial priority (adjust to impact) | Queries |
|---|---|---|
| [Lateral movement: RDP, SMB and remote logons](incident-response/lateral-movement/README.md) | High | [KQL](hunting/lateral-movement/README.md) |
| [Ransomware and destructive activity](incident-response/ransomware/README.md) | Critical | [KQL](hunting/ransomware/README.md) |
| [Malware, suspicious file and execution](incident-response/malware/README.md) | High | [KQL](hunting/malware/README.md) |
| [Phishing, malicious links and attachments](incident-response/phishing-email/README.md) | High | [KQL](hunting/phishing-email/README.md) |
| [Password spray and brute force](incident-response/password-spray-brute-force/README.md) | High | [KQL](hunting/password-spray-brute-force/README.md) |
| [Compromised identity, risky sign-in and impossible travel](incident-response/identity-compromise/README.md) | High | [KQL](hunting/identity-compromise/README.md) |
| [Suspicious downloads, uploads and cloud exfiltration](incident-response/data-exfiltration/README.md) | High | [KQL](hunting/data-exfiltration/README.md) |
| [Privileged changes and abnormal password resets](incident-response/privilege-password-changes/README.md) | High | [KQL](hunting/privilege-password-changes/README.md) |
| [Malicious IP and threat-intelligence correlation](incident-response/ioc-threat-intelligence/README.md) | Medium to high | [KQL](hunting/ioc-threat-intelligence/README.md) |
| [Persistence and suspicious configuration changes](incident-response/persistence/README.md) | High | [KQL](hunting/persistence/README.md) |
| [Command and control and suspicious outbound connections](incident-response/command-and-control/README.md) | High | [KQL](hunting/command-and-control/README.md) |
| [Business email compromise and mailbox abuse](incident-response/business-email-compromise/README.md) | High | [KQL](hunting/business-email-compromise/README.md) |
| [Domain controller attacks and suspicious directory replication](incident-response/directory-replication/README.md) | Critical | [KQL](hunting/directory-replication/README.md) |
| [Unauthorized remote access tools](incident-response/remote-access-tools/README.md) | High | [KQL](hunting/remote-access-tools/README.md) |
| [False positives, benign activity and detection tuning](incident-response/false-positive-and-tuning/README.md) | As assigned | [KQL](hunting/false-positive-and-tuning/README.md) |
| [Insider risk and Purview data security](incident-response/insider-risk/README.md) | Risk-based | [KQL](hunting/insider-risk/README.md) |

## Extended case-support queries and integrations

- [Purview Insider Risk / XDR / Sentinel integration](integrations/insider-risk/README.md)
- [Sentinel case-support and operational queries](hunting/sentinel-case-support/README.md)
- [Departure monitoring scenario](case-studies/employee-departure-monitoring.md)

## SecOps team design and governance

- [Operating model and functional roles](secops-team/README.md)
- [Responsibility matrix and delegated decision authority](secops-team/raci-and-authority.md)
- [Incident lifecycle and escalation](secops-team/escalation-operations.md)
- [Staffing and capability development](secops-team/staffing-and-roadmap.md)
- [Service quality and performance measures](secops-team/metrics.md)

## Case studies and analyst workflow

- [SOC scenarios](case-studies/README.md)
- [Case handling and task ownership SOP](case-management/README.md)
- [Closure and approval standard](case-management/closure-standard.md)
- [Case and task templates](case-management/templates.md)

## Operational standards

- [Investigation and evidence handling](incident-response/README.md)
- [KQL usage and validation](hunting/README.md)
- [Case reporting template](reporting/case-template.md)
- [Detection tuning, change control and candidate rules](detections/README.md)

Use read-only hunting first. Containment and production changes must remain within documented delegated authority; consult the [decision matrix](secops-team/raci-and-authority.md) and escalate material decisions. Keep live evidence in the authorized incident management system, not this repository. All queries are parser-checked against the published Microsoft schema but have not been run on live telemetry. Validate data coverage and action values before use. References: [Microsoft Defender XDR](https://learn.microsoft.com/defender-xdr/), [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/), [Microsoft security operations](https://learn.microsoft.com/security/operations/).
