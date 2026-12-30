# Business email compromise and mailbox abuse

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1114.003, T1098.002, T1564.008  
**Trigger:** Suspicious inbox rule, forwarding, unexpected mail or payment manipulation.

## Investigation

1. Correlate mailbox audit activity, sign-ins and sent messages with business approval.
2. Review forwarding, rules, delegates, app consent and external recipients; check for account persistence.
3. Verify payment or data requests out of band with business owners; preserve messages and audit evidence.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [mailbox-audit-pivot](../../hunting/business-email-compromise/mailbox-audit-pivot.kql) | XDR | CloudAppEvents |
| [outbound-email-scope](../../hunting/business-email-compromise/outbound-email-scope.kql) | XDR | EmailEvents |
| [inbox-rule-and-forwarding-changes](../../hunting/business-email-compromise/inbox-rule-and-forwarding-changes.kql) | XDR | CloudAppEvents |

## Containment and escalation

Contain compromised accounts; remove verified malicious rules/forwarding/delegation and coordinate with finance and legal as applicable. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Confirm audit scope, account recovery and rule/permission removal; document mail or business impact. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [CloudAppEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table)
- [EmailEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Messaging + identity + affected business owner | Verify mailbox rule/consent changes, message scope, business impact and remediation. |
| Incident coordinator / SecOps lead | Escalate payment risk, confirmed compromise or sensitive data exposure. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
