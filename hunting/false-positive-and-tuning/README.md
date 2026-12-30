# False positives, benign activity and detection tuning — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [alert-evidence-review](alert-evidence-review.kql)

- Surface: Defender Advanced Hunting
- Required tables: AlertInfo, AlertEvidence
- Interpretation: Correlate alert with its evidence; one alert can have multiple evidence rows.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [repeated-alerts](repeated-alerts.kql)

- Surface: Defender Advanced Hunting
- Required tables: AlertInfo
- Interpretation: Find recurring alert titles by source and severity, then sample underlying events before tuning.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/false-positive-and-tuning/README.md)
