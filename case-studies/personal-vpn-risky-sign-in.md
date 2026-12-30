# A risky sign-in from a personal VPN

Many people use a VPN on their own phone or computer. To Entra ID, it looks like a sign-in from an unknown place.

## What you may see

- Unfamiliar sign-in properties or an anonymous IP address
- A personal device that is not enrolled
- The user says "I use a VPN"

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Did it succeed? | Sign-in result and Conditional Access result | A blocked sign-in needs less work |
| Do the logs support the user? | Same device type, application and hours as before | A statement alone is not evidence |
| Was data opened from that address? | Audit logs for mail and files | Whether there is any impact |
| What did automation do already? | Risk policy result and risk state | Avoid doing the same step twice |

## How to decide

| If you find | Then |
|---|---|
| VPN confirmed, logs agree, no access | Close as expected activity |
| User does not know the sign-in | Treat the password as exposed |
| Access to data from an unknown address | Start the identity runbook |

## What to do

1. Confirm with the user through a known channel, not by replying to the suspicious message.
2. Update the risk state and write the reason.
3. Explain the rule for VPN use on personal devices.
4. Let the risk policy do the work. Blocking one VPN address does not last.

## Lessons

- Choose actions that fit the device. You cannot isolate a phone that is not onboarded.
- The alert was correct and the activity was harmless. That is not a false positive.

[Identity compromise runbook](../incident-response/identity-compromise/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
