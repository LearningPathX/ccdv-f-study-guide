# Claude Certified Developer – Foundations (CCDV-F) Study Guide

**LearningPathX** · `8 domains` `24 lessons` `48 exercises with answers`

You build applications with Claude. A client times out after requesting a book reservation. Should the worker try again? Start with [Recover a stalled reservation](notes/integration/recover-a-stalled-reservation/README.md) and learn how to check a tool result before showing it to a customer.

**[Investigate the missing receipt](cases/reservation-timeout/README.md)** · [Browse lessons](#ccdv-f-exam-domains-and-study-materials) · [Study offline](#download-the-ccdv-f-study-guide)

## CCDV-F Exam Overview

Anthropic’s Claude Certified Developer – Foundations exam uses scenarios with one or more correct choices. The English guide lists 120 minutes and 70 items, including 10 unscored items. The passing score is 720 on a scaled range of 100 to 1,000. Use the current official guide for exam policies.

## How to Prepare for the CCDV-F Exam

1. Trace the reservation case on paper. Separate the assistant response from evidence of a warehouse write.
2. Try the lesson exercises before checking their answers. Use the linked articles for deeper study. The certification overview also contains a historical v1.0 section. Use v1.1 for the weights below.
3. In an authorized development environment, test a small workflow with a fake tool, a fixed evaluation set and a failure you can reproduce.

## CCDV-F Exam Domains and Study Materials

### [1. Agents and Workflows](notes/agents/README.md)

17% · Who decides what happens next?

1. [Choose who controls the workflow](notes/agents/choose-who-controls-the-workflow/README.md)
2. [Put required checks in the agent loop](notes/agents/put-required-checks-in-the-agent-loop/README.md)
3. [Stop an agent that keeps searching](notes/agents/stop-an-agent-that-keeps-searching/README.md)

### [2. Applications and Integration](notes/integration/README.md)

20% · When can the client report success?

1. [Complete a Messages API tool turn](notes/integration/complete-a-messages-api-tool-turn/README.md)
2. [Trace what crosses the application boundary](notes/integration/trace-what-crosses-the-application-boundary/README.md)
3. [Reproduce the configuration behind a release](notes/integration/reproduce-the-configuration-behind-a-release/README.md)
4. [Recover a stalled reservation](notes/integration/recover-a-stalled-reservation/README.md)

### [3. Claude Code](notes/claude-code/README.md)

8% · Why does a review differ between machines?

1. [Reproduce a Claude Code session](notes/claude-code/reproduce-a-claude-code-session/README.md)
2. [Package a repeatable code review](notes/claude-code/package-a-repeatable-code-review/README.md)

### [4. Eval, Testing, and Debugging](notes/evaluation/README.md)

10% · Which component changed the answer?

1. [Calibrate an evaluation against human labels](notes/evaluation/calibrate-an-evaluation-against-human-labels/README.md)
2. [Find the first incorrect trace event](notes/evaluation/find-the-first-incorrect-trace-event/README.md)

### [5. Model Selection and Optimization](notes/models/README.md)

12% · What buys a better result?

1. [Budget a variable generation](notes/models/budget-a-variable-generation/README.md)
2. [Select a model under hard limits](notes/models/select-a-model-under-hard-limits/README.md)
3. [Calculate the value of a cache hit](notes/models/calculate-the-value-of-a-cache-hit/README.md)

### [6. Prompt and Context Engineering](notes/context/README.md)

15% · Can another person verify the claim?

1. [Compress a session without losing decisions](notes/context/compress-a-session-without-losing-decisions/README.md)
2. [Rewrite a prompt from a failing example](notes/context/rewrite-a-prompt-from-a-failing-example/README.md)
3. [Validate a structured response before use](notes/context/validate-a-structured-response-before-use/README.md)
4. [Ground each claim in a passage](notes/context/ground-each-claim-in-a-passage/README.md)

### [7. Security and Safety](notes/safety/README.md)

8% · What limits the effect of a bad instruction?

1. [Keep imported text out of the control path](notes/safety/keep-imported-text-out-of-the-control-path/README.md)
2. [Bind approval to the exact action](notes/safety/bind-approval-to-the-exact-action/README.md)
3. [Separate client identity from service credentials](notes/safety/separate-client-identity-from-service-credentials/README.md)

### [8. Tools and MCP](notes/tools/README.md)

10% · Where should this capability live?

1. [Design a narrow inventory tool](notes/tools/design-a-narrow-inventory-tool/README.md)
2. [Connect an MCP catalog server](notes/tools/connect-an-mcp-catalog-server/README.md)
3. [Choose between a Skill and a service](notes/tools/choose-between-a-skill-and-a-service/README.md)

## Practice Case — The missing reservation receipt

[Read the trace](cases/reservation-timeout/README.md) and decide what the application can safely display at two different times. All records, rules and the reference solution are included.

## Download the CCDV-F Study Guide

On GitHub, choose **Code → Download ZIP**. Extract the archive and open README.md in a Markdown reader. The 38 Markdown files include a [coverage map](coverage.md), [revision checklist](revision-checklist.md), [change log](CHANGELOG.md) and [correction instructions](CONTRIBUTING.md). Personal study is permitted under the [usage terms](LICENSE.txt). Redistribution or adaptation requires separate permission.

## Frequently Asked Questions

**Do I need a cloud account?**

You can complete the exercises and case offline. The 43 linked articles require internet access. Practicing in a real environment with appropriate permissions is a separate step.

**What does a correct answer demonstrate?**

Each exercise tests a specific decision. The examples use invented data and local policies. They cover selected skills and do not predict an exam result.

## Additional CCDV-F Practice Resources

[Continue on the CCDV-F learning path](https://learningpathx.com/learning-path/CCDV-F?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=readme_start). This practice path follows the earlier outline. It offers 9 of 25 topics free. The other 16 require an exam subscription. Use the v1.1 exam guide for current weights.

## Exam Blueprint and Official References

[Official CCDV-F v1.1 exam guide](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), effective December 7, 2026. We checked the English outline on December 17, 2026. LearningPathX wrote this independent guide without endorsement by Anthropic.
