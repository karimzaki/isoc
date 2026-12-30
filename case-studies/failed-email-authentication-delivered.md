# The email failed authentication and still arrived

SPF, DKIM and DMARC did not pass, but the message is in the inbox. Often nothing is broken: the sender's own policy asks for no action.

## What you may see

- SPF soft fail, no valid DKIM, DMARC fail
- The sender's DMARC policy is `p=none`
- A display name or address that looks like a manager in your own company

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| What did the sender ask for? | DMARC record of the sending domain | `p=none` means: take no action |
| What did Microsoft 365 decide? | `compauth` and the spam verdict in the header | Why it was delivered |
| Who received it? | [Message delivery](../hunting/phishing-email/message-delivery.kql) | Size of the case |
| Did anyone click or reply? | [Clicks and remediation](../hunting/phishing-email/click-and-remediation.kql) | Impact |
| Is it your own domain? | From address and connector | Spoofing of your domain needs a repair on your side |

## How to decide

| If you find | Then |
|---|---|
| A real partner with a bad setup | Tell them what to repair. Do not allow the whole domain |
| Someone pretends to be your partner | Remove the messages and block the source |
| Someone pretends to be your own staff | Fix your DMARC and impersonation protection |

## What to do

1. Remove the message from all mailboxes.
2. Keep *Honor DMARC record policy* and spoof intelligence on. The first one acts only when the sender uses `quarantine` or `reject`.
3. Move your own domain step by step from `p=none` to `quarantine`, then `reject`.
4. Add managers and finance staff to impersonation protection.
5. For a risky partner domain, use a mail flow rule that sends failed DMARC to quarantine. Review it regularly.

## Lessons

- Ask three questions: who sent it, why was it delivered, and did anyone act on it?
- Use [failed-authentication-delivered](../hunting/phishing-email/failed-authentication-delivered.kql) to find other domains with the same gap.

[Phishing runbook](../incident-response/phishing-email/README.md) · [SPF, DKIM and DMARC guide](https://github.com/karimzaki/exchangeonline/blob/main/security/spf-dkim-dmarc.md)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
