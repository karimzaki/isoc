# Business email compromise and mailbox abuse — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [mailbox-audit-pivot](mailbox-audit-pivot.kql)

- Surface: Defender Advanced Hunting
- Required tables: CloudAppEvents
- Interpretation: Review observed operations, including mailbox changes; confirm details in audit records.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [outbound-email-scope](outbound-email-scope.kql)

- Surface: Defender Advanced Hunting
- Required tables: EmailEvents
- Interpretation: Review messages attributed to the selected sender; verify spoofing and submission evidence separately.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [inbox-rule-and-forwarding-changes](inbox-rule-and-forwarding-changes.kql)

- Surface: Defender Advanced Hunting
- Required tables: CloudAppEvents
- Interpretation: Inbox rules, mailbox forwarding, permissions and transport rules. Read RawEventData for the destination address and rule conditions.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/business-email-compromise/README.md)
