# Evidence index

I included 15 sanitized PNGs derived from my actual lab screenshots. They were resized as needed, cropped to relevant portal content, irreversibly masked with solid black pixels where needed, and re-encoded as flattened PNGs with metadata stripped. No content was fabricated, repainted or generated. Original screenshots remain private. I retained the fictional display names to make my scenarios readable while keeping live account identifiers and network data private.

All captured portal activity is dated December 22, 2026 local time, even where original attachment filenames use December 23 UTC. I list the original capture filenames below for provenance, not as links to the private originals.

| Evidence | Actual source attachment | What it establishes / limitation |
| --- | --- | --- |
| [A01 — Security defaults](part-a/01-security-defaults.png) | image(10).webp | Enabled control; not individual MFA evidence |
| [B01 — Failed bulk operations](part-b/01-bulk-operation-failures.png) | image(20261222-205444).webp | Four failed runs; specific error recorded in my troubleshooting report |
| [B02 — User inventory](part-b/02-user-inventory.png) | image(20261222-205844).webp | Seven members; administrator row and UPN column masked |
| [B03 — Manager and job profile](part-b/03-manager-and-job-profile.png) | Screenshot 2026-12-22 170200.webp | Freddy baseline Finance Analyst, manager Felicia; employee ID masked |
| [C01 — First sign-ins](part-c/01-initial-sign-ins.png) | image(20261222-215516).webp | Felicia and Henry interrupted then successful; request IDs masked and IP column cropped |
| [C02 — Promotion audit](part-c/02-promotion-audit.png) | image(20261222-220455).webp | Old/new JobTitle; target identifiers masked |
| [C03 — Password reset audit](part-c/03-password-reset-audit.png) | image(20261222-221014).webp | Admin reset and related successful operations; actors and targets cropped |
| [C04 — Reset sign-ins](part-c/04-password-reset-sign-ins.png) | image(20261222-232840).webp | Henry's sign-in failure, interruption and recovery; IDs and administrator masked |
| [D01 — Contractor baseline](part-d/01-contractor-baseline.png) | image(20261223-000636).webp | Identity properties and pre-revocation timestamp; UPN/Object ID masked |
| [D02 — Account disabled](part-d/02-account-disabled.png) | image(20261223-003128).webp | AccountEnabled true → false; target masked |
| [D03 — Session revocation](part-d/03-session-revocation.png) | image(20261223-000857).webp | Session-valid-from timestamp advanced, account disabled; identifiers masked |
| [D04 — Denied sign-in](part-d/04-denied-sign-in.png) | image(20261223-002142).webp | Successful baseline then disabled-account failure 50057 |
| [D05 — Deleted user](part-d/05-soft-deleted-user.png) | image(20261223-002531).webp | Soft-deleted contractor and scheduled permanent deletion date before restoration; IDs masked |
| [D06 — Offboarding audit](part-d/06-offboarding-audit.png) | image(20261223-003011).webp | Ordered disable, token-validity update, delete, restore operations; actors/targets cropped |
| [D07 — Restored disabled](part-d/07-restored-disabled.png) | image(20261223-002753).webp | Restored contractor, retained job attributes, US location and Account enabled = No; identifiers masked |

I included selected evidence rather than a full chronological log. My [test matrix](../reports/test-results.md) explains what each test establishes and what it does not.
