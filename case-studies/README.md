# Anonymized SOC case studies

These learning cases are based on prior investigation or analytic review patterns, intentionally generalized. No customer identifiers, users, actual file names, IPs, domains, dates, devices, evidence exports or incident IDs are retained. Reported observations are distinguished from proposed investigation steps. Historical disposition is not invented; where evidence is incomplete, closure is explicitly conditional.

| Case | Source type | Runbook |
|---|---|---|
| [Suspicious browser file activity and external transfer](browser-file-transfer.md) | Anonymized reconstruction from prior incident review | [KQL and runbook](../incident-response/data-exfiltration/README.md) |
| [Identity risk following a password change](identity-risk-password.md) | Anonymized reconstruction from prior identity incident review | [KQL and runbook](../incident-response/identity-compromise/README.md) |
| [Recurring threat-intelligence IP matches](recurring-ti-indicator.md) | Based on the review of an alert rule. Details are changed, and no intrusion was confirmed.| [KQL and runbook](../incident-response/ioc-threat-intelligence/README.md) |
| [Repeated failed logons involving internal authentication systems](failed-logon-noise.md) | Based on the review of an alert rule. Details are changed, and no intrusion was confirmed.| [KQL and runbook](../incident-response/password-spray-brute-force/README.md) |
| [Password reset that never reached the cloud](reset-password-not-synced.md) | Completed investigation; formal closure not retained | [Password spray](../incident-response/password-spray-brute-force/README.md) |
| [Password spray raised as a software exploit alert](spray-mislabelled-as-exploit.md) | Completed investigation; blocked, no impact | [Password spray](../incident-response/password-spray-brute-force/README.md) |
| [Unauthorized remote access tool](unauthorized-remote-access-tool.md) | Confirmed incident; final evidence not retained | [Remote access tools](../incident-response/remote-access-tools/README.md) |
| [Foreign sign-ins caused by a home network](home-network-foreign-egress.md) | Completed investigation; benign | [Identity](../incident-response/identity-compromise/README.md) |
| [Risky sign-in caused by a personal VPN](personal-vpn-risky-sign-in.md) | Completed investigation; benign | [Identity](../incident-response/identity-compromise/README.md) |
| [Email delivered after failing authentication](failed-email-authentication-delivered.md) | Completed investigation; control required | [Phishing](../incident-response/phishing-email/README.md) |

Use the [case handling SOP](../case-management/README.md), [closure standard](../case-management/closure-standard.md), and [case/task templates](../case-management/templates.md) in each exercise. All task owners are role placeholders; no actions here represent assignments in a real SOC.

## Implementation scenario (not an incident outcome)

- [Employee departure and risk-based data protection](employee-departure-monitoring.md): a design, not a confirmed insider incident.
