# The same bad IP address, every day

A threat intelligence rule matches the same address again and again. The team wants to switch the rule off. Improve it first.

## What you may see

- The same IP address in many alerts
- The address belongs to an anonymous network, a hosting company or a shared service
- No clear effect in your environment

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Which log matched? | The rule query | A sign-in, a firewall entry and a device connection mean different things |
| Which direction? | [Endpoint pivot](../hunting/ioc-threat-intelligence/ip-endpoint-pivot.kql) | Outbound from your computer is more serious than an inbound scan |
| Did anything succeed? | [Sign-in pivot](../hunting/ioc-threat-intelligence/ip-signin-pivot.kql) | Failed attempts are common noise |
| How old is the indicator? | First seen, last seen and expiry | An old address may have a new owner |

## How to decide

| If you find | Then |
|---|---|
| Only failed or blocked attempts | Change the rule so that it needs a success |
| A successful sign-in | Start the identity runbook |
| A computer connects out to it | Start the endpoint investigation |
| The indicator is old | Expire it and keep it for hunting only |

## What to do

1. Group matches by address, so one source makes one incident.
2. Filter on the result: success, or right password stopped at MFA.
3. Give every indicator an end date.
4. If you must exclude an address, add an owner and a review date.

## Lessons

- A match with a list is a clue. It is not proof of an attack.
- Repair a noisy rule before you remove it.

[Threat intelligence runbook](../incident-response/ioc-threat-intelligence/README.md) · [How to tune these rules](https://github.com/karimzaki/microsoft-sentinel/blob/main/analytics-rules/tuning-tor-and-ioc-rules.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
