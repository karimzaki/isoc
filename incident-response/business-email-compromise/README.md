# Business email compromise and mailbox abuse

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1114, T1098  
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

## Containment and escalation

Contain compromised accounts; remove verified malicious rules/forwarding/delegation and coordinate with finance and legal as applicable. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Confirm audit scope, account recovery and rule/permission removal; document mail or business impact. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [CloudAppEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table)
- [EmailEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
