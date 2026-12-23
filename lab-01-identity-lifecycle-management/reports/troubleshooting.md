# Troubleshooting report — Contractor bulk creation

## Incident

Caleb Dawson was the outstanding user after I created five employees manually. I submitted a bulk Create Users CSV to Microsoft Entra ID. I learned that a submission or validation notification did not establish successful provisioning. I found four failed attempts in the asynchronous bulk-operation results at approximately 3:52–3:54 PM on December 22, 2026.

![Four failed Create Users operations](../evidence/part-b/01-bulk-operation-failures.png)

I recorded this failure reason from the operation output (identifier omitted):

```text
Status: Failed
FailureReason: Invalid value specified for property 'usageLocation' of resource 'User'.
```

This is my recorded error message, not an attached raw log.

## Investigation and resolution

1. I checked bulk-operation results rather than treating upload acceptance as completion.
2. I identified usageLocation as the rejected property using the error message.
3. I reviewed the intended CSV format and US usage code. The prepared template used US, but I cannot establish the exact contents of the edited upload that reached the backend.
4. I removed the optional usageLocation value and retried the contractor creation.
5. I verified the contractor appeared in the directory inventory with the other five test identities.
6. I set the appropriate US usage location in the portal after creation; the later contractor profile confirms United States.

![Inventory after the workaround](../evidence/part-b/02-user-inventory.png)

![Final contractor profile showing United States](../evidence/part-d/07-restored-disabled.png)

## Root cause versus evidence

The backend explicitly identified usageLocation as invalid. I confirmed that the contractor appeared after the workaround. I did not establish the precise cause (for example, input formatting, header/template mismatch, or service behavior). I did not capture a successful bulk-job receipt, so I cannot infer an exact success timestamp from the inventory alone.

## Prevention and lessons learned

- I will use the portal's current template instead of assuming a previous layout is still valid.
- I will validate required columns and intended country/region values before submission.
- I will separate optional-field troubleshooting from required identity creation; change one variable at a time.
- I will inspect every asynchronous result and confirm the user appears before declaring provisioning successful.
- I will complete necessary missing attributes manually and verify the resulting profile before license assignment or downstream access.
- I will not commit a provisioning CSV containing initial passwords or live tenant identifiers; retain a separate noncredential user register.

**Outcome:** I verified that the contractor account exists and that its usage location is United States in the later profile evidence. I retained the original CSV failures in my test results to document the troubleshooting process.
