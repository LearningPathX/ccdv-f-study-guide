# Choose between a Skill and a service

[CCDV-F](../../../README.md) / [Tools and MCP](../README.md) · Practice lesson · 11 min

**Does a shared procedure need an MCP server?** A procedure can live in a Skill when existing tools provide the needed actions. A shared service makes sense when multiple clients need a maintained capability or common data boundary.

[Lab 8.3](#lab-83-avoid-an-unnecessary-server)

## Core concepts

Check first whether an approved built-in tool already performs the task with the right access. A custom function can fit one application with a private executor. An MCP server can expose a stable capability to several compatible hosts. A Skill can teach a sequence that uses any of these.

Name the owner of the instructions and the owner of the operation. Decide how each update will be distributed and how clients discover it. Verify that the instruction layer cannot grant permissions that the service denies.

## Worked example

Three teams follow one review checklist but only one application can issue a hold. Share the checklist as a Skill and keep the hold function inside that application. Revisit the service boundary when other clients have a legitimate need for the same operation.

## Practice

Two compatible hosts need live exchange rates from one licensed source. Editors also want a reusable explanation of rounding. Which components would you propose?

**Answer key**

Provide a shared read-only MCP tool maintained by the authorized data team if the license permits the clients. Put the explanation in a Skill maintained by editors. Keep mandatory rounding calculations in tested code.

### Lab 8.3 Avoid an unnecessary server

**Your turn.** A single approved client already reads local project files. A team needs a consistent sequence for reviewing headings. What should it ship and how would you test it?

**Lab answer 8.3**

Use the existing reader with a review Skill. Try one document with a missing heading and one complete document. Confirm that the procedure reports only the missing heading and requires no new file privileges.

## References

- [MCP Server Development and Choosing Between Tools, Skills, and MCP](https://learningpathx.com/news/mcp-server-development-and-choosing-between-tools-skills-and-mcp.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__choose-between-a-skill-and-a-service) *Guide*
