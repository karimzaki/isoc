# Repeated failed logons involving internal authentication systems

**Source type:** Anonymized reconstruction from historical analytics-rule review; not a confirmed intrusion. Anonymized learning reference; not a copy of the original incident record.

## Observations reported in prior review

- A Windows failed-logon detection used invalid-account and incorrect-password failure indicators.
- Internal addresses and domain controllers featured in recurring alerts; improved analytic logic was requested.

## Triage and working verdict

Recurring credential failures were observed as a detection problem. A specific root cause or actual case closure cannot be confirmed from the summary.

## Investigation and task plan (proposed workflow)

| Assigned function | Task | Completion evidence |
|---|---|---|
| Triage | Review event source, code, logon type, account distribution and status. | Initial source-role assessment and scope. |
| Investigator | Check account/host history, successes after failures and approved service activity. | Evidence-backed explanation or attack hypothesis. |
| AD/endpoint owner | Validate source attribution and expected jobs or credential changes. | Supporting technical evidence. |
| Detection engineer | Test thresholds and narrowly scoped exclusions. | Historical comparison, effect on detection coverage and rollback. |

Run the scenario's [investigation queries](../hunting/password-spray-brute-force/README.md) inside the approved environment. No real values or results are stored here.

## Escalation

Many affected identities, unauthorized successful logons or privileged account impact escalate to coordinator/identity owner. Recurring expected activity alone goes to detection tuning.

## Evidence gaps

The event-recording system may be an intermediary; source endpoint, account behavior, legitimate services and successful follow-on logons must be validated before tuning.

## Closure decision and accountable roles

Do not close automatically because IPs are internal. Assigned investigator presents expected-behavior evidence or supported attack verdict; delegated senior reviewer approves uncertain cases. Case owner closes after review and tracks the rule change separately.

**Historical closure:** not verified in the retained anonymized summary. The above is the required closure path, not a claim that the case was actually closed.

## Lessons learned

Differentiate internal address, DC recording the failure, actual client, account and stale credentials; exclude only with evidence.

[Runbook](../incident-response/password-spray-brute-force/README.md) · [Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
