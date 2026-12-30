# Incident resolution and closure standard

**Proposed delegation:** approve locally before use. Closure is a case-management decision; resolving an alert or closing a technical task does not establish that an incident is remediated.

## Who closes the case?

| Category | Reviewer / approval | Who performs closure |
|---|---|---|
| P4 or well-understood benign low-risk P3 | Triage analyst if explicitly delegated and required evidence satisfied | Assigned analyst with permission |
| P2 or uncertain P3 | Investigator submits verdict; SecOps lead or delegated senior reviewer checks evidence | Assigned case owner after approval |
| P1 / material incident | Coordinator confirms technical owner validation, SecOps lead approves operational close; delegated authority accepts any residual risk | Assigned case owner or coordinator with closure permission |
| Undetermined / missing evidence | SecOps lead reviews gaps, follow-up and residual risk; risk owner approves any exception | Case owner only if closure policy permits; otherwise remains active |

Do not use the same analyst as independent reviewer where policy or risk requires separation. In small teams assign a peer, manager or delegated alternate reviewer. Technical owners close their own tasks; they do not close a SOC incident solely because a remediation was performed.

## Mandatory closure gate

- [ ] Scope, affected resources and event timeline documented in secure case system.
- [ ] Evidence supports classification, determination and confidence; evidence gaps stated.
- [ ] Distinguish suspicious activity detected, blocked, executed, successful resource access and actual remediation.
- [ ] Required containment/remediation actions have confirmed outcomes; continuing activity evaluated in the relevant data/time window.
- [ ] Recovery validated by technical owner when applicable.
- [ ] Critical tasks closed and independently verified; deferred noncritical tasks tracked with owner/due date and accepted risk.
- [ ] Required approval, legal/privacy notification decision and residual risk acceptance recorded if applicable.
- [ ] Closure notes and feedback to detection or posture owners documented.

## Verdict mapping (internal concepts)

| Internal verdict | Portal classification approach |
|---|---|
| Confirmed malicious | Select the supported true-alert/true-positive classification and appropriate threat determination |
| Benign expected activity (detection accurate) | Use expected/benign or informational classification if available; retain actual behavior |
| False positive | Use false-alert/false-positive classification when the detection or interpretation is demonstrably incorrect |
| Undetermined | Preserve uncertainty; use supported unknown/undetermined classification or maintain active state per policy |

Labels vary by incident/case surface and configuration; do not select a misleading disposition to clear a queue.

## Portal closure

1. In Defender portal, open the relevant incident case (Cases > Incident), then Manage case.
2. Confirm correct case, assignment and task completion. Select the organization's resolved/closed status.
3. Set evidence-supported classification/determination and add closing notes with reference to verified results and approval.
4. Save and verify related incident status and linked alerts. Microsoft documents case-to-incident synchronization and resolution of linked active alerts when resolving a case; review before executing because it may change all related alerts.
5. Record a reopen trigger for recurrence, new evidence, failed mitigation, or new scope. Return to active investigation if required.

For tenants using the incident view rather than Cases, use equivalent incident management controls and verify linked status. Do not close live records without delegated authorization.

[Task and closure templates](templates.md)

References: [Microsoft incident cases](https://learn.microsoft.com/defender-xdr/manage-incident-cases) · [Incident response operations](https://learn.microsoft.com/security/zero-trust/security-adoption-discipline-security-operations-incidents)
