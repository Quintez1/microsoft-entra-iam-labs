# Microsoft Entra ID — IAM Labs

**Quintez Pearson | Identity and Access Management portfolio**

I use this repository to document my hands-on experience administering Microsoft Entra ID in a dedicated lab tenant. My focus is identity lifecycle management, including user provisioning, credential recovery, access revocation, and troubleshooting. This is a guided lab that I adapted to practice IAM operations, not a production deployment.

## Labs

| Lab | Scope | Status |
| --- | --- | --- |
| [Lab 01 — Identity Lifecycle Management](lab-01-identity-lifecycle-management/README.md) | User administration fundamentals; provisioning, identity changes, credential recovery, offboarding and recovery | Executed with documented deviations; contractor restored and left disabled |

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
