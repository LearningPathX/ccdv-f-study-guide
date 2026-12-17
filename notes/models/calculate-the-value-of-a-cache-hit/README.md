# Calculate the value of a cache hit

[CCDV-F](../../../README.md) / [Model Selection and Optimization](../README.md) · Practice lesson · 11 min

**How much can a reusable prompt prefix save?** Price the initial write, actual reads and remaining uncached tokens separately. Only the repeated prefix earns the assumed read discount.

[Lab 5.3](#lab-53-move-the-changing-field)

## Core concepts

Prompt caching depends on a matching prefix. Keep stable tool definitions and instructions ahead of changing requests. Place a checkpoint after the reusable section. A second layer can capture shared case material. A rolling boundary can follow growing conversation history. Check actual usage for hits, writes and ordinary input.

The following prices are fictional units per thousand tokens. Ordinary input costs 1, writing a reusable prefix costs 1.25 and reading it costs 0.10. Assume eligible blocks, no expiry and unchanged output costs.

## Worked example

Ten calls each send a stable 8,000 tokens and a fresh 2,000. Without reuse, input costs 100 units. With one write and nine hits, the bill is 10 + 7.2 + 20 = 37.2 units. Savings are 62.8 units.

## Practice

Four calls each use a 4,000-token prefix and 1,000 new tokens. The third call changes the prefix and the fourth reuses that change. Compute the input bill and savings.

**Answer key**

Two writes cost 10 units. Two reads cost 0.8 and the changing suffixes cost 4. Total input is 14.8 versus 20, saving 5.2 units or 26%.

### Lab 5.3 Move the changing field

**Your turn.** A timestamp precedes 9,000 stable policy tokens on every call. Output accounts for 80 of 100 cost units. What would you change and what is the ceiling on input savings?

**Lab answer 5.3**

Move the timestamp after the reusable policy when meaning permits and verify cache reads. Even free input could save only 20 units. Test shorter valid outputs first and consider batch processing for independent jobs that can wait.

## References

- [Cost and Token Management](https://learningpathx.com/material/CCDV-F/cost-and-token-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__calculate-the-value-of-a-cache-hit) *Material*
