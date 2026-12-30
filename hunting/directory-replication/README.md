# Domain controller attacks and suspicious directory replication — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [directory-access-review](directory-access-review.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4662 candidates require auditing/SACL coverage and event detail validation; not a DCSync detector.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [identity-directory-pivot](identity-directory-pivot.kql)

- Surface: Defender Advanced Hunting
- Required tables: IdentityDirectoryEvents
- Interpretation: Review identity directory operations around the incident; use exact action types from in-portal schema.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/directory-replication/README.md)
