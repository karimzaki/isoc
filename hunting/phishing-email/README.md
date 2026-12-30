# Phishing, malicious links and attachments — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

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

## [attachment-hash-scope](attachment-hash-scope.kql)

- Surface: Defender Advanced Hunting
- Required tables: EmailAttachmentInfo, EmailEvents
- Interpretation: Finds which mailboxes received an attachment. Zero rows can mean the file arrived through a personal mailbox or another channel that Defender for Office 365 does not inspect.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [failed-authentication-delivered](failed-authentication-delivered.kql)

- Surface: Defender Advanced Hunting
- Required tables: EmailEvents
- Interpretation: Inbound mail delivered although DMARC failed. Expected for legitimate senders with weak records; review sender, volume and display name before acting.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/phishing-email/README.md)
