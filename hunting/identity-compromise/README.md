# Compromised identity, risky sign-in and impossible travel — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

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

## [entra-signins-xdr](entra-signins-xdr.kql)

- Surface: Defender Advanced Hunting
- Required tables: EntraIdSignInEvents
- Interpretation: Interactive and non-interactive sign-ins without Sentinel. Replaces AADSignInEventsBeta. Requires Entra ID P2. ErrorCode is an integer; 0 is success.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/identity-compromise/README.md)
