# Compromised identity, risky sign-in and impossible travel — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. All queries are draft and unrun.

## [interactive-signins](interactive-signins.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: ResultType 0 indicates sign-in success, not proof of downstream resource use.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [noninteractive-signins](noninteractive-signins.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: AADNonInteractiveUserSignInLogs
- Interpretation: Review token-associated sign-ins separately; coverage depends on connector and retention.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/identity-compromise/README.md)
