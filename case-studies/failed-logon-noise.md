# Failed logons that come from your own servers

A rule for failed logons fires all day, and the source is an internal server or a domain controller. The cause is often an old saved password, but check before you exclude anything.

## What you may see

- Many events 4625 or 4771 with internal addresses
- Domain controllers shown as the source
- The same few accounts at regular times

## What to check

| Question | Where to look | What it tells you |
|---|---|---|
| Who really sent the logon? | Workstation name, source address, logon process | A domain controller often only records the failure |
| Why did it fail? | The substatus code: `0xC000006A` is a wrong password, `0xC0000064` is an unknown user | A wrong password and guessed names are different problems |
| Is there a pattern? | [Windows failed logons](../hunting/password-spray-brute-force/windows-failed-logons.kql) | Every few minutes suggests a service or a task |
| Did one succeed later? | 4624 for the same account and source | Success after failures raises the priority |
| Was a password changed lately? | Events 4723 and 4724 | Old saved passwords fail after a change |

## How to decide

| If you find | Then |
|---|---|
| One account, regular times, known server | Update the saved password in the service or task |
| Many accounts from one source | Treat as password spray |
| Success after many failures | Investigate the account and the source now |

## What to do

1. Alert on a pattern, for example 10 failures or 5 different users from one source in 15 minutes.
2. Compare substatus codes without case sensitivity.
3. Match the time window to how often the rule runs, so it does not count events twice.
4. Raise the severity when a success follows the failures.
5. Add 4771 and 4776 for domain controllers. Prefer Defender for Identity where its sensor is installed.

## Lessons

- An internal address is not proof that the activity is safe.
- Repair the cause. An exclusion hides the next attack too.

[Password spray runbook](../incident-response/password-spray-brute-force/README.md) · [Ready rule: failed-logon-pattern](../detections/failed-logon-pattern.kql)

[Case workflow](../case-management/README.md) · [Closure standard](../case-management/closure-standard.md) · [All scenarios](README.md)
