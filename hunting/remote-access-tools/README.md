# Unauthorized remote access tools — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [remote-access-tool-scope](remote-access-tool-scope.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceProcessEvents
- Interpretation: Every device that ran a listed remote access tool. The list is a starting point; remove the approved tool only after confirming the approved deployment.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [remote-access-tool-origin](remote-access-tool-origin.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceFileEvents, DeviceEvents
- Interpretation: Shows how the tool arrived and when its service was installed. Zero rows can mean installation happened before Advanced Hunting retention; collect registry and event log evidence instead.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [remote-access-tool-activity](remote-access-tool-activity.kql)

- Surface: Defender Advanced Hunting
- Required tables: DeviceProcessEvents, DeviceNetworkEvents
- Interpretation: Child processes and connections of the tool. Child shells or discovery commands indicate hands-on use. Relay addresses belong to the vendor and do not identify the remote operator.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/remote-access-tools/README.md)
