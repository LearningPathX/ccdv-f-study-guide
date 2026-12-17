# Agents and Workflows

[CCDV-F home](../../README.md) · Domain 1 · 17% · [Browse readings](#study-resources)

**Who decides what happens next?** Compare control loops, place checks in the executor and diagnose agents that repeat work or lose evidence between steps.

Start with [Choose who controls the workflow](choose-who-controls-the-workflow/README.md).

1. Separate predictable transitions from open investigation.
2. Identify the runtime owner.
3. Walk the failure path until it stops.

## Try it

A nightly job checks each row against a fixed list. One field needs interpretation. Who should advance the cursor?

**Answer.** The job owns the cursor and the checkpoint. Ask Claude to interpret the field within one step.

<a id="study-resources"></a>

## Explore by topic

### Choose who controls the workflow

Does an unpredictable input require an autonomous agent? Only the steps whose next action depends on new evidence need flexible control. Put stable decisions in code and make the handoff explicit.

[Practice this decision](choose-who-controls-the-workflow/README.md) · 11 min

- [Claude Agent and Workflow Architecture Decision Framework](https://learningpathx.com/news/claude-agent-and-workflow-architecture-decision-framework.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__agents) *Guide*
- [Agent Architecture](https://learningpathx.com/material/CCDV-F/agent-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__agents) *Material*

### Put required checks in the agent loop

Where should a mandatory approval check run? At the point that can prevent execution. The model may suggest an action, but the host must verify its scope before any write.

[Practice this decision](put-required-checks-in-the-agent-loop/README.md) · 11 min

- [Building Claude Agents with the Agent SDK, Custom Loops, and Frameworks](https://learningpathx.com/news/building-claude-agents-with-the-agent-sdk-custom-loops-and-frameworks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__agents) *Guide*
- [Agent Construction with Claude](https://learningpathx.com/material/CCDV-F/agent-construction-with-claude.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__agents) *Material*

### Stop an agent that keeps searching

How can a successful lookup cause an infinite loop? The controller may discard the result or fail to recognize that it already has enough evidence. Check the next request before changing the search prompt.

[Practice this decision](stop-an-agent-that-keeps-searching/README.md) · 11 min

- [Agent Patterns and Frameworks](https://learningpathx.com/material/CCDV-F/agent-patterns-and-frameworks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__agents) *Material*
