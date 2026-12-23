# Lab 01 — Test results

**Executed:** December 22, 2026 | **Scope:** Microsoft Entra ID learning tenant.

I performed manual validation in my lab and linked the available evidence to each result. These are not automated test outputs. Pass means the stated observable check was satisfied. Partial means the available evidence does not establish every aspect of the check. Not run means the action was not performed or no execution was established. Dates/times below follow the local portal display; precise seconds are taken from the original captures when visible.

## Part A — Baseline

| ID | Check | My observations | Result | Evidence |
| --- | --- | --- | --- | --- |
| A01 | Verify security defaults | Enabled; portal says organization is using them | Pass | [A01](../evidence/part-a/01-security-defaults.png) |
| A02 | Verify test-user MFA registration and challenge | No per-user MFA details captured in this package | Partial | Security defaults alone do not prove individual MFA |
| A03 | Maintain a synthetic user roster | Six test identities documented; administrator excluded | Pass | [Register](user-register.csv), [inventory](../evidence/part-b/02-user-inventory.png) |

## Part B — Provisioning

| ID | Check | My observations | Result | Evidence |
| --- | --- | --- | --- | --- |
| B01 | Verify directory inventory | Seven member users including administrator; six named lab identities | Pass | [B02](../evidence/part-b/02-user-inventory.png) |
| B02 | Bulk-create contractor on initial attempts | Four Create Users runs failed; usageLocation error reported | Fail (initial attempts) | [B01](../evidence/part-b/01-bulk-operation-failures.png), [report](troubleshooting.md) |
| B03 | Recover contractor provisioning | Contractor appears in inventory after optional field omitted; final location United States | Pass (account existence); bulk job receipt not captured | [B02](../evidence/part-b/02-user-inventory.png), [D07](../evidence/part-d/07-restored-disabled.png) |
| B04 | Confirm manager/employee job attributes | Freddy's baseline Finance Analyst title and Felicia manager visible | Pass | [B03](../evidence/part-b/03-manager-and-job-profile.png) |
| B05 | Verify every profile attribute and account status for all six users | Not every field captured individually; register includes reported/planned details | Partial | [Register](user-register.csv) |

## Part C — Identity management

| ID | Check | My observations | Result | Evidence |
| --- | --- | --- | --- | --- |
| C01 | Employee first sign-in | Felicia and Henry: code 50055 interrupted, then code 0 success | Pass for two users | [C01](../evidence/part-c/01-initial-sign-ins.png) |
| C02 | Change Freddy's title | JobTitle Finance Analyst → Senior Finance Analyst | Pass | [C02](../evidence/part-c/02-promotion-audit.png) |
| C03 | Admin password reset for Henry | Reset password (by admin), Success, 5:06:41 PM | Pass | [C03](../evidence/part-c/03-password-reset-audit.png) |
| C04 | Reject invalid authentication after reset | 5:08:22 PM code 50133; 5:08:36 PM code 50126 | Pass for observed failures; exact entered password cannot be verified | [C04](../evidence/part-c/04-password-reset-sign-ins.png) |
| C05 | Recover authentication | 5:08:48 PM interrupted (50055); 5:09:24 and 5:09:26 PM success (0) | Pass | [C04](../evidence/part-c/04-password-reset-sign-ins.png) |
| C06 | First sign-in for every employee | Only two employees' first sign-ins are demonstrated here | Not run / not evidenced for other employees | [C01](../evidence/part-c/01-initial-sign-ins.png) |

## Part D — Offboarding and recovery

| ID | Check | My observations | Result | Evidence |
| --- | --- | --- | --- | --- |
| D01 | Establish working contractor account | Successful sign-ins at 6:59:10 and 6:59:11 PM | Pass | [D01](../evidence/part-d/01-contractor-baseline.png), [D04](../evidence/part-d/04-denied-sign-in.png) |
| D02 | Disable contractor | 7:07:05 PM, AccountEnabled true → false | Pass | [D02](../evidence/part-d/02-account-disabled.png), [D06](../evidence/part-d/06-offboarding-audit.png) |
| D03 | Revoke sign-in sessions | Token-validity update at 7:08:10 PM; profile shows sessions valid from 7:08 PM (previously 6:59 PM) | Pass for recorded revocation action | [D01](../evidence/part-d/01-contractor-baseline.png), [D03](../evidence/part-d/03-session-revocation.png), [D06](../evidence/part-d/06-offboarding-audit.png) |
| D04 | Verify disabled account cannot sign in | 7:09:51 PM failure with code 50057 | Pass | [D04](../evidence/part-d/04-denied-sign-in.png) |
| D05 | Soft-delete contractor | 7:24:33 PM Success; deleted user view lists recovery window | Pass | [D05](../evidence/part-d/05-soft-deleted-user.png), [D06](../evidence/part-d/06-offboarding-audit.png) |
| D06 | Restore contractor | 7:26:35 PM Success; profile restored and disabled | Pass | [D06](../evidence/part-d/06-offboarding-audit.png), [D07](../evidence/part-d/07-restored-disabled.png) |
| D07 | Compare restored Object ID with baseline | Same ID observed by reviewing original screenshots; IDs now masked | Pass in private evidence; public comparison not independently reproducible | [D01](../evidence/part-d/01-contractor-baseline.png), [D07](../evidence/part-d/07-restored-disabled.png) |
| D08 | Confirm restored account remains disabled | Account enabled = No | Pass (adapted end state) | [D07](../evidence/part-d/07-restored-disabled.png) |
| D09 | Re-enable restored contractor and retest | Intentionally omitted | Not run (intentional deviation) | [Deviations](deviations.md) |
| D10 | Validate termination of every existing application session | No app-level session or token lifetime test captured | Not run | [Security findings](security-findings.md) |

I do not claim that every test passed. The account settings and logs reflect the state I observed during the lab.
