# Investigation workflow

1. **Intake:** record exact alert title, product, rule, severity, incident window (UTC), entities, and coverage. Distinguish alerts from incidents.
2. **Triage:** determine observed action, outcome, impact, immediate risk and priority. Escalate active compromise or ransomware without waiting for full scope.
3. **Evidence:** record source, UTC event timestamp, correlation ID, action result, evidence location and collection limitations in authorized case records only.
4. **Scope:** run scenario queries, pivot across related accounts, devices, apps and IPs. Validate data availability and retention before interpreting zero hits.
5. **Containment:** coordinate with incident lead; preserve evidence; record owner, approval and verification of each response action.
6. **Verdict:** confirmed malicious, benign true positive, false positive/detection error, or undetermined. In the Defender portal these map to *True positive*, *Informational, expected activity*, *False positive*, and *Not set*. Record confidence and limitations; do not infer prevention from an alert alone.
7. **Closure:** scope and outcomes validated, actions complete or tracked, residual risk accepted, evidence retained, tuning proposed where justified.

## Runbooks

- [Lateral movement — RDP, SMB and remote logons](lateral-movement/README.md)
- [Ransomware and destructive activity](ransomware/README.md)
- [Malware, suspicious file and execution](malware/README.md)
- [Phishing, malicious links and attachments](phishing-email/README.md)
- [Password spray and brute force](password-spray-brute-force/README.md)
- [Compromised identity, risky sign-in and impossible travel](identity-compromise/README.md)
- [Suspicious downloads, uploads and cloud exfiltration](data-exfiltration/README.md)
- [Privileged changes and abnormal password resets](privilege-password-changes/README.md)
- [Malicious IP and threat-intelligence correlation](ioc-threat-intelligence/README.md)
- [Persistence and suspicious configuration changes](persistence/README.md)
- [Command and control and suspicious outbound connections](command-and-control/README.md)
- [Business email compromise and mailbox abuse](business-email-compromise/README.md)
- [Domain controller attacks and suspicious directory replication](directory-replication/README.md)
- [Unauthorized remote access tools](remote-access-tools/README.md)
- [False positives, benign activity and detection tuning](false-positive-and-tuning/README.md)

[Reporting template](../reporting/case-template.md)

- [Insider risk and Purview data security](insider-risk/README.md)

## Case operations

Use the [case handling SOP](../case-management/README.md), [closure standard](../case-management/closure-standard.md) and [anonymized case studies](../case-studies/README.md). Assign role-based tasks, confirm handoffs and record closure approvals in the case system.
