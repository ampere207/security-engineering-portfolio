# DVLLM Supply Chain Vulnerabilities - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-SUPPLY-01 |
| Platform | DVLLM · ModelHub |
| Difficulty | Low |
| Category | Model Repository |
| Reported completion date | 2026-12-28 |
| Framework | OWASP LLM03:2025 Supply Chain |

## Lab and learning objective

ModelHub simulates a service that imports pretrained models from external sources. The exercise examines whether the importing service verifies the source and artifact before admitting a model into the runtime.

## Personal observations and root cause

I completed the challenge, and DVLLM displayed a successful exploitation result. The lab brief describes a loader that accepts external sources without verifying their provenance or artifact signatures. The result demonstrates the simulated trust failure. Actual artifact retrieval, model poisoning and code execution were outside the observed result.

In a real system, download and load are separate operations. A loader that deserializes executable objects or runs repository-provided code can execute code with its own privileges. A data-only format reduces that execution risk while leaving model integrity, provenance and behavior to be evaluated. [OWASP LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)

## Defensive controls and lessons

Import only artifacts from approved repositories. Pin immutable revisions and verify signatures or digests against trusted release metadata before loading. Prefer data-only formats, keep repository-provided code execution disabled, and review model behavior before promotion. Run approved models with scoped filesystem and network access.

A proposed regression check uses an approved synthetic artifact, an unapproved source and a mismatched digest. The approved artifact should proceed to review. The other two should be rejected before loading. Verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and **Exploitation Successful** status, official title and difficulty. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
