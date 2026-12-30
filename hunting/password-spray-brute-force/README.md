# Password spray and brute force — investigation queries

Replace placeholders locally and adjust the UTC time window. Run queries individually; outputs contain operational evidence and must not be committed. Queries are parser-checked against the published schema but have not been run on live telemetry.

## [entra-spray](entra-spray.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: 50126 = invalid credentials. 50053 = Smart Lockout or a sign-in blocked from a malicious IP; counting only 50126 misses a blocked spray. Thresholds are starting points.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [windows-failed-logons](windows-failed-logons.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: 4625 with bad password (0xC000006A) or unknown user (0xC0000064). Computer is the system that logged the event; the source is IpAddress or WorkstationName and may be an intermediary.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [entra-low-and-slow-spray](entra-low-and-slow-spray.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: Finds sprays that rotate source IPs and stay under per-IP thresholds. Groups by client pattern instead of IP. Many accounts with few attempts per IP is the signal.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [correct-password-not-completed](correct-password-not-completed.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SigninLogs
- Interpretation: Password step succeeded but the sign-in did not. From an unfamiliar source, treat the password as exposed even though access was blocked. Normal MFA prompts also appear here; compare source and user agent.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

## [dc-kerberos-ntlm-failures](dc-kerberos-ntlm-failures.kql)

- Surface: Microsoft Sentinel Logs
- Required tables: SecurityEvent
- Interpretation: Domain controllers log many failures as 4771 (Kerberos pre-authentication, 0x18 = bad password) or 4776 (NTLM validation), not 4625. The Sentinel Common event set includes 4771 but not 4776; add 4776 to the data collection rule on domain controllers.
- No hits: verify retention, source coverage and event window before drawing a conclusion.

[Runbook](../../incident-response/password-spray-brute-force/README.md)
