# Case, task and escalation templates

These blank templates are for use in an authorized incident system. Never populate GitHub with real identifiers, evidence, customer details or personal data.

## Task record

| Field | Entry |
|---|---|
| Case reference | `<CASE_REFERENCE>` |
| Task title | `<ACTION_OBJECTIVE>` |
| Assignee function / authorized owner | `<ROLE>` / `<ASSIGNEE>` |
| Priority / due UTC | `<PRIORITY>` / `<DUE_UTC>` |
| Description and scope | `<SCOPE_AND_EXPECTED_OUTPUT>` |
| Prerequisites and approval | `<REQUIRED_AUTHORITY>` |
| Progress | New / In progress / Blocked / Complete (internal labels) |
| Evidence location | `<AUTHORIZED_CASE_LINK>` |
| Completion and verification | `<OBSERVED_RESULT_AND_VALIDATION>` |
| Reviewer / acceptance | `<REVIEWER_AND_DECISION>` |

## Escalation message

- Priority and case reference: `<VALUES>`
- Current owner and receiving function: `<ROLES>`
- Evidence and observed outcome: `<SANITIZED_SUMMARY>`
- Business/security impact and uncertainty: `<IMPACT>`
- Requested decision or task: `<REQUEST>`
- Deadline, alternate route and acknowledgement: `<VALUES>`

## Closure note

- Detection and investigation summary: `<WHAT_HAPPENED>`
- Classification / determination / confidence: `<VERDICT>`
- Scope, UTC window and evidence checked: `<EVIDENCE_REFERENCES>`
- Containment and recovery outcomes: `<VERIFIED_ACTIONS>`
- Remaining uncertainty or risk: `<GAPS>`
- Task disposition and follow-up: `<TASKS>`
- Reviewer, approval and authorized closer: `<ROLES_AND_SECURE_RECORD>`
- Reopen triggers: `<CONDITIONS>`

[Closure standard](closure-standard.md)
