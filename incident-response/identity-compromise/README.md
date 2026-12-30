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

## Containment and escalation

When compromise is supported, revoke sessions, reset credentials securely, review MFA and enforce appropriate access controls; coordinate with identity owners. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Explain risk and sign-in outcomes independently; verify containment and downstream activity. Dismissed risk is not proof of benign activity. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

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
