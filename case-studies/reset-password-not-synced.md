# Password reset that never reached the cloud

**Source type:** Anonymized reconstruction from a completed investigation. Anonymized learning reference; not a copy of the original incident record.

## What was reported

An account was under password spray. An administrator reset its password on-premises. Hours later, the sign-in log showed one attempt with the correct password.

## Evidence

| Observation | Meaning |
|---|---|
| Password step succeeded, final result 50053 | The password was correct, but Smart Lockout stopped the sign-in. No session was issued. |
| `LastPasswordChangeDateTime` in Entra ID was older than the reset | The cloud still held the previous password. |
| The reset used **User must change password at next logon** | The administrator confirmed this. Entra Connect does not synchronize temporary passwords by default. |
| The user had not yet signed in on-premises | No permanent password existed to synchronize. |
| Later attempts returned an invalid password | The attacker was still guessing and may not have known the earlier match. |

## What misled the investigation

- **Mixed time zones.** One export column was local time and a nested field was UTC. The first timeline put the correct guess on the wrong side of the reset. Convert everything to UTC before drawing a conclusion.
- **Missing Conditional Access result.** The policy showed *not applied*, which first looked like missing MFA. MFA was enforced; Conditional Access had not been reached because the sign-in stopped at lockout.

## Root cause

The reset created a temporary password that did not synchronize. The exposed password stayed valid in Entra ID until a synchronized reset replaced it.

## Resolution

1. Disable the account in Active Directory, synchronize, and revoke sessions.
2. Reset again with the change-at-next-logon option cleared.
3. Confirm the new timestamp in Entra ID before re-enabling the account.
4. Confirm MFA, then hand over the password in person.
5. Investigate how the earlier password was exposed.

The order is now in [hybrid credential containment](../incident-response/identity-compromise/README.md#hybrid-credential-containment).

## Closure

**Verdict:** True positive. Password exposed, access not gained.  
**Required before closing:** verified cloud password timestamp, no result 0 from unfamiliar sources since the previous password was set, sessions revoked, MFA confirmed.  
**Recorded state:** root cause confirmed by the administrator and reported to management. The source of the exposed password and formal closure are not in the retained record.

## Lessons learned

- A reset is complete when Entra ID shows it, not when Active Directory accepts it.
- A blocked sign-in can still reveal an exposed password. Run [correct-password-not-completed](../hunting/password-spray-brute-force/correct-password-not-completed.kql) across the tenant.
- Forced periodic changes encourage predictable increments. Prefer a banned password list and change on evidence of compromise.

[Password spray runbook](../incident-response/password-spray-brute-force/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
