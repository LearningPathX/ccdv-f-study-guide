# Put required checks in the agent loop

[CCDV-F](../../../README.md) / [Agents and Workflows](../README.md) · Practice lesson · 11 min

**Where should a mandatory approval check run?** At the point that can prevent execution. The model may suggest an action, but the host must verify its scope before any write.

[Lab 1.2](#lab-12-test-both-entry-points)

## Core concepts

An Agent SDK setup can supply a role, tools and lifecycle hooks while the SDK operates the loop. A custom harness must also carry the transcript forward, match tool calls with results and decide when to stop. Both need a deadline and a way to report an unresolved task.

Use a pre-action hook for checks supported by that runtime. Enforce the same invariant in the service if another path can call it. A post-action hook can record an outcome after execution. It cannot make a completed write conditional.

## Worked example

A packing agent has a lookup and a label printer. The approval is for parcel P7. When a tool call requests P8 the preflight check returns a denial. The loop records the result for that call and asks an operator to resolve the mismatch.

## Practice

The loop runs “propose → print → check approval → log”. Redraw it so a missing approval or a failed approval service produces no label.

**Answer key**

Propose, validate the parcel and quantity, check a current approval, then print only on a positive decision. On denial or uncertainty record a blocked result and stop. Capture a receipt on success.

### Lab 1.2 Test both entry points

**Your turn.** A desktop hook denies P8. A scheduled worker calls the same printer service without that hook. What invariant and test belong at the service?

**Lab answer 1.2**

Require matching approval for every print. Submit P8 through each path with P7 approval, assert zero printer calls and inspect a denial record for each attempt.

## References

- [Building Claude Agents with the Agent SDK, Custom Loops, and Frameworks](https://learningpathx.com/news/building-claude-agents-with-the-agent-sdk-custom-loops-and-frameworks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__put-required-checks-in-the-agent-loop) *Guide*
- [Agent Construction with Claude](https://learningpathx.com/material/CCDV-F/agent-construction-with-claude.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__put-required-checks-in-the-agent-loop) *Material*
