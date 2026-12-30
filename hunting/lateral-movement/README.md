# Lateral movement — RDP, SMB and remote logons — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [rare-rdp](rare-rdp.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: New account, host and IP combinations; rare does not mean malicious.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [remote-logon-pivot](remote-logon-pivot.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceLogonEvents
- Interpretation: Successful and failed logons on a selected device; validate exact LogonType values in the portal.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/lateral-movement/README.md)
