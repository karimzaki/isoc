# A risk alert after a password change

Entra ID Protection marks a user as risky soon after a password change. The change may be the repair, or it may be part of the attack.

## What you may see

- A risky user or risky sign-in soon after a password change
- The user does not recognize the activity
- Someone wants to dismiss the risk to close the alert

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Who changed the password? | [Directory changes](../hunting/privilege-password-changes/entra-directory-changes.kql) | The user, an administrator or an unknown session |
| Did the risky sign-in succeed? | [Interactive](../hunting/identity-compromise/interactive-signins.kql) and [non-interactive](../hunting/identity-compromise/noninteractive-signins.kql) sign-ins | Blocked, stopped at MFA, or successful |
| Which policy applied? | Conditional Access tab of the sign-in | Whether a risk policy acted |
| What changed after it? | MFA methods, inbox rules, application consents | Signs that an attacker stayed |
| In a hybrid company, did the new password reach the cloud? | Password date in Entra ID | An old password may still work. See [this scenario](reset-password-not-synced.md) |

## How to decide

| If you find | Then |
|---|---|
| Known user, known device, no other change | Dismiss the risk and write the reason |
| The password was right, but MFA stopped it | The password is exposed. Reset it |
| Success from an unknown source | Confirm the user as compromised and start containment |

## What to do

1. Revoke sessions.
2. Reset the password. Check that the cloud password date is new.
3. Review MFA methods with the user.
4. Remove unknown inbox rules and consents.
5. Use a banned password list, on-premises too, with Entra Password Protection.

## Lessons

- Dismissing a risk does not make it safe. It only removes the flag.
- Password strength, sign-in result and policy result are three separate checks.

[Identity compromise runbook](../incident-response/identity-compromise/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
