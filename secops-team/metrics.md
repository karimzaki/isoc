# SecOps performance and service quality

Proposed metrics; set targets only after baseline measurement and stakeholder approval. Segment by priority, workload and operating coverage. Include median and 90th percentile for elapsed times, denominators for rates and documented data gaps.

| Measure | Definition |
|---|---|
| Time to acknowledge | First assigned analyst acknowledgement minus alert creation |
| Time to qualify | Initial triage decision minus alert creation |
| Time to contain | Verified containment timestamp minus confirmed incident start-of-response timestamp |
| Time to recover | Verified restoration minus recorded recovery start |
| Investigation quality | Reviewed cases meeting documented evidence and verdict criteria / reviewed cases |
| Detection precision | Confirmed relevant true positives / adjudicated alerts; report unknowns separately |
| Telemetry reliability | Expected monitored sources meeting agreed freshness and completeness thresholds / expected sources |
| Playbook readiness | Priority runbooks validated in exercises / priority runbooks in scope |
| Improvement completion | Corrective actions verified complete by due date / actions due |
| Recurrence | Repeated confirmed incidents linked to previously identified control gaps |

Review weekly operational trends and monthly improvements with stakeholders; treat frequency as a proposed cadence. Measure outcomes rather than optimizing alert counts in isolation. Record unresolved risk, service interruptions and data gaps.

Reference: [Microsoft incident operations](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-security-operations-incidents)
