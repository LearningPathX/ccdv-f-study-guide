# Rewrite a prompt from a failing example

[CCDV-F](../../../README.md) / [Prompt and Context Engineering](../README.md) · Practice lesson · 11 min

**How do you repair a prompt that marks every late order urgent?** State the missing decision boundary, demonstrate it with contrasting inputs and keep the failing case in a repeatable test.

[Lab 6.2](#lab-62-prevent-example-memorization)

## Core concepts

Place stable policy and response requirements in trusted instructions. Put changing records in clearly labeled data fields. Normalize input and limit it to what the task needs. Delimiters help separate content, while application controls still enforce permissions.

Start without examples if the rule is clear. Add one example to show an unfamiliar format. Add several contrasting examples when the common mistake concerns a boundary. Hold back fresh cases for evaluation.

## Worked example

The prompt says “flag serious delays.” The actual policy requires a delay over 48 hours and a missed event. Replace the vague phrase with both conditions and require review if either fact is missing. A 60-hour delay with no missed event is routine.

## Practice

Write a compact instruction for records with hours and missed_event. Return urgent, routine or review. Predict results for (48, true), (49, true) and (60, missing).

**Answer key**

Use “If either field is missing, return review. Otherwise return urgent only when hours exceeds 48 and missed_event is true. Return routine in all other cases.” Expected results are routine, urgent and review.

### Lab 6.2 Prevent example memorization

**Your turn.** Every urgent example mentions concerts. A delayed medical delivery meets both conditions but receives routine. Choose a pair of additional tests.

**Lab answer 6.2**

Keep the same qualifying delay and missed event across a concert and a medical delivery. Both should be urgent. Add a routine concert as a counterexample during revision and keep the matched pair for evaluation.

## References

- [Prompt Engineering for Reliable Claude Applications](https://learningpathx.com/news/prompt-engineering-for-reliable-claude-applications.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__rewrite-a-prompt-from-a-failing-example) *Guide*
- [Prompt Engineering](https://learningpathx.com/material/CCDV-F/prompt-engineering.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__rewrite-a-prompt-from-a-failing-example) *Material*
