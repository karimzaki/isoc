# Behind the alert: a remote access tool nobody approved

Defender blocks a phishing file, so the alert looks finished. The same device timeline also shows a remote access tool with active connections, and no alert for it.

## What you may see

- A blocked phishing alert on a computer
- A remote access program such as a remote support tool in the timeline
- The user or the service desk does not know why it is there

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Is the tool approved? | The approved software list and the service desk | Many of these tools are legal, so antivirus may not alert |
| When was it installed, and by whom? | Install event 7045, uninstall registry key, parent process | User, support or attacker |
| Did someone connect in? | The tool's own logs, and [device connections](../hunting/command-and-control/outbound-device-connections.kql) | Installed and used are different risks |
| Does it start by itself? | [Persistence events](../hunting/persistence/windows-persistence-events.kql) | A service gives lasting access |
| Where else is it? | Software inventory, for all devices | One computer or many |

## How to decide

| If you find | Then |
|---|---|
| Approved tool, known support session | Record it and close |
| Not approved, installed by the user, no session | Remove it and explain the rule |
| Unknown installer or unknown session | Treat as unauthorized access. Isolate the device |

## What to do

1. Isolate the device. Keep it switched on and collect the evidence before cleaning.
2. Revoke sessions and check MFA methods, inbox rules and consents.
3. Search all devices for the same tool.
4. Rebuild the device after the evidence is safe.
5. Allow one approved support tool and block the others.

## Lessons

- An alert tells you where to start. It does not tell you where to stop.
- A blocked file is finished work. Activity without an alert may not be.

[Remote access tools runbook](../incident-response/remote-access-tools/README.md) · [Ready rule: unapproved-remote-access-tool](../detections/unapproved-remote-access-tool.kql)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
