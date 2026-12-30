# Persistence and suspicious configuration changes — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [registry-startup-review](registry-startup-review.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceRegistryEvents
- Interpretation: Startup registry changes are leads; correlate with process and installation activity.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [windows-persistence-events](windows-persistence-events.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: Event collection and policy determine coverage; review task/service creation events.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/persistence/README.md)
