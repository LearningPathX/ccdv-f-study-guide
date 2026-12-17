# Choose who controls the workflow

[CCDV-F](../../../README.md) / [Agents and Workflows](../README.md) · Practice lesson · 11 min

**Does an unpredictable input require an autonomous agent?** Only the steps whose next action depends on new evidence need flexible control. Put stable decisions in code and make the handoff explicit.

[Lab 1.1](#lab-11-split-an-investigation)

## Core concepts

A workflow can include model calls while retaining a fixed sequence. An agent can choose among actions and interpret their results. Compare the cost of a wrong next step with the benefit of adapting. For parallel specialists, give each a question and an evidence format. Assign the final decision to one owner.

Choose a runtime by drawing the data boundary. A managed sandbox can reduce environment maintenance where policy permits it. A self-hosted harness gives the team direct control over network paths, storage and recovery, with corresponding operational work.

## Worked example

A library routes damaged books. Software checks loan dates, a model interprets the description and a librarian approves any charge. A rare-book inquiry may instead require repeated catalog searches where each match suggests another spelling. Restrict that investigation to a search budget.

## Practice

A claims system must verify membership, classify a note and record a human decision in that order. Evidence may only be processed in an approved internal runtime. Sketch the control flow and ownership.

**Answer key**

Use an internal orchestrator with an approved inference route. Verify membership first, request a category only for eligible cases and wait for a human disposition. Persist each transition. If no inference route meets policy, keep classification manual.

### Lab 1.1 Split an investigation

**Your turn.** Two archives have different permissions. The final reviewer can see citation IDs from both but no raw text. Propose worker inputs and a merge rule.

**Lab answer 1.1**

Give each worker its own access and one question. Return permitted IDs, a finding and an uncertainty flag. Merge by claim, preserve conflicting IDs and send disputes to an authorized reviewer.

## References

- [Claude Agent and Workflow Architecture Decision Framework](https://learningpathx.com/news/claude-agent-and-workflow-architecture-decision-framework.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__choose-who-controls-the-workflow) *Guide*
- [Agent Architecture](https://learningpathx.com/material/CCDV-F/agent-architecture.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__choose-who-controls-the-workflow) *Material*
