# Domain controller attacks and suspicious directory replication — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [directory-access-review](directory-access-review.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4662 limited to the directory replication extended rights. Requires Directory Service Access auditing and a SACL. Domain controllers and the Entra Connect account replicate legitimately; validate each subject. **If your data collection rule does not collect event 4662, this query always returns nothing. That is missing data, not proof of safety.** In that case use the Defender for Identity alert for suspected DCSync.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [identity-directory-pivot](identity-directory-pivot.kql)

- Surface: Defender Advanced Hunting
- Required tables: IdentityDirectoryEvents
- Interpretation: Review identity directory operations around the incident; use exact action types from in-portal schema.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/directory-replication/README.md)
