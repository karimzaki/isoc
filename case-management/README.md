# SOC case handling and task ownership SOP

**Status:** Proposed operating standard; configure according to local policy and delegated authority. Roles are functions and can be combined in small teams. The case owner is accountable for progressing the case, not necessarily authorized to make every response decision.

## Visual workflow

[Open the incident case lifecycle flowchart](lifecycle-flowchart.md).

## Case lifecycle

| Phase | Owner | Mandatory output | Next gate |
|---|---|---|---|
| 1. Intake / New | Triage analyst | Alert reference, UTC window, source, entities, initial severity and data availability | Owner assigned; related incidents correlated |
| 2. Triage / Assigned | Triage analyst | Validity check, initial evidence, business criticality and provisional priority | Close via delegated low-risk workflow or hand off to investigator |
| 3. Investigation / Active | Case owner (investigator) | Timeline, hypothesis, queries, scope, action outcomes, gaps and confidence | Evidence supports verdict or investigation remains open |
| 4. Escalation / Coordinating | Incident coordinator | Decision request, priority, affected scope, specialist tasks and deadline | Authority and owner confirm receipt |
| 5. Containment / Response | Delegated responder + technical owner | Authorized action, validation, impact and rollback/monitoring plan | Verify response succeeded; reassess continuing activity |
| 6. Remediation and recovery | Technical owner | Remediation evidence, restored operations and validation | Investigator verifies threat scope and recovery evidence |
| 7. Resolution review | Case owner + required approver | Classification, determination, closure checklist, residual risk and corrective tasks | Approved closure or return to investigation |
| 8. Closed / Improvement | Authorized case owner | Closure notes, approval trace, evidence links and tracked improvements | Reopen on new evidence or failed remediation |

Stages can overlap. Never wait for formal triage completion during active high-impact threats; follow delegated emergency response. These are internal workflow states, not a claim that Microsoft portal status names match each phase.

## Task delegation and handoff

1. Case owner creates a task for each meaningful investigation or action, with a single accountable assignee, priority, objective, due time and required evidence.
2. Assignee confirms ownership and updates progress; communicate immediately if blocked or if the task exceeds authority.
3. For response tasks, record approval and expected impact before execution; capture actual outcome, UTC time and validation evidence.
4. Task assignee completes the task with closing notes. Case owner reviews acceptance criteria and reopens insufficient tasks.
5. At shift change, outgoing owner communicates current verdict, open tasks, deadlines, next decision and monitoring coverage. Incoming owner explicitly accepts the case or the coordinator reassigns it.
6. Keep an investigation's operational evidence in the authorized case system; never put it in this repository.

## Escalation routing

| Trigger | Notify / assign | Expected response |
|---|---|---|
| Confirmed or rapidly expanding severe compromise | Incident coordinator, SecOps lead, affected technical owner | Immediate coordination and delegated emergency actions |
| Identity risk, privileged role or hybrid directory involvement | Identity/AD owner and investigator | Validate auth outcome and access, plan authorized containment |
| Endpoint malware or suspicious process | Endpoint security/IT owner | Evidence collection, authorized response, outcome verification |
| External transfer or sensitive content risk | Data security/Purview owner and privacy/legal if warranted | Assess disclosure and approved controls |
| Phishing/BEC | Messaging owner, identity investigator; business owner for payment risk | Mail scope, remediation and account impact |
| Network or IP indicators | Network owner and TI investigator | Verify connections and authority before blocking |
| Tuning or sensor coverage gap | Detection/platform engineer | Review rule, telemetry and bounded change proposal |
| Material business disruption, legal obligations or risk acceptance | Delegated business/risk/organizational authority | Explicit decision and documented approval |

Escalation is a tracked action, not a transfer of responsibility by email alone. Include decision needed, current evidence and impact, due time and fallback contact. If no acknowledgement, follow the locally approved escalation roster; do not silently leave the case unowned.

## Microsoft Defender portal implementation

Use Cases > Incident to select the incident case and Manage case to assign ownership, update priority/status and document results. Use the incident case task capability (if available and authorized) for individual assignments and closure notes. Check RBAC, case configuration and linked incident status. In environments without case tasks, use approved equivalent incident management tooling and link task references. Do not create or close live incidents from this reference repository.

[Closure standard](closure-standard.md) · [Task templates](templates.md) · [SecOps decision authority](../secops-team/raci-and-authority.md)

References: [Case management](https://learn.microsoft.com/defender-xdr/manage-incident-cases) · [Case tasks](https://learn.microsoft.com/defender-xdr/manage-incident-case-tasks) · [SAF incident operations](https://learn.microsoft.com/security/zero-trust/security-adoption-discipline-security-operations-incidents)
