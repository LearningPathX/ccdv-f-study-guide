# Recover a stalled reservation

[CCDV-F](../../../README.md) / [Applications and Integration](../README.md) · Practice lesson · 15 min

**Can a stream end before the warehouse operation does?** Yes. Record the model turn and the warehouse write separately. Resolve each from its own evidence before reporting a result.

[Lab 2.4](#lab-24-fit-recovery-inside-a-deadline)

## Core concepts

An HTTP success opens a stream. In the Messages event sequence, a content block can finish while the message is still in progress. Accumulate deltas by block index. Wait for message completion and inspect the stop reason before acting on a tool request. Discard partial arguments on an error.

For an invalid request (400), correct the payload. For a rate limit (429), respect retry guidance and a deadline. For overload (529), bound delayed retries and consider an approved fallback. A timeout after dispatch requires a separate check of the effect. Count SDK retries in the same budget.

## Worked example

A client receives a block end followed by an error event. The preview contains a quantity, but no complete turn authorizes tool handling. Clear the provisional status. In a separate run, the turn completed and the warehouse timed out after accepting the request. Look up the operation key before deciding whether another call is safe.

## Practice

Run A stops after content_block_stop. Run B has message_stop with stop reason tool_use and a completed client dispatch, then a timeout. Write one next action for each run.

**Answer key**

Keep A incomplete and withhold execution. For B query the warehouse by the existing key, preserve the conversation and mark the write unresolved until the lookup returns.

### Lab 2.4 Fit recovery inside a deadline

**Your turn.** A read has 6 seconds left. A 429 requests a 5 second wait and a new attempt needs at least 3 seconds. A second job receives 400 for an unsupported file block. What should each job do?

**Lab answer 2.4**

Defer the first read or report the limit because 8 seconds exceed the budget. Inspect the second file type and reference, then rebuild a supported request before resubmitting. Waiting alone cannot repair the block.

## References

- [Reliable Claude API Streaming, Asynchronous Work, and Error Handling](https://learningpathx.com/news/reliable-claude-api-streaming-asynchronous-work-and-error-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__recover-a-stalled-reservation) *Guide*
- [Software Engineering Foundations](https://learningpathx.com/material/CCDV-F/software-engineering-foundations.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__recover-a-stalled-reservation) *Material*
