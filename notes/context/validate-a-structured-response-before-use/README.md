# Validate a structured response before use

[CCDV-F](../../../README.md) / [Prompt and Context Engineering](../README.md) · Practice lesson · 11 min

**Can a schema-valid object still be wrong?** Yes. Types constrain shape. The application must verify identifiers, quantities, permissions and the meaning of each claim against trusted state.

[Lab 6.3](#lab-63-handle-a-misleading-fallback)

## Core concepts

Request a supported structured response for machine consumption. For a client tool, use a strict input schema where supported. Check that the response finished appropriately before decoding. Handle refusals and truncation separately. Require known fields, allowed values and expected types.

If a legacy route returns plain text, accept only a complete value that passes the same checks. Reject trailing prose, duplicate keys and ambiguous conversions. Never extract the first plausible fragment and act on it.

## Worked example

A fixture expects order B6 and a quantity from 1 to 3. The response {"order":"B8","quantity":2} satisfies basic string and integer types. A comparison with the active order stops it before the warehouse receives anything.

Try this check in Python 3 after decoding a single unambiguous JSON value. The exact integer check also excludes a JSON boolean, which Python might otherwise accept in a numeric comparison.

```python
def valid(item, expected):
    return (
        isinstance(item, dict)
        and set(item) == {"order", "quantity"}
        and item["order"] == expected
        and type(item["quantity"]) is int
        and 1 <= item["quantity"] <= 3
    )

assert valid({"order": "B6", "quantity": 2}, "B6")
assert not valid({"order": "B8", "quantity": 2}, "B6")
assert not valid({"order": "B6", "quantity": True}, "B6")
```

## Practice

Only order B6 with a positive integer up to 3 is allowed. Evaluate {"order":"B6","quantity":"2"}, {"order":"B6","quantity":4} and {"order":"B6","quantity":2}.

**Answer key**

Reject the first on type and the second on range. The third passes these checks. An actual write would still require current permission and a matching business decision.

### Lab 6.3 Handle a misleading fallback

**Your turn.** A legacy response reads “draft” followed by two complete objects with different quantities. A parser takes the last one. Define a safer result and a regression assertion.

**Lab answer 6.3**

Return an explicit invalid-output result. Require one complete object and validate it before use. Assert that this fixture produces no warehouse call even if one embedded object would pass alone.

## References

- [Structured Claude Outputs, Validation, and Defensive Parsing](https://learningpathx.com/news/structured-claude-outputs-validation-and-defensive-parsing.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__validate-a-structured-response-before-use) *Guide*
- [Output Handling](https://learningpathx.com/material/CCDV-F/output-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__validate-a-structured-response-before-use) *Material*
