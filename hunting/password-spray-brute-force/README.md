# Password spray and brute force — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [entra-spray](entra-spray.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: Example thresholds are starting points, not production alert thresholds; 50126 is invalid credentials.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [windows-failed-logons](windows-failed-logons.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4625 failures with relevant substatus; IP may be unavailable or intermediary.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/password-spray-brute-force/README.md)
