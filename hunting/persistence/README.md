# Persistence and suspicious configuration changes — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [registry-startup-review](registry-startup-review.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceRegistryEvents
- Interpretation: Startup registry changes are leads; correlate with process and installation activity.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [windows-persistence-events](windows-persistence-events.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4697 = service installed, 4698 = task created, 4702 = task updated. Service and task detail is in the service columns or EventData. The Sentinel Common event set includes 4697 and 4702 but not 4698; add 4698 to the data collection rule or use All events.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/persistence/README.md)
