# Reproduce the configuration behind a release

[CCDV-F](../../../README.md) / [Applications and Integration](../README.md) · Practice lesson · 11 min

**What should you save when an evaluation passes?** Save enough to rebuild the tested request and its execution environment. A prompt revision alone cannot identify the model, tool definitions or plugin behavior.

[Lab 2.3](#lab-23-locate-a-missing-instruction)

## Core concepts

Track a release manifest with an available pinned model identifier, prompt revision, tool schema, plugin versions, effective settings and evaluation set. Keep secret values outside the manifest. Treat CLAUDE.md as instructions to a coding assistant. A separate API service receives only the guidance its integration supplies.

CI should build from a clean checkout, record resolved values, exercise a known fixture and compare with the last accepted release. Recheck supported features when a deployment route changes.

## Worked example

A laptop uses prompt P4 and plugin 3. CI uses the same commit but resolves plugin 4 from an unrestricted range. Replay the fixture with plugin 3 before changing the prompt. A different schema may explain the failure even if the model stayed fixed.

## Practice

Release R1 uses model M1, prompt P1 and schema S1. R2 changes the prompt and schema and breaks the parser. Which two additional test combinations isolate the changes?

**Answer key**

Run M1 with P2 and S1, then M1 with P1 and S2 on the same fixtures. Compare both with R1 and R2. If only the combined change fails, investigate the interaction.

### Lab 2.3 Locate a missing instruction

**Your turn.** A reviewer adds a response rule to CLAUDE.md. The coding assistant sees it but the deployed API request remains identical. What should the release owner change and test?

**Lab answer 2.3**

Version the rule in the application prompt or enforce it in the output validator as appropriate. Inspect a sanitized request and run a failure fixture through the actual deployed code path.

## References

- [Configuration and Version Management for Claude Applications](https://learningpathx.com/news/configuration-and-version-management-for-claude-applications.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-the-configuration-behind-a-release) *Guide*
- [Configuration Management](https://learningpathx.com/material/CCDV-F/configuration-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-the-configuration-behind-a-release) *Material*
- [Systems Life Cycle](https://learningpathx.com/material/CCDV-F/systems-life-cycle.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-the-configuration-behind-a-release) *Material*
- [Turning Claude Application Requirements into a Systems Life Cycle](https://learningpathx.com/news/turning-claude-application-requirements-into-a-systems-life-cycle.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-the-configuration-behind-a-release) *Guide*
