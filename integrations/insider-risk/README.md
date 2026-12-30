# Microsoft Purview Insider Risk Management integration

Reference design for a Microsoft-centric SOC with Purview, Defender XDR, Sentinel and incident case handling; not an export of any tenant configuration.

## Integration and decision flow

```mermaid
flowchart TD
    A["Approved IRM policies and signals"] --> B["Purview IRM alert"]
    B --> C["Purview IRM case when confirmed and required"]
    B --> D["Defender XDR alert and correlated incident"]
    D --> E["SOC incident case and assigned tasks"]
    D --> F["Advanced Hunting: IRM events and behaviors"]
    B -. "Separate export connector if required" .-> G["Sentinel alert data"]
    G --> H["Sentinel hunting and correlation"]
    F --> E
    H --> E
    E --> I["Authorized SOC review and closure"]
    C --> J["Authorized IRM investigator review and disposition"]
    I -. "Reconcile shared alert status and records" .-> J
```

## Design and validation checklist

| Element | Validate before operational use |
|---|---|
| Purview IRM | Licensing, approved policies, indicators, pseudonymization, access roles, administrative units and audit controls |
| Defender XDR | Enable IRM data sharing in Purview settings; validate appropriate Defender and IRM investigator roles, source filtering, alert visibility and permission boundaries |
| Advanced Hunting | Verify DataSecurityEvents and DataSecurityBehaviors access and coverage; use scoped user/time queries within authorized environment |
| Sentinel | Verify the intended connector and available SecurityAlert/incident records; check whether XDR integration already supplies alert metadata before separately exporting |
| Case handling | Link related records in the internal case system; assign SOC and IRM owners, reconcile shared alert disposition, and track escalations |
| Duplicate control | Compare source alert IDs, coverage, latency, incident grouping and ownership; avoid parallel incident-generation rules for the same signal |
| Privacy | Restrict data export; avoid copying IRM identities, sensitive object names, HR metadata or evidence into shared locations |

Microsoft documents synchronized shared IRM alert updates between the portals, but do not assume native Purview IRM case and Defender SOC case closure are identical or automatically synchronized. Before any resolution verify the related shared alert classifications; a resolved alert without classification can be dismissed in Purview. Do not resolve an unrelated XDR incident solely to close a Purview case, or vice versa.

The separate Sentinel IRM export path has different data, latency, connector requirements and privacy implications. Microsoft's documentation notes exported API alerts can expose actual usernames despite Purview pseudonymization. Some IRM incident or activity data may be unavailable through Sentinel/Defender integration; verify current supported coverage, do not infer that an absent record means the event did not occur. Do not enable additional ingestion or incident creation without cost, coverage and duplicate-risk review.

## References

- [Investigate insider risk threats in Defender](https://learn.microsoft.com/defender-xdr/irm-investigate-alerts-defender)
- [Purview data sharing and export](https://learn.microsoft.com/purview/insider-risk-management-settings-share-data)
- [Sentinel API-based connectors](https://learn.microsoft.com/azure/sentinel/connect-services-api-based)
- [Defender XDR Sentinel integration](https://learn.microsoft.com/defender-xdr/microsoft-365-defender-integration-with-azure-sentinel)
- [Purview IRM cases](https://learn.microsoft.com/purview/insider-risk-management-cases)
- [Runbook](../../incident-response/insider-risk/README.md)
