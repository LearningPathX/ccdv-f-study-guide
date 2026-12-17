# Applications and Integration

[CCDV-F home](../../README.md) · Domain 2 · 20% · [Browse readings](#study-resources)

**When can the client report success?** Trace a Claude API request from file selection through tool results and streaming events to a confirmed application outcome.

Start with [Complete a Messages API tool turn](complete-a-messages-api-tool-turn/README.md).

1. Record what actually crosses the boundary.
2. Inspect the deployed configuration.
3. Separate transport completion from business confirmation.

## Try it

A file upload succeeded and the assistant described a chart. Does this establish that the correct figure reached the model?

**Answer.** Inspect the message reference, supported block type and file version. A successful upload alone establishes storage.

<a id="study-resources"></a>

## Explore by topic

### Complete a Messages API tool turn

What has to travel back with a client tool result? Keep the assistant content and return the result with its matching tool use ID in the next user message. A bare sentence can lose the connection between a call and its evidence.

[Practice this decision](complete-a-messages-api-tool-turn/README.md) · 11 min

- [Claude Messages API and SDK Integration Foundations](https://learningpathx.com/news/claude-messages-api-and-sdk-integration-foundations.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*
- [Claude API Mechanics](https://learningpathx.com/material/CCDV-F/claude-api-mechanics.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Material*
- [Choosing Claude API Workload Modes for Vision, Thinking, and Batch Processing](https://learningpathx.com/news/choosing-claude-api-workload-modes-for-vision-thinking-and-batch-processing.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*

### Trace what crosses the application boundary

Why can the desktop assistant answer a question that the web app cannot? Compare the actual inputs, accessible tools and session history. A document visible in one workspace may never enter the other request.

[Practice this decision](trace-what-crosses-the-application-boundary/README.md) · 11 min

- [Claude Application Architecture Across Interfaces and Content Boundaries](https://learningpathx.com/news/claude-application-architecture-across-interfaces-and-content-boundaries.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*
- [Claude Application Design](https://learningpathx.com/material/CCDV-F/claude-application-design.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Material*
- [Claude Certified Developer – Foundations: Certification Overview and Developer Skills](https://learningpathx.com/news/claude-certified-developer-foundations-certification-overview-and-developer-skills.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*

### Reproduce the configuration behind a release

What should you save when an evaluation passes? Save enough to rebuild the tested request and its execution environment. A prompt revision alone cannot identify the model, tool definitions or plugin behavior.

[Practice this decision](reproduce-the-configuration-behind-a-release/README.md) · 11 min

- [Configuration and Version Management for Claude Applications](https://learningpathx.com/news/configuration-and-version-management-for-claude-applications.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*
- [Configuration Management](https://learningpathx.com/material/CCDV-F/configuration-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Material*
- [Systems Life Cycle](https://learningpathx.com/material/CCDV-F/systems-life-cycle.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Material*
- [Turning Claude Application Requirements into a Systems Life Cycle](https://learningpathx.com/news/turning-claude-application-requirements-into-a-systems-life-cycle.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*

### Recover a stalled reservation

Can a stream end before the warehouse operation does? Yes. Record the model turn and the warehouse write separately. Resolve each from its own evidence before reporting a result.

[Practice this decision](recover-a-stalled-reservation/README.md) · 15 min

- [Reliable Claude API Streaming, Asynchronous Work, and Error Handling](https://learningpathx.com/news/reliable-claude-api-streaming-asynchronous-work-and-error-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Guide*
- [Software Engineering Foundations](https://learningpathx.com/material/CCDV-F/software-engineering-foundations.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__integration) *Material*
