# Bind approval to the exact action

[CCDV-F](../../../README.md) / [Security and Safety](../README.md) · Practice lesson · 11 min

**What should invalidate a prior approval?** Any material change to the approved action, target, payload or validity period should trigger a fresh decision under the applicable policy.

[Lab 7.2](#lab-72-prevent-double-consumption)

## Core concepts

Give workers only the capabilities required by their role. Keep read and write permissions distinct. At execution time compare the authenticated actor, requested operation, target, payload version and expiry with the approval record. Fail closed if the decision cannot be verified.

A hook can stop a supported tool event before execution. Also check at the service boundary so a different client cannot bypass the same rule. Record a decision identifier and reason without copying sensitive content.

## Worked example

An editor approves newsletter version 6 for staff. A correction creates version 7. Even with the same recipients, the service pauses until a reviewer authorizes the revised content.

## Practice

An approval permits one print of file F3 at North before 15:00. Requests arrive for F3 at South at 14:40 and F3 at North at 15:00. Decide each outcome.

**Answer key**

Deny the first for a destination mismatch and the second because the cutoff is exclusive. Neither should produce a print receipt. Request an appropriate new decision if printing is still needed.

### Lab 7.2 Prevent double consumption

**Your turn.** Two workers both see a valid single-use approval before either finishes. Which operation must the service make atomic, and what should the second worker observe?

**Lab answer 7.2**

Claim the approval for one operation in a single conditional state transition. The other worker should see the existing claim and reconcile its outcome. An uncertain first attempt must not silently restore the approval.

## References

- [Guardrails and Safe Deployment](https://learningpathx.com/material/CCDV-F/guardrails-and-safe-deployment.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__bind-approval-to-the-exact-action) *Material*
- [Claude Hooks](https://learningpathx.com/material/CCDV-F/claude-hooks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__bind-approval-to-the-exact-action) *Material*
