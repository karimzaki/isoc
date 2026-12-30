# SOC incident case lifecycle — workflow diagram

This is the proposed iSOC operating model. Adapt authority and priority thresholds to local governance. Incident phases may overlap; authorized emergency containment must not wait for completion of the diagram.

```mermaid
flowchart TD
    A["Alert / reported event"] --> B["Triage analyst: qualify, prioritize, assign owner"]
    B --> C{"Evidence sufficient for delegated low-risk closure?"}
    C -- Yes --> L["Prepare verdict and closure evidence"]
    C -- No --> D["Investigator: scope and correlate evidence"]
    D --> E{"Critical impact, missing expertise or authority?"}
    E -- Yes --> F["Incident coordinator: escalate, seek decision, assign specialists"]
    E -- No --> G["Case owner: assign tasks to technical owners"]
    F --> G
    G --> H{"Containment or recovery required?"}
    H -- Yes --> I["Authorized responders: contain, remediate, recover"]
    I --> J["Investigator: verify action outcomes and ongoing risk"]
    H -- No --> J
    J --> K{"Evidence or critical tasks outstanding?"}
    K -- Yes --> D
    K -- No --> L
    L --> M{"Required reviewer approval and closure gates met?"}
    M -- No --> D
    M -- Yes --> N["Authorized case owner: classify, document and close"]
    N --> O["SecOps lead: lessons learned and improvement tracking"]
    O --> P{"New evidence or recurrence?"}
    P -- Yes --> B
    P -- No --> Q["Monitor corrective actions"]
```

## Related controls

- [Case handling and task ownership](README.md)
- [Closure and approval standard](closure-standard.md)
- [Task and escalation templates](templates.md)
- [SecOps decision matrix](../secops-team/raci-and-authority.md)

Reference: [Microsoft SAF — incident operations](https://learn.microsoft.com/security/zero-trust/security-adoption-discipline-security-operations-incidents).
