# Tools and MCP

[CCDV-F home](../../README.md) · Domain 8 · 10% · [Browse readings](#study-resources)

**Where should this capability live?** Design narrow tool contracts, connect an MCP server and choose which parts of a workflow belong in reusable instructions.

Start with [Design a narrow inventory tool](design-a-narrow-inventory-tool/README.md).

1. Write the input and output contract.
2. Locate the executor and its caller identity.
3. Test discovery and denial separately.

## Try it

A resource is listed in a shared client. Is a user entitled to read every record behind it?

**Answer.** The server must check the current principal and requested record when serving the read. Discovery alone grants no data access.

<a id="study-resources"></a>

## Explore by topic

### Design a narrow inventory tool

How can a tool prevent confusion between a lookup and a hold? Give each operation a distinct name, input contract and outcome. A stock lookup should say explicitly that it cannot reserve a copy.

[Practice this decision](design-a-narrow-inventory-tool/README.md) · 11 min

- [Implementing Claude Tools with Safe Execution and Approval Patterns](https://learningpathx.com/news/implementing-claude-tools-with-safe-execution-and-approval-patterns.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__tools) *Guide*
- [Tool Implementation](https://learningpathx.com/material/CCDV-F/tool-implementation.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__tools) *Material*

### Connect an MCP catalog server

How should a host connect to the catalog used by several teams? Choose a transport that fits deployment and validate each user’s access at the server. Test capability discovery and real data access separately.

[Practice this decision](connect-an-mcp-catalog-server/README.md) · 11 min

- [MCP Server Development](https://learningpathx.com/material/CCDV-F/mcp-server-development.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__tools) *Material*

### Choose between a Skill and a service

Does a shared procedure need an MCP server? A procedure can live in a Skill when existing tools provide the needed actions. A shared service makes sense when multiple clients need a maintained capability or common data boundary.

[Practice this decision](choose-between-a-skill-and-a-service/README.md) · 11 min

- [MCP Server Development and Choosing Between Tools, Skills, and MCP](https://learningpathx.com/news/mcp-server-development-and-choosing-between-tools-skills-and-mcp.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=domain_reference__tools) *Guide*
