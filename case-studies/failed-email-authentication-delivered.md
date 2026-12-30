# Email delivered after failing authentication

**Source type:** Anonymized reconstruction from a completed investigation. Anonymized learning reference; not a copy of the original incident record.

## What was reported

A message from an external domain reached a mailbox although SPF, DKIM and DMARC did not pass.

## Evidence

| Header evidence | Meaning |
|---|---|
| SPF soft fail, no valid DKIM, DMARC fail | The sender was not authenticated |
| Sender DMARC policy `p=none` | The domain owner asked receivers to take no DMARC action |
| Composite authentication soft pass | Microsoft 365 weighed other signals and did not treat it as a failure |
| Filtering verdict not spam | No other filter acted |

## Root cause

The sending domain published a monitoring-only policy. Microsoft 365 behaved as designed. This was a gap in accepted risk, not a platform fault.

## Resolution

1. Search for other messages from the domain and for user interaction.
2. Add a mail flow rule for the domain that acts on failed DMARC. Start with quarantine, review matches, then move to reject.
3. Confirm that anti-phishing policies honor the sender's DMARC policy and that spoof intelligence is on.
4. Ask the sender to fix SPF and DKIM and move toward enforcement.

## Related pattern: executive impersonation

A separate case involved a message using the organization's own domain with an executive's name. SPF hard failed, DKIM was absent, DMARC failed, and the filter marked it as high confidence phishing. It came through a compromised external relay. No internal account was involved. The response was to scope recipients, block the source in the Tenant Allow/Block List, and harden impersonation protection.

## Closure

**Verdict:** Authentication failure explained; delivery was expected behavior.  
**Required before closing:** recipients scoped, clicks and replies checked, rule matches reviewed.  
**Recorded state:** findings and required control reported. Rule deployment results are not in the retained record.

## Lessons learned

- Separate three questions: was the sender authenticated, why was it delivered, and did anyone act on it.
- Use [failed-authentication-delivered](../hunting/phishing-email/failed-authentication-delivered.kql) to find other domains with the same gap.

[Phishing runbook](../incident-response/phishing-email/README.md) · [DMARC behavior in Microsoft 365](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dmarc-configure)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
