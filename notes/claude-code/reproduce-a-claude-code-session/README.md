# Reproduce a Claude Code session

[CCDV-F](../../../README.md) / [Claude Code](../README.md) · Practice lesson · 11 min

**Which session details make a local review reproducible?** Record the client, checkout, working directory, loaded guidance, permissions and session origin. Then repeat the task in a clean session.

[Lab 3.1](#lab-31-classify-a-denied-action)

## Core concepts

A terminal and an IDE can operate on different checkouts. A web session can run in a different environment. For desktop or mobile access, locate the executing workspace before assuming local files are present. Resuming may carry decisions from earlier turns. Start fresh when testing a shared baseline.

In an interactive CLI use /memory to inspect instructions and /permissions to inspect access. Check applicable parent and nested CLAUDE.md files, user guidance and effective settings.json rules. Managed restrictions can limit a project grant. Choose a noninteractive run for CI and collect structured events if a consumer needs progress.

## Worked example

An engineer approves a test command interactively. CI waits at that step. The job should use a reviewed set of permitted checks and return an explicit failure when an unexpected action needs approval. A log consumer should distinguish progress from final status.

## Practice

The IDE shows branch feature-a and a modified local rule. A fresh web review runs on main. What would you align before comparing their findings?

**Answer key**

Match the commit and relevant files in approved workspaces, identify local instructions, compare effective permissions and start fresh. Capture the same review request and check the evidence each reviewer could access.

### Lab 3.1 Classify a denied action

**Your turn.** A managed policy denies edits, a project file asks for automatic fixes and a developer chooses an edit-friendly mode. Which result should the reviewer expect?

**Lab answer 3.1**

The restrictive policy still applies. Request a proposed patch or read-only report and send any actual change through a permitted workflow. Text guidance cannot grant access.

## References

- [Claude Code Operation, Configuration, and Extension Surfaces](https://learningpathx.com/news/claude-code-operation-configuration-and-extension-surfaces.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-a-claude-code-session) *Guide*
- [Claude Code Operation](https://learningpathx.com/material/CCDV-F/claude-code-operation.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__reproduce-a-claude-code-session) *Material*
