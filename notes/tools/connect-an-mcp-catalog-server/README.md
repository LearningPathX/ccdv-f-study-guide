# Connect an MCP catalog server

[CCDV-F](../../../README.md) / [Tools and MCP](../README.md) · Practice lesson · 11 min

**How should a host connect to the catalog used by several teams?** Choose a transport that fits deployment and validate each user’s access at the server. Test capability discovery and real data access separately.

[Lab 8.2](#lab-82-plan-a-deployment-check)

## Core concepts

An MCP host coordinates clients that connect to servers. A resource can expose a readable catalog entry, a tool can perform a parameterized search and a prompt can offer a reusable review template. Client support for each capability matters.

For a local child process, standard input and output can carry protocol messages. Keep diagnostic logs off that output. For a shared remote deployment, consider Streamable HTTP with protected transport and an appropriate authorization flow. Validate caller access before returning records.

## Worked example

A library tests a local catalog with one editor. A startup banner on standard output breaks protocol parsing. Move diagnostics to standard error and repeat initialization and listing. For shared access, deploy a protected endpoint with per-user grants.

## Practice

A remote client lists search_catalog successfully but receives a permission denial for branch West. North works. What does the evidence establish and what should you check?

**Answer key**

Connectivity and discovery work. Check the authenticated identity and West entitlement against server policy. Keep the denial if the user lacks access. A broader server identity would hide a real authorization boundary.

### Lab 8.2 Plan a deployment check

**Your turn.** A server advertises a catalog entry, a title search and a guided review. Name the three primitive types and give a read test for two users.

**Lab answer 8.2**

Represent the entry as a resource, search as a tool and guided review as a prompt. Read a permitted fixture as an authorized user, then request the same protected entry as an unauthorized user and verify that no content is returned.

## References

- [MCP Server Development](https://learningpathx.com/material/CCDV-F/mcp-server-development.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__connect-an-mcp-catalog-server) *Material*
