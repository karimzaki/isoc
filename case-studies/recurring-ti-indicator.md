# Recurring threat-intelligence IP matches

**Source type:** Anonymized reconstruction from historical detection review; not a confirmed intrusion. Anonymized learning reference; not a copy of the original incident record.

## Observations reported in prior review

- A public IP with anonymous-network context repeatedly matched a TI detection.
- Rule logic and the possibility of disabling the detection were reviewed.

## Triage and working verdict

Recurring reputation-based matches warranted investigation; the retained summary does not establish malicious tenant activity or a justified suppression decision.

## Investigation and task plan (proposed workflow)

| Assigned function | Task | Completion evidence |
|---|---|---|
| Triage | Identify match source, role and recurrence. | Indicator role and affected telemetry surface. |
| TI analyst / investigator | Validate dated intelligence and correlate tenant activity. | Confidence, actual event outcomes and impact. |
| Detection engineer | Assess grouping, thresholds and bounded exclusion proposal. | Historical test, missed-detection risk and expiry. |
| SecOps lead | Approve or reject changes based on evidence. | Documented risk review and decision. |

Run the scenario's [investigation queries](../hunting/ioc-threat-intelligence/README.md) inside the approved environment. No real values or results are stored here.

## Escalation

Credible successful suspicious access or execution routes to incident coordinator and technical owner. Rule changes route to detection engineering and approval, not directly to closure.

## Evidence gaps

Actual indicator, geolocation, organization and event details omitted. Reputation alone cannot determine whether traffic was expected, malicious or shared infrastructure.

## Closure decision and accountable roles

If corroboration supports benign expected activity, delegated reviewer approves closure; if evidence is inconclusive, document gaps and keep monitoring or follow formal undetermined closure policy. Case owner records disposition; rule changes remain separately reviewed.

**Historical closure:** not verified in the retained anonymized summary. The above is the required closure path, not a claim that the case was actually closed.

## Lessons learned

Never disable a detection solely because an indicator repeats or is associated with shared infrastructure.

[Runbook](../incident-response/ioc-threat-intelligence/README.md) · [Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
