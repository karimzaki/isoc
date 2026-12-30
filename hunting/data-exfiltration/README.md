# Suspicious downloads, uploads and cloud exfiltration — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [cloud-file-activity](cloud-file-activity.kql)

- Surface: Defender Advanced Hunting
- Required tables: CloudAppEvents
- Interpretation: Review observed activity types; not all actions are transfers or successful.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [device-network-and-file-pivots](device-network-and-file-pivots.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceFileEvents, DeviceNetworkEvents
- Interpretation: Temporal correlation is a lead, not proof a particular file was uploaded.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/data-exfiltration/README.md)
