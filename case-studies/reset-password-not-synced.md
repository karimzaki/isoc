# The password was reset, but the old one still works

In a hybrid company, a reset in Active Directory does not always reach Entra ID. During an attack, that leaves the exposed password active in the cloud.

## What you may see

- A user is under password attack and the password was reset on-premises
- A later cloud sign-in shows that the password was correct
- The sign-in still fails with 50053, because Smart Lockout or a block of the address stopped it

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Did the cloud get the new password? | `LastPasswordChangeDateTime` in Entra ID | It must be newer than the reset |
| How was the reset done? | Ask about **User must change password at next logon** | That option makes a temporary password. By default it is not synchronized |
| Did anyone enter? | Result 0 from unknown sources, and MFA interruptions | Exposed password or compromised account |
| Who else is affected? | [correct-password-not-completed](../hunting/password-spray-brute-force/correct-password-not-completed.kql) | Other users with exposed passwords |

## How to decide

| If you find | Then |
|---|---|
| The cloud date is older than the reset | The old password may still work. Reset again |
| The right password was used, but no session was issued | The password is exposed. The account was not entered |
| Any success from an unknown source | Start full account containment |

## What to do

1. Disable the account in Active Directory, synchronize, and revoke sessions.
2. Reset again with the change-at-next-logon option cleared.
3. Check the new date in Entra ID before you enable the account.
4. Check MFA methods, and give the password to the user in person.
5. Look for the reason the password was known.

## Lessons

- A reset is complete when Entra ID shows it.
- Convert all times to UTC before you build a timeline.
- Conditional Access *not applied* on a failed sign-in is normal. The sign-in stopped before the policy.

[Password spray runbook](../incident-response/password-spray-brute-force/README.md) · [Full explanation](https://github.com/karimzaki/microsoft-entra-id/blob/main/hybrid-identity/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
