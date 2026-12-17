# Model Selection and Optimization

[CCDV-F home](../../README.md) · Domain 5 · 12% · [Browse readings](#study-resources)

**What buys a better result?** Compare model tiers under a latency limit, budget for variable generations and calculate where cached input changes the bill.

Start with [Budget a variable generation](budget-a-variable-generation/README.md).

1. Fix the test distribution.
2. Discard options that miss a hard requirement.
3. Recalculate cost per accepted task.

## Try it

A faster tier halves latency but doubles manual reviews from five to ten per hour. Review capacity is six. Can it take all traffic?

**Answer.** No. Measure a restricted route that keeps the total queue within capacity, including escalations.

<a id="study-resources"></a>

## Explore by topic

### Budget a variable generation

Why does a response sometimes end halfway through a list? Check both available context and the output cap. A valid request can still run out of generation budget before the final item.

[Practice this decision](budget-a-variable-generation/README.md) · 11 min

- [LLM Fundamentals](https://learningpathx.com/material/CCDV-F/llm-fundamentals.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__models) *Material*
- [Technical Fundamentals](https://learningpathx.com/material/CCDV-F/technical-fundamentals.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__models) *Material*

### Select a model under hard limits

Which tier should handle a live review? Eliminate candidates that fail quality or latency requirements. Compare the remaining cost per accepted decision and test the route on representative cases.

[Practice this decision](select-a-model-under-hard-limits/README.md) · 11 min

- [Claude Model Selection, Thinking, Token, and Cost Tradeoffs](https://learningpathx.com/news/claude-model-selection-thinking-token-and-cost-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__models) *Guide*
- [Model Selection and Tradeoffs](https://learningpathx.com/material/CCDV-F/model-selection-and-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__models) *Material*

### Calculate the value of a cache hit

How much can a reusable prompt prefix save? Price the initial write, actual reads and remaining uncached tokens separately. Only the repeated prefix earns the assumed read discount.

[Practice this decision](calculate-the-value-of-a-cache-hit/README.md) · 11 min

- [Cost and Token Management](https://learningpathx.com/material/CCDV-F/cost-and-token-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__models) *Material*
