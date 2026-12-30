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
| [attachment-hash-scope](../../hunting/phishing-email/attachment-hash-scope.kql) | XDR | EmailAttachmentInfo, EmailEvents |
| [failed-authentication-delivered](../../hunting/phishing-email/failed-authentication-delivered.kql) | XDR | EmailEvents |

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

## Case task ownership, escalation and closure

| Role | Required task / evidence |
|---|---|
| Triage analyst | Qualify detection, assign priority and case owner; record source, UTC window and affected scope. |
| Investigator (case owner) | Run linked queries, establish timeline, impact, verdict and evidence gaps. |
| Messaging owner + identity owner | Verify delivery, clicks, remediation and identity or endpoint follow-on. |
| Incident coordinator / SecOps lead | Escalate credential submission, malicious execution or material recipient impact. Track decision, delegated authority and acknowledgements. |
| Assigned case owner | Verify closure gates and submit classification, determination and evidence for required approval. |

**Closure authority:** follow [closure standard](../../case-management/closure-standard.md). Assigned case owner records closure after required reviewer approval and verified technical outcomes. Critical cases require coordinator alignment, SecOps lead operational approval and delegated residual-risk acceptance where applicable. Do not close unresolved material threats solely to meet a metric.

[Case handling and task SOP](../../case-management/README.md) · [Task templates](../../case-management/templates.md)
