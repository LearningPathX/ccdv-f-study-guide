# Select a model under hard limits

[CCDV-F](../../../README.md) / [Model Selection and Optimization](../README.md) · Practice lesson · 11 min

**Which tier should handle a live review?** Eliminate candidates that fail quality or latency requirements. Compare the remaining cost per accepted decision and test the route on representative cases.

[Lab 5.2](#lab-52-check-a-hidden-regression)

## Core concepts

Start with constraints that cannot be traded away. Evaluate the same task mix and include difficult slices such as low-quality scans. Compare p95 latency, the response time at the 95th percentile, with the service target. Measure total spend including retries and escalation.

Treat a model change as a release. Pin a supported version when available, record effective settings and compare outputs on a fixed set before gradual rollout. Define when to restore the previous supported configuration.

## Worked example

A live tool requires at least 96% acceptance and p95 below 2 seconds. A scores 98% at 2.3 seconds. B scores 96% at 1.6 seconds. B qualifies. A might fit a separate offline workload if it meets that workload’s criteria.

## Practice

For 100 tasks, C spends 24 units with 96 accepted and p95 of 1.8 seconds. D spends 27 with 99 accepted and p95 of 1.7. Use the same limits and minimize cost per acceptance.

**Answer key**

Both qualify. C costs 24 / 96 = 0.25 units per acceptance. D costs about 0.273. Choose C under the stated rule and verify that its failures do not violate any separate critical check.

### Lab 5.2 Check a hidden regression

**Your turn.** Overall accuracy rises from 94% to 96%. A required language slice falls from 19 to 16 correct out of 20. The release floor for that slice is 90%. Can the rollout continue?

**Lab answer 5.2**

Pause the rollout. The slice is at 80%, below its floor of 18 correct. Restore the accepted route for affected traffic, inspect the four failures and run a larger matched comparison.

## References

- [Claude Model Selection, Thinking, Token, and Cost Tradeoffs](https://learningpathx.com/news/claude-model-selection-thinking-token-and-cost-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__select-a-model-under-hard-limits) *Guide*
- [Model Selection and Tradeoffs](https://learningpathx.com/material/CCDV-F/model-selection-and-tradeoffs.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__select-a-model-under-hard-limits) *Material*
