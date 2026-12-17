# Budget a variable generation

[CCDV-F](../../../README.md) / [Model Selection and Optimization](../README.md) · Practice lesson · 11 min

**Why does a response sometimes end halfway through a list?** Check both available context and the output cap. A valid request can still run out of generation budget before the final item.

[Lab 5.1](#lab-51-test-an-effort-change)

## Core concepts

Tokens measure model input and output in units that vary with text and formatting. Include tools, history, documents and the current question. Reserve output space and account for any thinking usage under the selected model’s rules. Use measured counts for the actual request.

Adaptive thinking and effort options depend on the model and route. Greater effort can change latency and token use. Sampling also makes repeated outputs vary. Evaluate task success across repeated trials with a fixed configuration.

## Worked example

In a simplified shared window of 16,000 tokens, history consumes 9,000 and tools plus evidence consume 5,000. Only 2,000 remain before other overhead. A 3,000-token response target needs a smaller input or a different plan.

## Practice

Under a shared budget of 12,000, input is 8,600 and the response cap is 2,000. The task needs 2,700 output tokens. Which constraint binds and what can you change?

**Answer key**

The cap binds first. The window leaves 3,400 tokens. If the route permits it, raise the cap to at least 2,700 with measured headroom or break the task into smaller outputs. Check the stop reason on replay.

### Lab 5.1 Test an effort change

**Your turn.** One high-effort run is correct and two seconds slower than one baseline run. Design a comparison that can support a latency decision.

**Lab answer 5.1**

Repeat both configurations on matched easy and difficult cases. Hold the prompt, tools and route fixed. Compare acceptance, token usage and tail latency against the service limit. Two observations cannot estimate a tail.

## References

- [LLM Fundamentals](https://learningpathx.com/material/CCDV-F/llm-fundamentals.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__budget-a-variable-generation) *Material*
- [Technical Fundamentals](https://learningpathx.com/material/CCDV-F/technical-fundamentals.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__budget-a-variable-generation) *Material*
