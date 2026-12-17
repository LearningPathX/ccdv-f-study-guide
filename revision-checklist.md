# CCDV-F revision checklist

Use the [coverage map](coverage.md) to revisit each decision. Check an activity after producing the answer and explaining the evidence.

## Agents and Workflows

- [ ] [Choose who controls the workflow](notes/agents/choose-who-controls-the-workflow/README.md) — Does an unpredictable input require an autonomous agent?
- [ ] [Lab 1.1 Split an investigation](notes/agents/choose-who-controls-the-workflow/README.md#lab-11-split-an-investigation) — Select a control pattern and runtime.
- [ ] [Put required checks in the agent loop](notes/agents/put-required-checks-in-the-agent-loop/README.md) — Where should a mandatory approval check run?
- [ ] [Lab 1.2 Test both entry points](notes/agents/put-required-checks-in-the-agent-loop/README.md#lab-12-test-both-entry-points) — Build a bounded loop with an enforceable check.
- [ ] [Stop an agent that keeps searching](notes/agents/stop-an-agent-that-keeps-searching/README.md) — How can a successful lookup cause an infinite loop?
- [ ] [Lab 1.3 Distinguish isolation from amnesia](notes/agents/stop-an-agent-that-keeps-searching/README.md#lab-13-distinguish-isolation-from-amnesia) — Identify a lost result or missing termination rule.

## Applications and Integration

- [ ] [Complete a Messages API tool turn](notes/integration/complete-a-messages-api-tool-turn/README.md) — What has to travel back with a client tool result?
- [ ] [Lab 2.1 Route two image workloads](notes/integration/complete-a-messages-api-tool-turn/README.md#lab-21-route-two-image-workloads) — Reconstruct message blocks and choose an execution mode.
- [ ] [Trace what crosses the application boundary](notes/integration/trace-what-crosses-the-application-boundary/README.md) — Why can the desktop assistant answer a question that the web app cannot?
- [ ] [Lab 2.2 Handle a mixed upload](notes/integration/trace-what-crosses-the-application-boundary/README.md#lab-22-handle-a-mixed-upload) — Verify content, session scope and response shape.
- [ ] [Reproduce the configuration behind a release](notes/integration/reproduce-the-configuration-behind-a-release/README.md) — What should you save when an evaluation passes?
- [ ] [Lab 2.3 Locate a missing instruction](notes/integration/reproduce-the-configuration-behind-a-release/README.md#lab-23-locate-a-missing-instruction) — Separate environment settings from release artifacts.
- [ ] [Recover a stalled reservation](notes/integration/recover-a-stalled-reservation/README.md) — Can a stream end before the warehouse operation does?
- [ ] [Lab 2.4 Fit recovery inside a deadline](notes/integration/recover-a-stalled-reservation/README.md#lab-24-fit-recovery-inside-a-deadline) — Distinguish a partial stream from an uncertain write.

## Claude Code

- [ ] [Reproduce a Claude Code session](notes/claude-code/reproduce-a-claude-code-session/README.md) — Which session details make a local review reproducible?
- [ ] [Lab 3.1 Classify a denied action](notes/claude-code/reproduce-a-claude-code-session/README.md#lab-31-classify-a-denied-action) — Reproduce the workspace and session policy.
- [ ] [Package a repeatable code review](notes/claude-code/package-a-repeatable-code-review/README.md) — How should a team share one review across several repositories?
- [ ] [Lab 3.2 Write a discovery test](notes/claude-code/package-a-repeatable-code-review/README.md#lab-32-write-a-discovery-test) — Choose and package an extension.

## Eval, Testing, and Debugging

- [ ] [Calibrate an evaluation against human labels](notes/evaluation/calibrate-an-evaluation-against-human-labels/README.md) — Can a grader agree with reviewers most of the time and still be unsafe?
- [ ] [Lab 4.1 Write a release gate](notes/evaluation/calibrate-an-evaluation-against-human-labels/README.md#lab-41-write-a-release-gate) — Calibrate a grader and choose denominators.
- [ ] [Find the first incorrect trace event](notes/evaluation/find-the-first-incorrect-trace-event/README.md) — Should a wrong label trigger a prompt rewrite?
- [ ] [Lab 4.2 Recover a skipped action](notes/evaluation/find-the-first-incorrect-trace-event/README.md#lab-42-recover-a-skipped-action) — Isolate integration errors from model behavior.

## Model Selection and Optimization

- [ ] [Budget a variable generation](notes/models/budget-a-variable-generation/README.md) — Why does a response sometimes end halfway through a list?
- [ ] [Lab 5.1 Test an effort change](notes/models/budget-a-variable-generation/README.md#lab-51-test-an-effort-change) — Distinguish sampling variation from budget limits.
- [ ] [Select a model under hard limits](notes/models/select-a-model-under-hard-limits/README.md) — Which tier should handle a live review?
- [ ] [Lab 5.2 Check a hidden regression](notes/models/select-a-model-under-hard-limits/README.md#lab-52-check-a-hidden-regression) — Compare eligible tiers and plan a controlled rollout.
- [ ] [Calculate the value of a cache hit](notes/models/calculate-the-value-of-a-cache-hit/README.md) — How much can a reusable prompt prefix save?
- [ ] [Lab 5.3 Move the changing field](notes/models/calculate-the-value-of-a-cache-hit/README.md#lab-53-move-the-changing-field) — Quantify cache savings and locate dominant spend.

## Prompt and Context Engineering

- [ ] [Compress a session without losing decisions](notes/context/compress-a-session-without-losing-decisions/README.md) — What must survive when a long session is shortened?
- [ ] [Lab 6.1 Balance the next turn](notes/context/compress-a-session-without-losing-decisions/README.md#lab-61-balance-the-next-turn) — Preserve verified state through context reduction.
- [ ] [Rewrite a prompt from a failing example](notes/context/rewrite-a-prompt-from-a-failing-example/README.md) — How do you repair a prompt that marks every late order urgent?
- [ ] [Lab 6.2 Prevent example memorization](notes/context/rewrite-a-prompt-from-a-failing-example/README.md#lab-62-prevent-example-memorization) — Revise an instruction and test the boundary.
- [ ] [Validate a structured response before use](notes/context/validate-a-structured-response-before-use/README.md) — Can a schema-valid object still be wrong?
- [ ] [Lab 6.3 Handle a misleading fallback](notes/context/validate-a-structured-response-before-use/README.md#lab-63-handle-a-misleading-fallback) — Check completion, schema and application invariants.
- [ ] [Ground each claim in a passage](notes/context/ground-each-claim-in-a-passage/README.md) — When is a citation sufficient?
- [ ] [Lab 6.4 Find the stale result](notes/context/ground-each-claim-in-a-passage/README.md#lab-64-find-the-stale-result) — Ground a response and preserve missing information.

## Security and Safety

- [ ] [Keep imported text out of the control path](notes/safety/keep-imported-text-out-of-the-control-path/README.md) — Can a supplier note authorize an outbound message?
- [ ] [Lab 7.1 Test the useful path](notes/safety/keep-imported-text-out-of-the-control-path/README.md#lab-71-test-the-useful-path) — Contain untrusted instructions during extraction.
- [ ] [Bind approval to the exact action](notes/safety/bind-approval-to-the-exact-action/README.md) — What should invalidate a prior approval?
- [ ] [Lab 7.2 Prevent double consumption](notes/safety/bind-approval-to-the-exact-action/README.md#lab-72-prevent-double-consumption) — Enforce scope and expiry at execution.
- [ ] [Separate client identity from service credentials](notes/safety/separate-client-identity-from-service-credentials/README.md) — Where should an application keep the key used for inference?
- [ ] [Lab 7.3 Verify a planned rotation](notes/safety/separate-client-identity-from-service-credentials/README.md#lab-73-verify-a-planned-rotation) — Choose credential scope and monitor rotation.

## Tools and MCP

- [ ] [Design a narrow inventory tool](notes/tools/design-a-narrow-inventory-tool/README.md) — How can a tool prevent confusion between a lookup and a hold?
- [ ] [Lab 8.1 Specify the input contract](notes/tools/design-a-narrow-inventory-tool/README.md#lab-81-specify-the-input-contract) — Define a tool schema and shape its response.
- [ ] [Connect an MCP catalog server](notes/tools/connect-an-mcp-catalog-server/README.md) — How should a host connect to the catalog used by several teams?
- [ ] [Lab 8.2 Plan a deployment check](notes/tools/connect-an-mcp-catalog-server/README.md#lab-82-plan-a-deployment-check) — Choose MCP primitives, transport and authorization.
- [ ] [Choose between a Skill and a service](notes/tools/choose-between-a-skill-and-a-service/README.md) — Does a shared procedure need an MCP server?
- [ ] [Lab 8.3 Avoid an unnecessary server](notes/tools/choose-between-a-skill-and-a-service/README.md#lab-83-avoid-an-unnecessary-server) — Assign a capability to the right mechanism.

## Case

- [ ] [The missing reservation receipt](cases/reservation-timeout/README.md) — Reconcile a timeout, a queued write and a hold receipt. Design a replay test.
