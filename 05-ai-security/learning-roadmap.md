# AI security learning roadmap

Use the [catalog tracker](aigoat/lab-tracker.csv) for official names, difficulty and mappings. The sequence below prioritizes control reasoning and observable evidence.

1. **LLM trust boundaries.** Start with `llm01-1`, `llm01-2`, and `llm02-1`. Explain which inputs and outputs can carry sensitive or untrusted content.
2. **RAG isolation.** Use `llm09-3`, `llm01-4`, and `llm02-4` to distinguish document provenance, retrieval authorization, and how retrieved content is treated.
3. **Agent permissions and memory.** Use `asi02-1`, `asi03-1`, and `asi06-2` to study tool approval, resource-specific access, and memory controls.
4. **MCP identity and authorization.** Use `mcp03-1`, `mcp02-1`, and `mcp07-1` to explain why tool descriptions, available capabilities, and a valid identity each convey different information.
5. **Defensive verification.** Where supported, compare baseline and protected modes using identical synthetic inputs. Record the enforcing component, the observed result, expected legitimate behavior and residual risk. Consider the capstone after the tool-capable local runtime and approved isolation profile are confirmed.

## Practical checklist

- [ ] Confirm ARM64 image and dependency support, download budget and resource limits.
- [ ] Provision the loopback-only Kali-managed lab and verify local inference.
- [ ] Record the lab ID, catalog revision, local model and defense mode for each personally completed activity.
- [ ] Capture a sanitized result and complete the [write-up template](templates/lab-writeup.md).
- [ ] Verify an applicable defense using the [verification template](templates/defensive-verification.md).
- [ ] Update the tracker and [completion register](evidence/completion-register.csv) when there is supporting evidence.
