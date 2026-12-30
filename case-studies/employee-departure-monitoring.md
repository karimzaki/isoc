# When an employee leaves: protect data, respect the person

Data risk is higher in the weeks before someone leaves. Most people do nothing wrong. This design shows how to look for unusual activity in a fair and approved way, with Insider Risk Management, DLP, Defender XDR and Sentinel.

## Before you start

- HR and privacy or legal approve the use and the scope.
- The policy starts from an HR signal, not from a manager's request.
- Leaving the company is not an incident. It is only a reason to look at signals that are already there.

## Case operating process

| Phase / actor | Decision and evidence |
|---|---|
| Triage / SOC | Confirm alert and policy scope; establish related case and event window |
| IRM investigator | Assess behavior, sensitivity, authorized business activity and alternative explanations; maintain privacy |
| SOC investigator | Correlate data-security events, cloud activity, identity and endpoint evidence |
| Messaging/data-security owner | Verify policy outcomes, external recipient context and evidence of transfer, not merely policy match |
| Coordinator | Escalate credible disclosure or unresolved material risk to authorized leadership and privacy/legal/HR |
| Case owner | Submit findings, classification, verified actions and residual-risk decision for review |
| Authorized closer | SOC case owner closes after delegated approval; IRM investigator separately applies appropriate Purview case disposition and checks shared alert status |

## Closure examples

- Authorized handover: verify approved purpose and transfer conditions; document expected activity and policy decision, then close after delegated approval.
- Credible unauthorized transfer: maintain active investigation, scope exposure, apply authorized containment and escalate.
- Insufficient coverage: document missing evidence and do not assert that data did or did not leave the environment.

[IRM runbook and queries](../incident-response/insider-risk/README.md) · [Integration design](../integrations/insider-risk/README.md)
