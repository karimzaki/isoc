# A file left through the browser: was it allowed?

Data protection tools often report that a browser opened a file. That is not the same as an upload, and an upload is not the same as a leak. This page separates the three.

## What you may see

- An alert for browser access to a sensitive file
- Traffic to a file sharing or personal storage site at about the same time
- A user who says the transfer was for work

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Did the file leave? | Endpoint DLP activity, [device pivots](../hunting/data-exfiltration/device-network-and-file-pivots.kql), proxy logs | Opening a file is not an upload. Look for an upload event or sent bytes. |
| What was in it? | Sensitivity label and sensitive information types | How serious the case is |
| Was it allowed? | The data owner, not only the user | A business reason needs an approval |
| Where did it go? | Destination and account type | A partner site and a personal account are different risks |
| Is there more? | [Cloud file activity](../hunting/data-exfiltration/cloud-file-activity.kql), before and after the alert | One file or a pattern |

## How to decide

| If you find | Then |
|---|---|
| No upload | Close as expected activity and note the evidence |
| Upload, approved by the data owner | Close, and offer a safer way to share |
| Upload, not approved | Treat as a data incident. Involve privacy and legal |
| You cannot prove it either way | Say so. Do not write that no data left |

## What to do

1. Keep the file activity and network evidence.
2. Ask the user a neutral question: what was the task?
3. Ask the data owner about sensitivity and approval.
4. If it was not approved, ask the receiver to delete the file and confirm it in writing.
5. Close the gap: a DLP rule for that data type, and an approved sharing method.

## Lessons

- Opened, uploaded and leaked are three different findings.
- A clean antivirus scan says nothing about data loss.
- People use unsafe tools when the safe one is hard to find.

[Data exfiltration runbook](../incident-response/data-exfiltration/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
