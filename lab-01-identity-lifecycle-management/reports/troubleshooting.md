# Troubleshooting report — Contractor bulk creation

## Incident

Caleb Dawson was the outstanding user after the five employees were created manually. A bulk Create Users CSV was submitted to Microsoft Entra ID. A submission/validation notification alone did not establish successful provisioning. The asynchronous bulk-operation results showed four failed attempts at approximately 3:52–3:54 PM on December 22, 2026.

![Four failed Create Users operations](../evidence/part-b/01-bulk-operation-failures.png)

The user supplied this failure reason directly from the operation output (identifier omitted):

```text
Status: Failed
FailureReason: Invalid value specified for property 'usageLocation' of resource 'User'.
```

This is a text transcription, not an attached raw log.

## Investigation and resolution

1. Checked bulk-operation results rather than treating upload acceptance as completion.
2. Identified usageLocation as the rejected property using the error message.
3. Reviewed the intended CSV format and US usage code. The prepared template used US; the exact contents of the locally edited upload that reached the backend were not independently established.
4. Removed the optional usageLocation value and retried the contractor creation.
5. Verified the contractor appeared in the directory inventory with the other five test identities.
6. Set the appropriate US usage location in the portal after creation; the later contractor profile confirms United States.

![Inventory after the workaround](../evidence/part-b/02-user-inventory.png)

![Final contractor profile showing United States](../evidence/part-d/07-restored-disabled.png)

## Root cause versus evidence

The backend explicitly identified usageLocation as invalid. The workaround was successful in the sense that the contractor appeared after the change. The precise cause (for example, input formatting, header/template mismatch, or service behavior) was not established. No successful bulk-job receipt is included; do not infer an exact success timestamp from the inventory alone.

## Prevention and lessons learned

- Use the portal's current template rather than assuming a guide's older layout.
- Validate required columns and intended country/region values before submission.
- Separate optional-field troubleshooting from required identity creation; change one variable at a time.
- Inspect every asynchronous result and confirm the user appears before declaring provisioning successful.
- Complete necessary missing attributes manually and verify the resulting profile before license assignment or downstream access.
- Never commit a provisioning CSV containing initial passwords or live tenant identifiers; retain a separate noncredential user register.

**Outcome:** Contractor account exists and the usage location is verified in later profile evidence. The original CSV backend failures remain part of the documented test results rather than being omitted.
