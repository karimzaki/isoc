# Phishing, malicious links and attachments — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [message-delivery](message-delivery.kql)

- Surface: Defender Advanced Hunting
- Required tables: EmailEvents
- Interpretation: Review delivery action and location; correlate per recipient.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [click-and-remediation](click-and-remediation.kql)

- Surface: Defender Advanced Hunting
- Required tables: UrlClickEvents, EmailPostDeliveryEvents
- Interpretation: Click-through and remediation rows are distinct events; validate actual access and outcome.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/phishing-email/README.md)
