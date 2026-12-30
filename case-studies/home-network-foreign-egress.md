# The user is at home, but the sign-in is from another country

A managed laptop can use a network that nobody manages. A home router with a VPN or proxy can send part of the traffic through another country.

## What you may see

- A foreign sign-in from a compliant company device
- Normal and foreign addresses for the same device at almost the same time
- No VPN program on the laptop

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Same device in both places? | Device ID in the sign-in logs | The same device ID suggests a network cause, not a second person |
| Is there a VPN on the laptop? | Network adapters and installed software | Laptop or network |
| Does it follow the network? | Test with mobile data, then with the home network | If the foreign address appears only at home, the home network is the cause |
| Is the account clean? | Risk, MFA changes, inbox rules, file access | Whether you can close it |

## How to decide

| If you find | Then |
|---|---|
| Foreign address only on the home network, account clean | Expected activity. Explain it to the user |
| Foreign address on every network | Look at the laptop: VPN, proxy settings, browser extensions |
| Different device ID | Treat as a possible stolen session or password |

## What to do

1. Ask the user to remove the VPN or proxy from the home router, or to use the company connection.
2. Do not put the foreign address on an allow list. Other people share it.
3. Find sign-ins that the location policy did not cover.
4. Consider the compliant network check in Global Secure Access. It is stronger than a country rule.

## Lessons

- Change one thing at a time.
- A cause is only a theory until a test could have proved it wrong.
- Entra ID records the address that connects. A DNS service alone does not change it.

[Identity compromise runbook](../incident-response/identity-compromise/README.md) · [Compliant network check](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-compliant-network)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
