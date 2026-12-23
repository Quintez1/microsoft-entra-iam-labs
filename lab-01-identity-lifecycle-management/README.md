# Lab 01 — Identity Lifecycle Management
## User Administration Fundamentals

**Author:** Quintez Pearson  
**Platform:** Microsoft Entra ID (Free learning tenant)  
**Lab date:** December 22, 2026 (local time, Eastern)  
**Status:** Guided exercise executed with documented changes; final contractor reactivation intentionally omitted.

## Objective

Practice managing identities through the joiner, mover and leaver lifecycle using the Microsoft Entra admin experience. Validate actions with profile properties, sign-in logs, audit logs and the deleted-users recovery view rather than relying solely on portal notifications.

## Environment and scope

- Dedicated cloud learning tenant, named IAM Lab; security defaults enabled.
- Six fictional cloud member users plus a separate administrative identity.
- Five employees created manually and one contractor through CSV bulk creation following troubleshooting.
- United States chosen for the lab's user usage locations.
- No production users, custom automation, Conditional Access implementation, or production access certification claimed.

## Lifecycle at a glance

| Stage | Activity | Observed result |
| --- | --- | --- |
| Prepare | Configure tenant baseline and plan user attributes | Security defaults enabled; synthetic roster established |
| Joiner | Create employees, bulk-create contractor, configure manager | Seven directory users including administrator; contractor creation recovered after failure |
| Mover | Promote Finance Analyst | Audit shows job title changed to Senior Finance Analyst |
| Credential recovery | Reset employee password and test sign-in | Reset succeeded; sign-in recovered after failed/interrupted attempts |
| Leaver | Disable contractor, revoke sessions and test access | Account disabled; sign-in failed with 50057 |
| Recover | Soft-delete and restore contractor | Restore succeeded; account remained disabled |

## Part A — Prepare the directory

Confirmed directory security defaults, selected a US-oriented fictional organizational dataset, and maintained a user register. The administrative identity is excluded from the register and its identifiers are redacted from screenshots.

![Security defaults enabled](evidence/part-a/01-security-defaults.png)

## Part B — Provision identities

Created Felicia Dennis (Finance), Freddy Diaz (Finance), Sally Davis (Sales), Henry Dukes (HR), and India Douglas (IT) manually. Set Freddy's manager to Felicia. The contractor, Caleb Dawson, was created using a CSV after four failed bulk operations. The error concerned the usageLocation property; omitting that optional field permitted creation, and the location was subsequently set in the portal.

![Directory inventory showing seven users](evidence/part-b/02-user-inventory.png)

See the [register](reports/user-register.csv) for the documented roster and [troubleshooting report](reports/troubleshooting.md) for the failed operations, workaround and evidence limitations.

## Part C — Manage changes and credentials

1. Tested first sign-ins for Felicia and Henry. Initial interruptions (50055) were followed by successful sign-ins (0).
2. Promoted Freddy from Finance Analyst to Senior Finance Analyst. The modified-properties audit records the old and new titles; the original identity was retained.
3. Performed an administrative password reset for Henry. Sign-in logs record errors 50133 and 50126, interruption 50055, and subsequent success. The exact credential entered in the failed attempt is not captured.

![Promotion audit](evidence/part-c/02-promotion-audit.png)

[Part C evidence and results](reports/test-results.md#part-c--identity-management)

## Part D — Offboard and recover an identity

Caleb first authenticated successfully. Disabled the account, revoked sessions, and attempted to sign in again. The sign-in attempt failed with code 50057 (disabled account). Soft-deleted the user and verified the deleted-users view, then restored the identity. The final profile shows account enabled = No; the original and restored object IDs matched in the private evidence.

![Contractor denied sign-in after offboarding](evidence/part-d/04-denied-sign-in.png)

![Audit timeline showing disable, session-related update, delete and restore](evidence/part-d/06-offboarding-audit.png)

![Restored contractor remains disabled](evidence/part-d/07-restored-disabled.png)

**Final disposition:** restored but disabled. Re-enabling the contractor and post-reactivation authentication were not performed; this differs from the original lab. Session revocation is not evidence that every application session or outstanding access token immediately terminated.

## Documentation and verification

- [Evidence index — all 15 screenshots](evidence/README.md)
- [Test results and limitations](reports/test-results.md)
- [Troubleshooting — CSV provisioning](reports/troubleshooting.md)
- [User register](reports/user-register.csv)
- [Security findings and recommended next steps](reports/security-findings.md)
- [Guided vs. independently adapted work and deviations](reports/deviations.md)

## Acknowledgment

Based on The IAM Lab IAM Analyst curriculum, Module 01 — Users. Screenshots are sanitized derivatives of the learner's own captures. The portfolio narrative is an AI-assisted reconstruction from the actual evidence and supplied conversation; where verification is incomplete, that is stated.
