# Phishing alert that exposed an unauthorized remote access tool

**Source type:** Anonymized reconstruction from an incident investigation; final evidence was still being collected. Anonymized learning reference; not a copy of the original incident record.

## What was reported

Defender blocked three HTML phishing files on the device of a high-value user. The timeline also showed a remote access tool with outbound and inbound connections. The user did not recognize it.

## Evidence

| Observation | Assessment |
|---|---|
| Phishing files detected and prevented | Contained, but not the main risk |
| Files sat in a retired mail app's attachment folder | They arrived as email attachments; the app re-synced them, which explains repeat detections |
| Remote access tool active and not recognized by the user | Unauthorized remote access; priority raised |
| Tool connected shortly after the device woke | Consistent with an installed service that starts automatically |
| Files flagged as possibly packed | Path and naming matched a phone backup; likely benign once the writing process was verified |
| Service queries and password policy commands as SYSTEM | Likely operating system or agent activity; parent process needed to confirm |

## What misled the investigation

- **The alert title.** The prevented phishing files drew attention first. The unalerted tool mattered more.
- **Volume.** Hundreds of rows were routine system activity. Filtering on children of the tool, and on unusual parent processes, reduced the noise.
- **Hash blocking.** Blocking hashes of files already detected adds little. Finding the delivery mailbox and other recipients adds more.

## Resolution

| Security team | Service desk |
|---|---|
| Isolate the device and collect evidence before cleanup | Give the user a replacement device; keep the original powered on |
| Contain the identity and review MFA methods, inbox rules and consents | Re-register MFA with the user in person |
| Identify the installer, install time and any file transfers | Reimage after evidence release |
| Scope the tool and phishing files across the tenant | Remove the retired mail app |
| Block unapproved remote access tools | Confirm the approved support tool with users |

## Closure

**Verdict:** True positive, unauthorized remote access.  
**Required before closing:** installer and session evidence reviewed or recorded as a gap, delivery mailbox identified, identity checks clean, device rebuilt.  
**Recorded state:** verdict and containment plan agreed. The installer, delivery mailbox and formal closure are not in the retained record.

## Lessons learned

- Review the full device timeline around an alert, including activity with no alert.
- A personal phone backup on a corporate device raises the impact of any remote access. Record it as a separate data governance issue.
- If installation predates hunting retention, use the uninstall registry key, System log event 7045 and the tool's own logs.

[Runbook](../incident-response/remote-access-tools/README.md) · [Candidate detection](../detections/unapproved-remote-access-tool.kql)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
