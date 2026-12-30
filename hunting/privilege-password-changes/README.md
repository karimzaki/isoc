# Privileged changes and abnormal password resets — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [windows-password-change-reset](windows-password-change-reset.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4723 and 4724 are password change/reset attempts; review audit outcome and actor/target.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [entra-directory-changes](entra-directory-changes.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: AuditLogs
- Interpretation: Covers password, role, security info (MFA method), group membership and application consent activity. Names follow the Entra audit activity reference; confirm the exact event.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [windows-group-membership-changes](windows-group-membership-changes.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: Member added to a global (4728), local (4732) or universal (4756) security group; removals are 4729, 4733 and 4757. Compare with approved change records.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/privilege-password-changes/README.md)
