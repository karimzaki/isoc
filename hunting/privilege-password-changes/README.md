# Privileged changes and abnormal password resets — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [windows-password-change-reset](windows-password-change-reset.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4723 and 4724 are password change/reset attempts; review audit outcome and actor/target.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [entra-directory-changes](entra-directory-changes.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: AuditLogs
- Interpretation: Search reset, role and authentication-method activity names; verify the exact event.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/privilege-password-changes/README.md)
