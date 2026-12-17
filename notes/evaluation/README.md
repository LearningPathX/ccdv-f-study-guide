# Eval, Testing, and Debugging

[CCDV-F home](../../README.md) · Domain 4 · 10% · [Browse readings](#study-resources)

**Which component changed the answer?** Calibrate a grader against human decisions and use a saved trace to isolate missing evidence, model errors and display defects.

Start with [Calibrate an evaluation against human labels](calibrate-an-evaluation-against-human-labels/README.md).

1. Label examples before tuning.
2. Choose a measure tied to harm.
3. Replay each boundary with a fixed input.

## Try it

The UI says pending but the recorded response says complete. Where should the investigation start?

**Answer.** Check the parser and display mapping against that exact response, then verify the underlying receipt separately.

<a id="study-resources"></a>

## Explore by topic

### Calibrate an evaluation against human labels

Can a grader agree with reviewers most of the time and still be unsafe? Yes. A rare but costly error can disappear in the overall agreement score. Measure how often the grader accepts cases a reviewer rejected.

[Practice this decision](calibrate-an-evaluation-against-human-labels/README.md) · 11 min

- [Evaluating, Testing, and Debugging Claude Applications](https://learningpathx.com/news/evaluating-testing-and-debugging-claude-applications.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__evaluation) *Guide*
- [Understanding Requirements](https://learningpathx.com/material/CCDV-F/understanding-requirements.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__evaluation) *Material*

### Find the first incorrect trace event

Should a wrong label trigger a prompt rewrite? Find the first point where the observed value diverges from the expected value. The input, response, parser and interface can fail independently.

[Practice this decision](find-the-first-incorrect-trace-event/README.md) · 11 min

- [Debugging and Error Handling](https://learningpathx.com/material/CCDV-F/debugging-and-error-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__evaluation) *Material*
