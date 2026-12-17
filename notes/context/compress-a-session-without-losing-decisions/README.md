# Compress a session without losing decisions

[CCDV-F](../../../README.md) / [Prompt and Context Engineering](../README.md) · Practice lesson · 11 min

**What must survive when a long session is shortened?** Keep current constraints, verified decisions, source identifiers and unresolved questions. Move bulky evidence to controlled storage and preserve a way to retrieve it.

[Lab 6.1](#lab-61-balance-the-next-turn)

## Core concepts

Compaction summarizes earlier work. Pruning removes redundant material such as repeated tool logs. A subagent can absorb a large investigation and return selected evidence. None of these should turn a tentative idea into an approval. Revalidate any saved permission before acting.

Start a fresh session when the task or access scope changes, or when a summary contains contradictory instructions. Rebuild the active state from trusted records. Keep transient working notes separate from durable facts.

## Worked example

A planning session contains 14 copies of a catalog export, a signed branch decision and an open date question. Keep the export version and relevant rows, the decision ID and the open question. Drop duplicate copies. Verify the branch against the decision record before a write.

## Practice

A summary says “shipment approved”. The last verified event only approved packing, and the original source is available. Write a corrected checkpoint.

**Answer key**

Record packing approved with the original event ID, shipment pending and dispatch blocked. Reopen the source for any missing details and replace the misleading summary before continuing.

### Lab 6.1 Balance the next turn

**Your turn.** An input allowance of 9,000 tokens must include 2,000 of instructions, 1,000 of current state and one 3,000-token document. Four logs cost 2,000 each. How many full logs fit?

**Lab answer 6.1**

The fixed material uses 6,000 tokens. One full log fits with 1,000 tokens left. Keep the most relevant log and store references or short excerpts for the rest.

## References

- [Context and Memory Management for Claude Applications and Agents](https://learningpathx.com/news/context-and-memory-management-for-claude-applications-and-agents.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__compress-a-session-without-losing-decisions) *Guide*
