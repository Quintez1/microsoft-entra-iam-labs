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

## Portfolio scope and responsible disclosure

I configured and tested the identities in my lab tenant. I customized the user dataset, investigated provisioning failures, and made an intentional decision to leave the recovered contractor disabled. I distinguish those decisions from the guided administrative tasks in my lab report.

The screenshots in my repository show actual lab activity. They are cropped and/or irreversibly masked to protect sensitive information. Real administrative account identifiers, full UPNs, tenant domains, object and request IDs, employee ID fields and IP addresses are excluded or masked. Fictional test display names and synthetic register IDs are retained to connect the scenarios. No raw screenshots, password values, credential-bearing upload CSVs or tenant exports are included. My results reflect the state I observed on December 22, 2026, not a live tenant assessment.

## Repository use

I maintain this as a technical documentation portfolio rather than deployable infrastructure or a runnable automation project. The lab README explains my workflow; the reports record results, evidence limits, and lessons learned.
