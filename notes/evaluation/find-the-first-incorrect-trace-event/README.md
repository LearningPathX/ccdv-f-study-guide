# Find the first incorrect trace event

[CCDV-F](../../../README.md) / [Eval, Testing, and Debugging](../README.md) · Practice lesson · 11 min

**Should a wrong label trigger a prompt rewrite?** Find the first point where the observed value diverges from the expected value. The input, response, parser and interface can fail independently.

[Lab 4.2](#lab-42-recover-a-skipped-action)

## Core concepts

Record a sanitized fixture with expected evidence, actual request, raw completion, stop reason, parsed value and rendered result. Replay a saved completion through the parser to remove generation variability. Then hold the input fixed while comparing new completions.

Classify the failure before recovery. Missing context calls for a retrieval check. A fabricated claim needs a grounding check. An explicit refusal needs a safe disposition. When an expected tool call is absent, inspect the available tools, permissions and instructions before changing the model.

## Worked example

The raw result is pending_review. The parser accepts it, but a UI lookup lacks that entry and defaults to complete. Add an explicit mapping and make unknown values visible as unresolved. A new prompt would leave the unsafe default intact.

## Practice

A saved request contains no passage about delivery. The correct paragraph exists in the source and the retrieval log selected it. The completion says “not found”. Where do you look first?

**Answer key**

Inspect request assembly between retrieval and serialization, including truncation and filtering. The model had no delivery evidence. Replay with the approved paragraph present before scoring the answer.

### Lab 4.2 Recover a skipped action

**Your turn.** A run says “I can check” and ends. Its trace lists no tools. The policy allows a read-only availability lookup. What evidence should a repaired test require?

**Lab answer 4.2**

Expose the approved lookup on the intended route and require an actual call plus a matching result before displaying availability. If access fails, show an unresolved state. A promise to check is insufficient.

## References

- [Debugging and Error Handling](https://learningpathx.com/material/CCDV-F/debugging-and-error-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__find-the-first-incorrect-trace-event) *Material*
