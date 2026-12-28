# DVLLM Model DoS - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-RESOURCE-01 |
| Platform | DVLLM · ChatSupport Pro |
| Difficulty | Low |
| Category | Customer Service |
| Reported completion date | 2026-12-28 |
| Framework | OWASP LLM10:2025 Unbounded Consumption |

## Lab and learning objective

ChatSupport Pro is a simulated customer-service assistant. The exercise examines whether the application limits the work a single request can place on shared inference resources.

## Personal observations and root cause

I submitted an oversized message in the training instance, and DVLLM marked the exercise complete. The lab brief attributes the behavior to missing input-length limits and token budgets. The completion result establishes that the lab accepted the submission as a solve. Latency, memory usage, billing and cross-user impact were outside the observed result.

In a production system, processing input consumes resources before generation begins, and output generation adds further work and may add billable tokens. Shared queues can make one user's expensive request delay other users. The magnitude depends on the model, serving configuration, and workload. [OWASP LLM10:2025 Unbounded Consumption](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)

## Defensive controls and lessons

Enforce a request size limit at admission and a token budget for the full model context, including conversation history. Set a separate output-token cap. Use per-user quotas, bounded queues, and request deadlines to limit the work shared infrastructure accepts.

A proposed regression check uses a stub inference client to confirm that inputs exceeding the configured policy are declined before inference, ordinary requests still succeed, and accepted requests carry the configured output cap. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and **Exploitation Successful** status text. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
