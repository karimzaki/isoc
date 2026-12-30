# Compromised identity, risky sign-in and impossible travel

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1078  
**Trigger:** Risky user/sign-in, anomalous location, unusual authentication or unexpected MFA.

## Investigation

1. Review interactive and non-interactive authentication outcomes, correlation IDs, risk state, device and app.
2. Separate policy result from authentication and resource access; compare confirmed VPN/proxy egress and user report.
3. Check authentication method changes, token/session activity, cloud actions and other affected identities.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [interactive-signins](../../hunting/identity-compromise/interactive-signins.kql) | Sentinel | SigninLogs |
| [noninteractive-signins](../../hunting/identity-compromise/noninteractive-signins.kql) | Sentinel | AADNonInteractiveUserSignInLogs |
| [entra-signins-xdr](../../hunting/identity-compromise/entra-signins-xdr.kql) | XDR | EntraIdSignInEvents |

## Containment and escalation

When compromise is supported, revoke sessions, reset credentials securely, review MFA and enforce appropriate access controls; coordinate with identity owners. Obtain incident lead approval and verify response outcomes.

## Hybrid credential containment

For a synchronized user, Active Directory is the source of authority. Work in this order and verify each step.

1. Disable the account in Active Directory, then in Entra ID. A cloud-only disable can be reverted by the next sync.
2. Revoke Entra sessions.
3. Reset the password in Active Directory with **User must change password at next logon** cleared. By default Entra Connect does not synchronize a temporary password, so the previous password can remain valid in the cloud.
4. Run a delta sync and confirm that `LastPasswordChangeDateTime` in Entra ID is later than the reset.
5. Review MFA methods, inbox rules, app consents and registered devices.
6. Re-enable the account only with MFA enforced and the user verified.

```powershell
# <SAM_ACCOUNT_NAME> and <USER_UPN> are placeholders. Requires delegated approval.
Disable-ADAccount -Identity <SAM_ACCOUNT_NAME>
Update-MgUser -UserId <USER_UPN> -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId <USER_UPN>

$NewPassword = Read-Host -AsSecureString
Set-ADAccountPassword -Identity <SAM_ACCOUNT_NAME> -Reset -NewPassword $NewPassword
Set-ADUser -Identity <SAM_ACCOUNT_NAME> -ChangePasswordAtLogon $false
Start-ADSyncSyncCycle -PolicyType Delta   # on the Entra Connect server

Get-MgUser -UserId <USER_UPN> -Property LastPasswordChangeDateTime,AccountEnabled |
  Select-Object LastPasswordChangeDateTime,AccountEnabled
```

If temporary passwords are required, `UserForcePasswordChangeOnLogonEnabled` lets them synchronize. Microsoft advises using it only with self-service password reset and password writeback enabled.

## Closure criteria

Explain risk and sign-in outcomes independently; verify containment and downstream activity, including that a reset password reached Entra ID. Dismissed risk is not proof of benign activity. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [Revoke user access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)
- [Password hash synchronization](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-password-hash-synchronization)
- [EntraIdSignInEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-entraidsigninevents-table)
- [SigninLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)
- [AADNonInteractiveUserSignInLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadnoninteractiveusersigninlogs)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Identity/AD owner | Validate sign-in/risk, resource activity and approved containment outcomes. |
| Incident coordinator / SecOps lead | Escalate successful suspicious access, token misuse or privileged account risk. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
