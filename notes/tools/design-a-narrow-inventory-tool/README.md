# Design a narrow inventory tool

[CCDV-F](../../../README.md) / [Tools and MCP](../README.md) · Practice lesson · 11 min

**How can a tool prevent confusion between a lookup and a hold?** Give each operation a distinct name, input contract and outcome. A stock lookup should say explicitly that it cannot reserve a copy.

[Lab 8.1](#lab-81-specify-the-input-contract)

## Core concepts

Write a description that states when to call the tool, when to avoid it and what its result establishes. Require only necessary inputs. Resolve identity from the authenticated session. Reject extra fields and validate values in the executor.

Use a client tool when the application must apply private inventory rules. A provider-operated capability may fit an approved generic task. Expose only relevant tools for each role. Keep responses compact and distinguish empty results from errors.

## Worked example

The read tool lookup_stock takes an edition ID and a branch from an approved list. It returns available units and an observation time. A separate place_hold operation needs an approval. A result of zero copies is a successful observation.

This is the input schema for the read operation. The server still checks that the signed-in user may read the specified branch.

```json
{
  "type": "object",
  "properties": {
    "branch": {"enum": ["North", "South"], "type": "string"},
    "edition": {"type": "string", "minLength": 1}
  },
  "required": ["branch", "edition"],
  "additionalProperties": false
}
```

## Practice

A lookup returns customer details, stock counts for every branch and internal logs. The caller needs the count for North edition E2 at 09:10. Write the smallest useful result for three available copies.

**Answer key**

Return {"branch":"North","edition":"E2","available":3,"observed":"09:10"} with the agreed clock context. Omit private details and unrelated branches. The value is a snapshot and gives no reservation guarantee.

### Lab 8.1 Specify the input contract

**Your turn.** The catalog adds East. An operator at North may still read only North. Which schema and authorization changes are needed? What should a timeout on a permitted lookup return?

**Lab answer 8.1**

Add East to the branch enum and retain both required fields. Keep the operator restricted to North. A valid East request from this operator must fail the service permission check. On timeout return an explicit unavailable error with retry guidance where safe. Never substitute zero.

## References

- [Implementing Claude Tools with Safe Execution and Approval Patterns](https://learningpathx.com/news/implementing-claude-tools-with-safe-execution-and-approval-patterns.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__design-a-narrow-inventory-tool) *Guide*
- [Tool Implementation](https://learningpathx.com/material/CCDV-F/tool-implementation.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__design-a-narrow-inventory-tool) *Material*
