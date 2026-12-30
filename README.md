# Integrated Security Operations

Private Microsoft security engineering knowledge repository for reusable, sanitized resources.

## Repository structure

| Directory | Purpose |
|---|---|
| [incident-response/](incident-response/) | Incident investigation and response playbooks |
| [hunting/](hunting/) | Cross-platform threat hunting queries |
| [detections/](detections/) | Detection use cases and tuning documentation |
| [reporting/](reporting/) | Sanitized SOC reporting and evidence templates |

## Contribution and security standards

- Never commit credentials, secrets, personal data, customer names or live tenant identifiers.
- Use sanitized samples and document prerequisites, permissions, supported versions and expected results.
- Test changes in a non-production environment; document validation, exceptions and rollback where applicable.
- Review changes and verify product guidance against [Microsoft Learn](https://learn.microsoft.com/defender-xdr/).
- Treat examples as draft until tested and approved for deployment.
