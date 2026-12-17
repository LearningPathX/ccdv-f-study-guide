# Security and Safety

[CCDV-F home](../../README.md) · Domain 7 · 8% · [Browse readings](#study-resources)

**What limits the effect of a bad instruction?** Treat imported text as evidence, enforce approvals outside the model and keep client requests separate from service credentials.

Start with [Keep imported text out of the control path](keep-imported-text-out-of-the-control-path/README.md).

1. Mark the origin of each input.
2. Restrict available actions and destinations.
3. Verify how authorization expires.

## Try it

A reviewer approves a draft for an internal group. Can the assistant forward it to a supplier?

**Answer.** No. The destination changed. Obtain a new review and check that policy permits external delivery.

<a id="study-resources"></a>

## Explore by topic

### Keep imported text out of the control path

Can a supplier note authorize an outbound message? No. The note can supply facts about the delivery. Authorization must come from an authenticated source with permission for the requested destination.

[Practice this decision](keep-imported-text-out-of-the-control-path/README.md) · 11 min

- [AI Application Security](https://learningpathx.com/material/CCDV-F/ai-application-security.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__safety) *Material*
- [Securing Claude Applications with Guardrails, Hooks, and Secret Management](https://learningpathx.com/news/securing-claude-applications-with-guardrails-hooks-and-secret-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__safety) *Guide*

### Bind approval to the exact action

What should invalidate a prior approval? Any material change to the approved action, target, payload or validity period should trigger a fresh decision under the applicable policy.

[Practice this decision](bind-approval-to-the-exact-action/README.md) · 11 min

- [Guardrails and Safe Deployment](https://learningpathx.com/material/CCDV-F/guardrails-and-safe-deployment.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__safety) *Material*
- [Claude Hooks](https://learningpathx.com/material/CCDV-F/claude-hooks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__safety) *Material*

### Separate client identity from service credentials

Where should an application keep the key used for inference? Keep the service credential on a trusted backend. Authenticate the caller separately and apply the caller’s access rules before forwarding a request.

[Practice this decision](separate-client-identity-from-service-credentials/README.md) · 11 min

- [Identity, Secrets, and Key Management](https://learningpathx.com/material/CCDV-F/identity-secrets-and-key-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__safety) *Material*
