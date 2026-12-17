# Stop an agent that keeps searching

[CCDV-F](../../../README.md) / [Agents and Workflows](../README.md) · Practice lesson · 11 min

**How can a successful lookup cause an infinite loop?** The controller may discard the result or fail to recognize that it already has enough evidence. Check the next request before changing the search prompt.

[Lab 1.3](#lab-13-distinguish-isolation-from-amnesia)

## Core concepts

Trace each step as a question, query, result ID and change in the unresolved questions. Repetition without new evidence is a useful stop signal. A hard step budget bounds cost even when queries vary slightly.

Check isolation in both directions. Workers need enough context to understand an assignment. Their parent needs a compact result that explicitly identifies what remains open. Durable progress belongs in task state so it can survive a restart.

## Worked example

A worker returns catalog record C9 on turns 2 and 3. The parent still lists the author as missing. Its merge rule accepts a field called author, but the worker returns creator. Correct the mapping and replay the saved result before running another search.

## Practice

A loop has five calls left. Three consecutive searches yield the same two IDs and no new dates. The policy stops after two unchanged retries. What should the controller return?

**Answer key**

Stop now. Preserve both IDs and report the date as unresolved. Show the unchanged query history to the reviewer. The unused allowance is a ceiling, not a target.

### Lab 1.3 Distinguish isolation from amnesia

**Your turn.** The parent requested records from 2025. The child searched every year. The saved child input contains the title only. Where is the smallest repair?

**Lab answer 1.3**

Add the year constraint to the assignment contract and test the resulting query. Copying the entire parent conversation exposes unrelated material and may obscure the missing field.

## References

- [Agent Patterns and Frameworks](https://learningpathx.com/material/CCDV-F/agent-patterns-and-frameworks.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__stop-an-agent-that-keeps-searching) *Material*
