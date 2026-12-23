# Security findings

These are my observations from a Free learning tenant, not a production security audit. My recommendations are prospective; I have not implemented them unless stated.

| ID | My observation | Security significance | My recommended follow-up |
| --- | --- | --- | --- |
| S01 | Security defaults enabled ([evidence](../evidence/part-a/01-security-defaults.png)) | Baseline identity protection configured; does not demonstrate MFA for every account | Verify registration, authentication details and exceptions for individual users |
| S02 | Administrative password reset audited ([evidence](../evidence/part-c/03-password-reset-audit.png)) | Credential recovery action traceable | Verify identity before reset; deliver temporary credentials securely; verify subsequent access |
| S03 | Disabled contractor rejected with 50057 ([evidence](../evidence/part-d/04-denied-sign-in.png)) | New tested interactive sign-in was blocked | Confirm access removal across applications, groups, roles, licenses and other grants |
| S04 | Session validity timestamp advanced after disable ([evidence](../evidence/part-d/03-session-revocation.png)) | Refresh/session revocation operation documented; existing access tokens may remain usable until expiry or additional enforcement | Test relying applications, token lifetime and any application-specific session termination |
| S05 | Contractor restored without re-enabling ([evidence](../evidence/part-d/07-restored-disabled.png)) | Directory recovery and access approval are distinct decisions | Require authorization and review entitlements before restoring access; retest if reactivated |
| S06 | No contractor manager/sponsor recorded in the lab register | A real contractor without accountable ownership could complicate approvals and reviews | Assign a sponsor, end date and access review owner in a production design |
| S07 | CSV creation failed on usageLocation ([report](troubleshooting.md)) | A submission receipt can conceal failed onboarding or downstream licensing readiness | Monitor operation results, validate mandatory attributes and reconcile inventory |
| S08 | Audit and sign-in records reviewed ([evidence index](../evidence/README.md)) | Supports investigation, change validation and accountability | Define retention, export and monitoring requirements appropriate to the tenant's licensing |
| S09 | Lab tested a separate administrative identity with broad authority (reported) | Broad privileges facilitate learning but increase risk if used routinely | In production, use least-privilege roles and dedicated administrative workflows |

## Evidence-handling controls

My portfolio contains no passwords, recovery codes, tokens, raw exports, original screenshots, live tenant domains, full UPNs, request IDs, object IDs, or IP addresses. Screenshot identifiers were removed by opaque raster masks or cropping; screenshot metadata was stripped. I use synthetic display names and register IDs to connect my scenarios without exposing real account identifiers. This repository provides no live access to the lab.

## Residual limitations

My evidence does not prove MFA completion per user, exhaustive entitlement removal, termination of every existing app session, administrator least privilege, or post-restoration authentication. I left the contractor disabled. These are future validation areas rather than demonstrated vulnerabilities or claims of production compliance.
