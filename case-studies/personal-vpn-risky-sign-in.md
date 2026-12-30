# Risky sign-in caused by a personal VPN

**Source type:** Anonymized reconstruction from a completed investigation. Anonymized learning reference; not a copy of the original incident record.

## What was reported

Entra ID Protection raised an unfamiliar sign-in risk from an unapproved location. The device was personal and protected by app protection policies, not enrolled or onboarded to endpoint detection.

## Evidence

The risk policy acted before an administrator confirmed the event. Access was blocked before any resource was reached. The user confirmed using a personal VPN. No access from the address was found in collaboration logs.

## Response actions reviewed

| Proposed action | Decision | Reason |
|---|---|---|
| Disable the account | Not required | Automated remediation had already acted and was verified |
| Isolate and rebuild the device | Not applicable | Personal device with no endpoint sensor |
| Contact the user | Done | Confirmed VPN use |
| Block the source address | Done | Low lasting value; VPN addresses are shared and change |
| Check for data access from the address | Done | None found |
| Remove MFA methods | Not required | No evidence of compromise |

## Closure

**Verdict:** Recorded by the team as a false positive. The detection was accurate, so *Informational, expected activity* fits the [closure standard](../case-management/closure-standard.md) better.  
**Required before closing:** user confirmation supported by logs, no resource access, risk state updated with a reason.  
**Recorded state:** actions completed and reported.

## Lessons learned

- Match actions to the device type. Isolation needs an onboarded device.
- A user statement needs log support before closure.
- Check what automation has already done before repeating it.

[Identity runbook](../incident-response/identity-compromise/README.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
