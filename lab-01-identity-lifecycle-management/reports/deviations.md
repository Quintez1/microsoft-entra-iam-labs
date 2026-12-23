# Lab scope, adaptations and deviations

## How I approached the lab

I completed a guided user administration exercise covering manual and bulk provisioning, manager assignment, first sign-ins, job-title changes, administrative password reset, account disabling, session revocation, deletion and restoration.

I adapted the scenario to a fictional US-based organization with my own user names and aliases. I investigated bulk provisioning errors using operation results, applied a workaround, checked the resulting account, and reviewed audit and sign-in logs. I also chose to keep the restored contractor disabled. I describe these as practical adaptations and troubleshooting within a guided lab, not independent architecture design or a production engineering engagement.

## Changes I made during execution

| Topic | Initial plan or expected workflow | My execution | Impact / disposition |
| --- | --- | --- | --- |
| Names and aliases | Example roster; first-name dot last-name convention | I used custom names and first initial + surname | Same identity concepts |
| Geography | UK example | I selected United States | Contractor location corrected after bulk creation |
| Creation split | Two manually, four by CSV | I created five manually and one via CSV | I practiced both techniques with a smaller bulk batch |
| Bulk template | Expected version/header arrangement | The portal template available to me had 17 columns and a sample row | I used the current portal template for troubleshooting |
| Bulk creation | Expected straightforward import | I encountered four failed operations, omitted optional usageLocation, retried, and assigned location later | Exact backend root cause remains unproven |
| First sign-ins | Validate initial authentication | I tested two employees and separately authenticated the contractor | I do not claim all users completed onboarding |
| Restore + re-enable | Restore, re-enable and update the register | I restored Caleb but intentionally did not re-enable or retest him | Final account state is restored and disabled |
| Evidence | Maintain a register and portal evidence | My portfolio includes sanitized screenshots, test results, troubleshooting and findings | Raw identifiers and secrets are excluded |

## Evidence integrity and omissions

- I excluded credential-bearing CSVs and raw screenshots from my portfolio.
- My evidence index identifies the actual source captures; the included images have been sanitized.
- My private evidence shows matching baseline and restored Object IDs for Caleb. The IDs are masked, so a public reviewer cannot repeat the exact comparison.
- Some register attributes reflect my plan or reported account state, rather than individual screenshot verification.
- Timestamps reflect the captured local portal time.
- I do not claim that unperformed tests passed or that this lab establishes production compliance.
