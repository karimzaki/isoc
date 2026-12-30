# Command and control and suspicious outbound connections — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [outbound-device-connections](outbound-device-connections.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceNetworkEvents
- Interpretation: Summarizes observed destinations, not byte transfer or proof of C2.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [destination-prevalence](destination-prevalence.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceNetworkEvents
- Interpretation: Identify hosts and process variants contacting the same destination.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/command-and-control/README.md)
