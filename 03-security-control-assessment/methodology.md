# Assessment methodology

Pin the commit and scope. Identify the intended behavior before inspecting the implementation. Use the official versioned requirement text and keep CIS mappings separate from ASVS counts.

Record static source observations, isolated executable checks, and deployment verification as distinct evidence types. Prefer authorized synthetic fixtures and ordinary documented behavior. Keep raw data and configuration values local. Verify approved requirements before reporting a control result.

| Status | Meaning |
|---|---|
| PASS | Evidence covers the full requirement in its stated scope. |
| FAIL | Evidence demonstrates that the requirement is unmet in its stated scope. |
| PARTIAL | Evidence supports a defined portion; other surfaces or criteria remain open. |
| NOT APPLICABLE | The requirement does not apply to the stated scope, with rationale. |
| NOT VERIFIED | Evidence is insufficient to determine fulfillment. |

Count each application and versioned ASVS requirement once. Track individual verification outcomes separately. Rate confirmed gaps using the [portfolio likelihood and impact matrix](../02-threat-modeling/methodology.md#prioritize-and-verify) when the owner can substantiate both inputs. Keep unresolved ratings and residual risk pending. Tie each remediation to acceptance criteria and evidence.
