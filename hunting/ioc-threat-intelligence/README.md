# Malicious IP and threat-intelligence correlation — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [ip-signin-pivot](ip-signin-pivot.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: Assess sign-in result, application and policy context for the IP.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [ip-endpoint-pivot](ip-endpoint-pivot.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceNetworkEvents
- Interpretation: Inspect initiating process and connection event; no automatic attribution.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/ioc-threat-intelligence/README.md)
