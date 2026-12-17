# Package a repeatable code review

[CCDV-F](../../../README.md) / [Claude Code](../README.md) · Practice lesson · 11 min

**How should a team share one review across several repositories?** Separate the review procedure from checks that must always run. Distribute related components together when several repositories need the same versions.

[Lab 3.2](#lab-32-write-a-discovery-test)

## Core concepts

Use a Skill for a reusable procedure, including a SKILL.md file with a clear purpose and invocation conditions. A slash command can provide a deliberate entry point. Put path-specific conventions in rules. Give a subagent a narrow independent investigation when the main review needs only its findings.

A hook can run a deterministic check on an applicable lifecycle event. For a shared extension, package the related pieces as a plugin, document prerequisites and verify discovery from a clean installation.

## Worked example

A translation team wants reviewers to inspect missing keys on request, apply naming rules to locale files and run a fixed validator before a release. Supply the review as a Skill, scope the naming rule to locale files and make the release pipeline enforce validation even outside the assistant.

## Practice

Reviewers spend most of their context reading generated diffs. The main reviewer needs only changed API names and file locations. Design the delegation.

**Answer key**

Assign a read-only subagent the relevant diff and a compact result format with name, location and uncertainty. Keep the merge decision with the parent and sample a returned file location for accuracy.

### Lab 3.2 Write a discovery test

**Your turn.** A plugin contains a Skill described only as “checks stuff”. Write a more useful description and two prompts to test whether it appears in the right context.

**Lab answer 3.2**

Use “Review changed locale files for missing translation keys and report file paths.” Try a locale completeness review as a positive example and a database migration review as a negative example. Inspect which procedure was selected.

## References

- [Agentic Customization](https://learningpathx.com/material/CCDV-F/agentic-customization.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__package-a-repeatable-code-review) *Material*
