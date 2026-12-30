# SOC scenarios

Ten situations that many security teams meet. Each page gives the signs, the checks, how to decide, what to do, and the lesson. Use them for training or during a live alert.

They are general examples. They do not describe a specific organization or person.

| Scenario | The question it answers | Runbook |
|---|---|---|
| [Email failed authentication and still arrived](failed-email-authentication-delivered.md) | Why was it delivered? | [Open](../incident-response/phishing-email/README.md) |
| [Password was reset, but the old one still works](reset-password-not-synced.md) | Did the new password reach the cloud? | [Open](../incident-response/password-spray-brute-force/README.md) |
| [Risk alert after a password change](identity-risk-password.md) | Repair, or part of the attack? | [Open](../incident-response/identity-compromise/README.md) |
| [Alert title names the wrong attack](spray-mislabelled-as-exploit.md) | What does the rule really test? | [Open](../incident-response/password-spray-brute-force/README.md) |
| [Failed logons from your own servers](failed-logon-noise.md) | Old saved password, or an attack? | [Open](../incident-response/password-spray-brute-force/README.md) |
| [The same bad IP address every day](recurring-ti-indicator.md) | Repair the rule or switch it off? | [Open](../incident-response/ioc-threat-intelligence/README.md) |
| [User at home, sign-in from another country](home-network-foreign-egress.md) | Laptop, network or stolen session? | [Open](../incident-response/identity-compromise/README.md) |
| [Risky sign-in from a personal VPN](personal-vpn-risky-sign-in.md) | When can I close it? | [Open](../incident-response/identity-compromise/README.md) |
| [Remote access tool nobody approved](unauthorized-remote-access-tool.md) | What else is on the timeline? | [Open](../incident-response/remote-access-tools/README.md) |
| [A file left through the browser](browser-file-transfer.md) | Opened, uploaded or leaked? | [Open](../incident-response/data-exfiltration/README.md) |

## Data protection design

- [When an employee leaves](employee-departure-monitoring.md): how HR, security and data owners work together.

## Use a scenario for training

1. Read only *What you may see*.
2. Write down your first three checks.
3. Compare them with the page.
4. Agree how your team would close it, using the [closure standard](../case-management/closure-standard.md).

[Case workflow](../case-management/README.md) · [Templates](../case-management/templates.md) · [Repository home](../README.md)
