# Detection tuning and change control

Use the [false-positive runbook](../incident-response/false-positive-and-tuning/README.md) before suppressing or disabling any detection. Maintain a change record with rule ID, query version, schedule/lookback, entity mappings, exclusions, baseline and exception expiry, historical test results, approval and rollback. Preserve original detection coverage and avoid broad exclusions. Test in approved environments; no production deployment is implied by this repository.

## Candidate rules

| Rule | Surface | Came from |
|---|---|---|
| [failed-logon-pattern](failed-logon-pattern.kql) | Sentinel scheduled rule | [Failed logon noise case](../case-studies/failed-logon-noise.md) |
| [unapproved-remote-access-tool](unapproved-remote-access-tool.kql) | Defender XDR custom detection | [Unauthorized remote access case](../case-studies/unauthorized-remote-access-tool.md) |

These are candidates, not deployed rules. Record baseline results, approval and rollback before enabling either one.

## Rule naming

Name a rule for what it observes, not for the threat that inspired it. An IP indicator match on sign-in logs is a threat intelligence match, even when the indicator list was published for a software vulnerability. A misleading title sends analysts to the wrong runbook; see [password spray raised as an exploit alert](../case-studies/spray-mislabelled-as-exploit.md).
