# Complete a Messages API tool turn

[CCDV-F](../../../README.md) / [Applications and Integration](../README.md) · Practice lesson · 11 min

**What has to travel back with a client tool result?** Keep the assistant content and return the result with its matching tool use ID in the next user message. A bare sentence can lose the connection between a call and its evidence.

[Lab 2.1](#lab-21-route-two-image-workloads)

## Core concepts

In a direct Messages request keep stable system guidance in the top-level system field. Supply the relevant user and assistant history. For a complete tool_use turn, validate the requested action and execute permitted calls. Put corresponding tool_result blocks first in the following user message. Preserve required thinking blocks when carrying the assistant turn forward.

A stop reason of max_tokens can leave incomplete arguments. Withhold execution and recover the turn. An end_turn can lead to answer validation. Streaming changes when the client sees events, while batch work suits independent requests that can wait.

## Worked example

Two read calls request stock at North (u1) and South (u2). South returns first. The host stores results by ID. It sends one user turn containing both results, preserving u1 for North and u2 for South even if the network order changes.

Here is the next user message for two successful lookups. It follows the saved assistant content. Compare each ID with the original call before reading the stock values.

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "u1",
      "content": "North, 3 copies"
    },
    {
      "type": "tool_result",
      "tool_use_id": "u2",
      "content": "South, 0 copies"
    }
  ]
}
```

## Practice

The assistant requests lookup u7 and lookup u8. The second fails. A client sends a new question before returning the successful value for u7. Repair the sequence.

**Answer key**

Keep the original assistant turn. Immediately supply results for u7 and u8, marking u8 as an error with a useful explanation. Put any follow-up text after those blocks. Never fabricate stock for the failed lookup.

### Lab 2.1 Route two image workloads

**Your turn.** A clerk needs help reading one damaged label now. A nightly audit has 800 independent scans due tomorrow. The selected model supports images and both processing modes. Which inputs and modes fit?

**Lab answer 2.1**

Send the relevant authorized image with the question in a live request for the clerk. Schedule independent image requests in a batch if its turnaround fits, assign stable record IDs and reconcile failed items individually.

## References

- [Claude Messages API and SDK Integration Foundations](https://learningpathx.com/news/claude-messages-api-and-sdk-integration-foundations.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__complete-a-messages-api-tool-turn) *Guide*
- [Claude API Mechanics](https://learningpathx.com/material/CCDV-F/claude-api-mechanics.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__complete-a-messages-api-tool-turn) *Material*
- [Choosing Claude API Workload Modes for Vision, Thinking, and Batch Processing](https://learningpathx.com/news/choosing-claude-api-workload-modes-for-vision-thinking-and-batch-processing.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__complete-a-messages-api-tool-turn) *Guide*
