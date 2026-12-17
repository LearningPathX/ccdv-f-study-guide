# Trace what crosses the application boundary

[CCDV-F](../../../README.md) / [Applications and Integration](../README.md) · Practice lesson · 11 min

**Why can the desktop assistant answer a question that the web app cannot?** Compare the actual inputs, accessible tools and session history. A document visible in one workspace may never enter the other request.

[Lab 2.2](#lab-22-handle-a-mixed-upload)

## Core concepts

Draw a line around the application. On the inside, list the authenticated user, file permissions, saved session and rendering logic. Across the line pass only authorized content in a supported form. A path on a laptop does not supply the underlying document to a remote service.

Define an output contract for the consumer. Decide how an absent value is represented and whether a reference must accompany each answer. The linked certification overview retains historical material. Its older percentages do not govern this exercise.

## Worked example

A dashboard sends the string “attached inventory” and a filename. The file picker displayed an image, but the serialized request contains text alone. Inspect the authorized file and send an appropriate image block. Supply a verified reference if that client supports one.

## Practice

A shared browser switches from branch A to B. Its saved conversation still includes A stock figures. What must the application do before answering a question for B?

**Answer key**

Start or load a conversation scoped to B and the authorized user. Recheck file grants and rebuild the request from permitted records. Clear A data from the visible client state and test the outgoing payload.

### Lab 2.2 Handle a mixed upload

**Your turn.** A client accepts a scanned image and a spreadsheet. The chosen route supports image blocks and plain text only. A developer inserts both upload IDs as image references. Propose a repair.

**Lab answer 2.2**

Verify the actual types and permitted routes. Use a supported image representation for the scan. Parse the approved spreadsheet columns into labeled text locally or reject the file clearly. Keep source row IDs for verification.

## References

- [Claude Application Architecture Across Interfaces and Content Boundaries](https://learningpathx.com/news/claude-application-architecture-across-interfaces-and-content-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__trace-what-crosses-the-application-boundary) *Guide*
- [Claude Application Design](https://learningpathx.com/material/CCDV-F/claude-application-design.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__trace-what-crosses-the-application-boundary) *Material*
- [Claude Certified Developer – Foundations: Certification Overview and Developer Skills](https://learningpathx.com/news/claude-certified-developer-foundations-certification-overview-and-developer-skills.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__trace-what-crosses-the-application-boundary) *Guide*
