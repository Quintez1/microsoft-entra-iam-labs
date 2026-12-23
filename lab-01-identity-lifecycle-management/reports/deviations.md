# Guided scope, adaptations and deviations

## Attribution and work classification

**Guided:** The IAM Lab, IAM Analyst curriculum, Module 01 — Users supplied the lifecycle scenario and instructions: plan identities, create users manually and via CSV, assign a manager, test first sign-ins, update a job title, reset a password, disable and revoke sessions, test denied access, delete and restore the contractor, and re-enable the restored user.

**Learner-led adaptations / practical troubleshooting:** Quintez customized the fictional names, username convention and geography; created most users manually; investigated the CSV provisioning failures using the operation results; applied the optional-field workaround; reviewed actual audit and sign-in evidence; and retained the restored contractor in a disabled state. These are adaptations to a guided exercise, not an independent architecture, automation implementation, or production engineering engagement. The conversation provided assistance with lab execution and diagnosis.

**AI-assisted documentation:** The repository's Markdown, structured reports, register, screenshot selection and redaction were prepared from the provided guide, learner's messages and captured screenshots. The underlying portal actions were performed by the learner. No synthetic screenshot or invented test result was added.

## Differences from the original guide

| Topic | Guide | Actual execution | Impact / disposition |
| --- | --- | --- | --- |
| Names and aliases | Example fictional roster; first-name dot last-name convention | Custom roster using first initial + surname | Adapted to learner preference; same identity concepts |
| Geography | UK example | United States lab location | Regional setting adapted; contractor corrected after bulk creation |
| Creation split | Two manually, four by CSV | Five manually, one via CSV | Both techniques practiced; smaller bulk-create batch |
| Bulk template | Guide describes version/header arrangement | Portal template had 17 columns and sample row; guide layout did not exactly match | Treat current template as authoritative for actual input; troubleshooting documented |
| Bulk creation | Expected straightforward successful import | Four failed operations; omitted optional usageLocation, retried, assigned location later | Failure retained as evidence; exact backend cause unproven |
| First sign-ins | Follow guided first-login validation | Two employees tested, contractor separately authenticated | No claim all users completed onboarding |
| Restore + re-enable | Restore, enable, update register to Enabled | Restored Caleb; account remained disabled; no re-enable or re-test | Intentional end-state change; original final re-enable step not completed |
| Evidence | Keep lab tracker and portal evidence | Security-focused portfolio including sanitized screenshots, a test matrix, troubleshooting and findings | Public artifact differs from private lab record; raw IDs and secrets excluded |

## Evidence integrity and omissions

- Original guide and credential-bearing CSVs are not redistributed.
- All screenshot derivatives originate from actual conversation attachments; the screenshot index maps them to the original filenames.
- Private original screenshots permit Object ID comparison for Caleb; masking intentionally prevents a public reviewer from repeating the exact ID comparison.
- Some test-user attributes and final states in the register are learner-reported or planned, not individually established by the included screenshots.
- Date and timestamps reflect captured local portal time, not the date of any future upload.
- No claim that unperformed tests passed. No production deployment, independent engineering project, or certification implied.
