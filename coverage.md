# CCDV-F coverage by decision

Use the [English outline](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) checked on December 17, 2026. These editorial IDs follow the skill headings in each domain of version 1.1. Practice means the linked exercise supplies inputs and an explained decision. Each row links to the additional lab in the relevant lesson. Review the worked example and main exercise there as well. Live configuration, service access and operational behavior still require validation in the relevant client.

## 1. Agents and Workflows (17%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 1.1 | Select a control pattern and runtime | [Lab 1.1 Split an investigation](notes/agents/choose-who-controls-the-workflow/README.md#lab-11-split-an-investigation) | Practice |
| 1.2 | Build a bounded loop with an enforceable check | [Lab 1.2 Test both entry points](notes/agents/put-required-checks-in-the-agent-loop/README.md#lab-12-test-both-entry-points) | Practice |
| 1.3 | Identify a lost result or missing termination rule | [Lab 1.3 Distinguish isolation from amnesia](notes/agents/stop-an-agent-that-keeps-searching/README.md#lab-13-distinguish-isolation-from-amnesia) | Practice |

## 2. Applications and Integration (20%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 2.1 | Reconstruct message blocks and choose an execution mode | [Lab 2.1 Route two image workloads](notes/integration/complete-a-messages-api-tool-turn/README.md#lab-21-route-two-image-workloads) | Practice |
| 2.2 | Verify content, session scope and response shape | [Lab 2.2 Handle a mixed upload](notes/integration/trace-what-crosses-the-application-boundary/README.md#lab-22-handle-a-mixed-upload) | Practice |
| 2.3 | Separate environment settings from release artifacts | [Lab 2.3 Locate a missing instruction](notes/integration/reproduce-the-configuration-behind-a-release/README.md#lab-23-locate-a-missing-instruction) | Practice |
| 2.4 | Distinguish a partial stream from an uncertain write | [Lab 2.4 Fit recovery inside a deadline](notes/integration/recover-a-stalled-reservation/README.md#lab-24-fit-recovery-inside-a-deadline) | Practice |

## 3. Claude Code (8%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 3.1 | Reproduce the workspace and session policy | [Lab 3.1 Classify a denied action](notes/claude-code/reproduce-a-claude-code-session/README.md#lab-31-classify-a-denied-action) | Practice |
| 3.2 | Choose and package an extension | [Lab 3.2 Write a discovery test](notes/claude-code/package-a-repeatable-code-review/README.md#lab-32-write-a-discovery-test) | Practice |

## 4. Eval, Testing, and Debugging (10%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 4.1 | Calibrate a grader and choose denominators | [Lab 4.1 Write a release gate](notes/evaluation/calibrate-an-evaluation-against-human-labels/README.md#lab-41-write-a-release-gate) | Practice |
| 4.2 | Isolate integration errors from model behavior | [Lab 4.2 Recover a skipped action](notes/evaluation/find-the-first-incorrect-trace-event/README.md#lab-42-recover-a-skipped-action) | Practice |

## 5. Model Selection and Optimization (12%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 5.1 | Distinguish sampling variation from budget limits | [Lab 5.1 Test an effort change](notes/models/budget-a-variable-generation/README.md#lab-51-test-an-effort-change) | Practice |
| 5.2 | Compare eligible tiers and plan a controlled rollout | [Lab 5.2 Check a hidden regression](notes/models/select-a-model-under-hard-limits/README.md#lab-52-check-a-hidden-regression) | Practice |
| 5.3 | Quantify cache savings and locate dominant spend | [Lab 5.3 Move the changing field](notes/models/calculate-the-value-of-a-cache-hit/README.md#lab-53-move-the-changing-field) | Practice |

## 6. Prompt and Context Engineering (15%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 6.1 | Preserve verified state through context reduction | [Lab 6.1 Balance the next turn](notes/context/compress-a-session-without-losing-decisions/README.md#lab-61-balance-the-next-turn) | Practice |
| 6.2 | Revise an instruction and test the boundary | [Lab 6.2 Prevent example memorization](notes/context/rewrite-a-prompt-from-a-failing-example/README.md#lab-62-prevent-example-memorization) | Practice |
| 6.3 | Check completion, schema and application invariants | [Lab 6.3 Handle a misleading fallback](notes/context/validate-a-structured-response-before-use/README.md#lab-63-handle-a-misleading-fallback) | Practice |
| 6.4 | Ground a response and preserve missing information | [Lab 6.4 Find the stale result](notes/context/ground-each-claim-in-a-passage/README.md#lab-64-find-the-stale-result) | Practice |

## 7. Security and Safety (8%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 7.1 | Contain untrusted instructions during extraction | [Lab 7.1 Test the useful path](notes/safety/keep-imported-text-out-of-the-control-path/README.md#lab-71-test-the-useful-path) | Practice |
| 7.2 | Enforce scope and expiry at execution | [Lab 7.2 Prevent double consumption](notes/safety/bind-approval-to-the-exact-action/README.md#lab-72-prevent-double-consumption) | Practice |
| 7.3 | Choose credential scope and monitor rotation | [Lab 7.3 Verify a planned rotation](notes/safety/separate-client-identity-from-service-credentials/README.md#lab-73-verify-a-planned-rotation) | Practice |

## 8. Tools and MCP (10%)

| ID | Decision | Lesson or exercise | Scope |
| --- | --- | --- | --- |
| 8.1 | Define a tool schema and shape its response | [Lab 8.1 Specify the input contract](notes/tools/design-a-narrow-inventory-tool/README.md#lab-81-specify-the-input-contract) | Practice |
| 8.2 | Choose MCP primitives, transport and authorization | [Lab 8.2 Plan a deployment check](notes/tools/connect-an-mcp-catalog-server/README.md#lab-82-plan-a-deployment-check) | Practice |
| 8.3 | Assign a capability to the right mechanism | [Lab 8.3 Avoid an unnecessary server](notes/tools/choose-between-a-skill-and-a-service/README.md#lab-83-avoid-an-unnecessary-server) | Practice |
