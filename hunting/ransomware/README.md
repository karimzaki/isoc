# Ransomware and destructive activity — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [file-activity-burst](file-activity-burst.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceFileEvents
- Interpretation: High file-change volume is a lead; installers, sync tools and backup agents can trigger it.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [suspected-device-processes](suspected-device-processes.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceProcessEvents
- Interpretation: Review process ancestry around encryption onset; do not run suspected files.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [recovery-inhibition-commands](recovery-inhibition-commands.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceProcessEvents
- Interpretation: Commands that delete shadow copies, backup catalogs or recovery options (T1490). Backup software and administrators can run some of these; check the parent process.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/ransomware/README.md)
