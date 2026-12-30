# Employee departure: risk-based data protection scenario

**Source:** Reconstructed from an earlier architecture and monitoring discussion, not a real confirmed transfer or misconduct case. No employee names, dates, group names, customer identifiers, domains or policy exports have been retained.

## Context and objectives

An approved employment-transition workflow sought to identify unusual data activity and external mail transfers using IRM, DLP, Defender XDR and Sentinel. The prior design discussed scoped departure policies, a mail-flow incident-reporting control and endpoint investigation. Departure status alone is not an incident or evidence of malicious intent. HR and privacy/legal must approve use and scope.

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

## Closure examples (conditional, not historical outcomes)

- Authorized handover: verify approved purpose and transfer conditions; document expected activity and policy decision, then close after delegated approval.
- Credible unauthorized transfer: maintain active investigation, scope exposure, apply authorized containment and escalate.
- Insufficient coverage: document missing evidence and do not assert that data did or did not leave the environment.

[IRM runbook and queries](../incident-response/insider-risk/README.md) · [Integration design](../integrations/insider-risk/README.md)
