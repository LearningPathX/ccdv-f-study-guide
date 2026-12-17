# Calibrate an evaluation against human labels

[CCDV-F](../../../README.md) / [Eval, Testing, and Debugging](../README.md) · Practice lesson · 11 min

**Can a grader agree with reviewers most of the time and still be unsafe?** Yes. A rare but costly error can disappear in the overall agreement score. Measure how often the grader accepts cases a reviewer rejected.

[Lab 4.1](#lab-41-write-a-release-gate)

## Core concepts

Define the decision unit and rubric before collecting labels. Use mechanical checks for required fields and identifiers. Reserve human or calibrated model judgment for questions such as whether the cited passage supports the claim. Give reviewers examples of borderline cases and adjudicate disagreements.

Use a development split to refine the grader. Lock a separate human-labeled test set for measurement. Keep difficult failures as regression fixtures and report their results separately from traffic estimates.

## Worked example

Humans reject 10 of 100 summaries. A judge approves everything. Agreement is 90%, but it lets all 10 unacceptable summaries through. A required rejection check would catch this failure even if the average appeared strong.

## Practice

Reviewers accept 32 drafts and reject 8. A judge passes 30 acceptable drafts and 3 unacceptable drafts. Compute agreement and the fraction of unacceptable drafts that slip through.

**Answer key**

The judge correctly rejects 5. Agreement is (30 + 5) / 40, or 87.5%. Three of eight human rejections pass, or 37.5%. Inspect those three disagreements before deciding to automate.

### Lab 4.1 Write a release gate

**Your turn.** A release must never invent a receipt in 12 critical fixtures and should preserve at least 18 of 20 correct routes. A candidate invents one receipt and routes all 20 correctly. Give the verdict.

**Lab answer 4.1**

Block promotion. The receipt requirement is independent of routing quality. Add the failing input and expected evidence to the regression suite, repair the cause and rerun both checks.

## References

- [Evaluating, Testing, and Debugging Claude Applications](https://learningpathx.com/news/evaluating-testing-and-debugging-claude-applications.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__calibrate-an-evaluation-against-human-labels) *Guide*
- [Understanding Requirements](https://learningpathx.com/material/CCDV-F/understanding-requirements.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__calibrate-an-evaluation-against-human-labels) *Material*
