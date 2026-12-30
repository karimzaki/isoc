# Detection tuning and change control

Use the [false-positive runbook](../incident-response/false-positive-and-tuning/README.md) before suppressing or disabling any detection. Maintain a change record with rule ID, query version, schedule/lookback, entity mappings, exclusions, baseline and exception expiry, historical test results, approval and rollback. Preserve original detection coverage and avoid broad exclusions. Test in approved environments; no production deployment is implied by this repository.
