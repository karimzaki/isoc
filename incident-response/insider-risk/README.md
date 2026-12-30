# Insider risk and Purview data security investigation

**Priority:** Based on verified business impact and exposure; risk scores and departure status are not proof of malicious intent. **Scope:** risky data transfer, sensitive content, obfuscation, removable media, printing and unusual cloud activity.

## Triage and investigation

1. Confirm the IRM alert, policy, behavior, authorized investigation scope, evidence window and identity privacy requirements. Preserve pseudonymization whenever feasible. Confirm access is approved before identifying a person.
2. An IRM investigator reviews activity patterns, baseline, sensitivity and legitimate business explanations. SOC investigator correlates the alert with endpoint, identity, DLP, cloud activity and related Defender incidents.
3. Review raw events separately from aggregated behavior counts. Determine action, destination, content classification and outcome. A DLP warning, audit event or block does not prove actual disclosure or lack of prior access.
4. Assign technical evidence tasks; route potential material disclosure through data security, incident coordination, privacy/legal and HR according to approved policy. Never treat employment status or an anomaly as misconduct.
5. Preserve evidence in an authorized case system, minimize identity and content exposure, and document confidence, coverage limits and alternative explanations. Do not interview or notify a subject without applicable authorization.

## Task ownership

| Function | Task and completion requirement |
|---|---|
| SOC triage | Qualify alert and assign case owner; record urgency and related incidents |
| IRM analyst/investigator | Validate policy, behavior and user context; review restricted evidence and determine proposed IRM disposition |
| SOC investigator | Run approved queries and scope cross-workload activity; establish affected systems, observed outcomes and remaining gaps |
| Purview/data security owner | Validate DLP policy action, sensitive-content implications and approved response |
| Identity/endpoint/network owner | Execute only authorized control actions and verify resulting scope/outcome |
| Incident coordinator/SecOps lead | Coordinate case tasks and decision authority; escalate material risk |
| Privacy/legal/HR/authorized business owner | Decide on restricted escalation or employment-related action according to policy; SOC does not decide disciplinary action |

## Escalation, recovery and closure

- Escalate confirmed or credible unauthorized transfer, ongoing access, sensitive data exposure or serious policy violations to the incident coordinator, authorized data owner and privacy/legal where appropriate.
- Use reversible, approved containment actions; document impact, actual enforcement and verification. Keep critical unresolved risk open rather than prematurely dismissing the alert.
- The SOC case owner submits an evidence-led verdict and follows the [closure approval standard](../../case-management/closure-standard.md). The authorized IRM investigator owns Purview-case review and disposition under the organization's policy, with required approvals. Verify linked alert status and classification in both portals; do not infer that closing one case automatically closes the other.
- If an alert is resolved in Defender, Microsoft documents synchronization to Purview with classification-dependent handling. Coordinate disposition before resolution. Do not use a false-positive label simply to clear an uncertain case.
- Closure requires validated activity/outcomes, completed critical tasks, approved residual-risk handling, documentation of evidence gaps and a defined recurrence/reopen trigger. Escalate for eDiscovery or other authorized investigation processes when warranted.

## Hunting

[Six read-only investigation queries](../../hunting/insider-risk/README.md) · [Sentinel case-support queries](../../hunting/sentinel-case-support/README.md)

## References

[Integration design](../../integrations/insider-risk/README.md) · [Microsoft Defender IRM investigation](https://learn.microsoft.com/defender-xdr/irm-investigate-alerts-defender) · [Purview IRM case actions](https://learn.microsoft.com/purview/insider-risk-management-cases)
