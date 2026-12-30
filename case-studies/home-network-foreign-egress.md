# Foreign sign-ins caused by a home network

**Source type:** Anonymized reconstruction from a completed investigation. Anonymized learning reference; not a copy of the original incident record.

## What was reported

An alert reported a successful sign-in from an untrusted IP. The user was working from home, in an approved country, on a managed and compliant device.

## Evidence

| Test | Result |
|---|---|
| Compare sign-ins by second | The same device used the normal home address and a foreign hosting address at the same time |
| Conditional Access result | Most foreign sign-ins were blocked with 53003; a few had no location policy applied and succeeded |
| DNS lookups through two resolvers | Both returned Microsoft addresses |
| Network adapters on the device | No VPN adapter |
| Path and exit address tests with different DNS servers | The foreign exit remained |
| User's phone on mobile data, then on the home network | Foreign addresses disappeared, then returned |
| Risk, MFA changes, post-sign-in activity | Nothing suspicious |

## What misled the investigation

The first case note blamed the filtering DNS service. The lookup test disproved it: Entra records the address that connects, not the DNS answer. The note was corrected. Mark a cause as a hypothesis until a test could have proved it wrong.

## Root cause

Equipment on the home network sent part of the traffic through a foreign exit. The switch between home network and mobile data isolated the cause to that network. The exact device setting was inferred, not confirmed.

## Resolution

1. Ask the user to remove the VPN or proxy from the home equipment, or to use the corporate VPN.
2. Do not add the hosting addresses to an allow list; they are shared.
3. No password or MFA reset was needed.
4. Review sign-in types that the location policy did not cover.
5. Evaluate the Global Secure Access compliant network check as a stronger signal than country.

## Closure

**Verdict:** Benign. Use *Informational, expected activity*: the detection was accurate and the activity was legitimate.  
**Required before closing:** user confirmation, device compliance, clean post-sign-in activity, and a test that isolates the cause.  
**Recorded state:** no compromise, cause isolated to the home network.

## Lessons learned

- A managed device does not rule out an unmanaged network path.
- Changing one variable at a time settled in minutes what log review could not.
- "Successful" in an alert title can refer to a few sign-ins among many blocked ones.

[Identity runbook](../incident-response/identity-compromise/README.md) · [Compliant network check](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-compliant-network)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md)
