# Microsoft Entra ID — IAM Engineering Portfolio

**Quintez Pearson | Identity and Access Management portfolio**

I use this repository to document my hands-on experience designing, implementing, administering, and troubleshooting identity and access management solutions in a dedicated Microsoft Entra ID lab tenant.

My focus includes identity lifecycle management, security group administration, dynamic membership automation, role-based access control (RBAC), delegated administration, least privilege, privileged access governance, enterprise application integration, SAML 2.0 single sign-on, application entitlement management, security troubleshooting, and operational validation.

## Labs

| Lab | Scope | Status |
|---|---|---|
| [Lab 01 — Identity Lifecycle Management](./lab-01-identity-lifecycle-management) | User provisioning, credential recovery, offboarding, and identity recovery | Executed with documented deviations |
| [Lab 02 — Security Group Management and Dynamic Membership Automation](https://github.com/Quintez1/entra-id-lab02-security-group-management) | Assigned and dynamic security groups, P2 licensing, automated membership changes, validation, and rollback | Membership lifecycle verified; application access not tested |
| [Lab 03 — Administrative Units & Scoped RBAC](https://github.com/Quintez1/lab-03-entra-admin-units-rbac) | Administrative units, scoped delegation, least privilege, MFA validation, audit investigation, and RBAC troubleshooting | Delegation validated; contractor offboarding preserved |
| [Lab 04 — Roles & Administrators](https://github.com/Quintez1/lab-04-entra-roles-emergency-access) | Emergency access, privileged access governance, least privilege, role remediation, and scoped RBAC troubleshooting | Two emergency accounts validated; excessive Global Administrator access removed; cross-scope password reset denied |
| [Lab 05 — Enterprise Applications & SAML SSO](https://github.com/Quintez1/lab-05-entra-enterprise-apps-saml-sso) | Enterprise application integration, SAML 2.0 federation, application access governance, authentication troubleshooting, and sign-in log correlation | Entra authentication verified; unauthorized access denied (AADSTS50105); service provider session unresolved |

## Project structure

- [Lab walkthrough](lab-01-identity-lifecycle-management/README.md)
- [Evidence index](lab-01-identity-lifecycle-management/evidence/README.md)
- [Test results](lab-01-identity-lifecycle-management/reports/test-results.md)
- [Troubleshooting report](lab-01-identity-lifecycle-management/reports/troubleshooting.md)
- [User register](lab-01-identity-lifecycle-management/reports/user-register.csv)
- [Security findings](lab-01-identity-lifecycle-management/reports/security-findings.md)
- [Scope and deviations](lab-01-identity-lifecycle-management/reports/deviations.md)

## Project structure

Each lab is maintained in a dedicated repository and includes relevant technical documentation, configuration evidence, and operational validation.

Depending on the lab, documentation includes:

- Implementation walkthroughs
- Architecture and authentication flow diagrams
- Sanitized configuration evidence
- Security control validation and test results
- Incident investigation and troubleshooting reports
- Identity, access, application, and certificate registers
- Access request and governance documentation
- Security findings, limitations, and lessons learned

## Portfolio scope and responsible disclosure

I maintain a dedicated Microsoft Entra ID lab tenant to develop and demonstrate practical identity and access management skills across identity lifecycle management, access governance, privileged access, delegated administration, enterprise applications, and SAML federation.

I document successful implementations, configuration deviations, troubleshooting investigations, security control validation, and unresolved issues. I distinguish verified outcomes from expected behavior, simulated governance workflows, and recommended improvements.

Screenshots represent actual lab activity and are cropped or irreversibly masked to protect sensitive information. Administrative account identifiers, full UPNs, tenant domains, object identifiers, IP addresses, credentials, session information, and raw authentication tokens are excluded or redacted.

Fictional test identities and synthetic operational register identifiers are retained to provide context. Results reflect the conditions observed during each individual lab and do not represent a live production security assessment.

## Repository use

I maintain this repository as a centralized technical portfolio demonstrating my hands-on IAM engineering and operational capabilities rather than as deployable infrastructure.

Each individual lab repository documents my implementation decisions, security validation, troubleshooting methodology, evidence limitations, and lessons learned.

This portfolio is continuously expanded as I develop additional skills in enterprise identity security, authentication, authorization, and access governance.
