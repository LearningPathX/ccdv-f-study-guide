# Ground each claim in a passage

[CCDV-F](../../../README.md) / [Prompt and Context Engineering](../README.md) · Practice lesson · 11 min

**When is a citation sufficient?** A reader must be able to locate evidence that supports the exact claim, including its date, scope and exceptions. A document ID by itself proves little.

[Lab 6.4](#lab-64-find-the-stale-result)

## Core concepts

For a small authorized set, include complete current documents when they fit the budget. For a large changing collection, retrieve narrow passages with version and access filters. Preserve the source ID and surrounding qualifiers. Measure retrieval separately from answer accuracy.

Ask for a claim, supporting passage identifier and an explicit missing-evidence outcome. Check the quoted scope against the text. If retrieval fails, report that failure separately from a successful search with no relevant passage.

## Worked example

P3 says standard orders leave within two working days. P4 says express orders leave the same day before noon. The claim “all express orders leave the same day” loses the cutoff. Return the narrower claim with P4.

## Practice

D1 permits returns of unopened books within 14 days. D2 lists store hours. Write an answer for unopened books and one for opened books using only these records.

**Answer key**

Unopened books have a 14-day return window under D1. For opened books return “not found in the supplied records.” D2 cannot establish a return condition, and the missing rule does not imply denial.

### Lab 6.4 Find the stale result

**Your turn.** A daily policy index returns revision 7. The authoritative register lists revision 8 effective this morning. What should the application return before it can access revision 8?

**Lab answer 6.4**

Mark the current rule unverified. Refresh the permitted source or ask the policy owner for revision 8. Keep revision 7 labeled historical and test the effective-date filter before reusing the index.

## References

- [Context Engineering](https://learningpathx.com/material/CCDV-F/context-engineering.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__ground-each-claim-in-a-passage) *Material*
