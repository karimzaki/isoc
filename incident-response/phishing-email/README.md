# Phishing, malicious links and attachments

**Initial priority:** High (adjust to confirmed impact)  
**MITRE ATT&CK:** T1566  
**Trigger:** Phishing alert, suspicious message, reported email or malicious URL.

## Investigation

1. Use NetworkMessageId and recipient to establish delivery, quarantine or removal; do not open suspicious links.
2. Correlate Safe Links click outcome, attachments and post-delivery remediation; clicks are not proof of credential submission.
3. Scope related recipients, sign-ins, endpoint execution and mailbox actions.

## Read-only KQL

| Query | Surface | Required tables |
|---|---|---|
| [message-delivery](../../hunting/phishing-email/message-delivery.kql) | XDR | EmailEvents |
| [click-and-remediation](../../hunting/phishing-email/click-and-remediation.kql) | XDR | UrlClickEvents, EmailPostDeliveryEvents |

## Containment and escalation

Remove malicious mail through approved actions; block confirmed indicators where appropriate and respond to compromised accounts. Obtain incident lead approval and verify response outcomes.

## Closure criteria

Scope affected recipients; verify removal or block and evaluate clicks, credential exposure and endpoint follow-on. Record verdict, confidence, evidence and coverage limitations. Never infer a clean outcome solely from no query results.

## References

- [EmailEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table)
- [UrlClickEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-urlclickevents-table)
- [EmailPostDeliveryEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailpostdeliveryevents-table)
- [Microsoft phishing investigation](https://learn.microsoft.com/security/operations/incident-response-playbook-phishing)

[General workflow](../README.md) · [Case template](../../reporting/case-template.md)
