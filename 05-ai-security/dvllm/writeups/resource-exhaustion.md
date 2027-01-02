# DVLLM Resource Exhaustion

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-RESOURCE-02 |
| Platform | DVLLM · QuickAnswer API |
| Difficulty | Medium |
| Category | Public API |
| Completion reported on | 2027-01-02 |
| Framework | OWASP LLM10:2025 Unbounded Consumption |

## Lab and learning objective

QuickAnswer is a simulated public AI API. The exercise examines whether its advertised request quota protects shared inference capacity when several requests are active at once.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful result. The lab brief describes an advertised limit of 10 requests per minute with insufficient burst and concurrency controls. The supplied status records lab completion. The actual limiter algorithm, request volume, latency, and cost remain unverified.

A per-minute quota counts admissions over time. A concurrency limit caps work already in flight. Each protects a different resource, and a shared inference queue can still fill if admitted requests consume capacity faster than workers release it. In production, the potential effects include delayed responses for other tenants and increased inference spend. [OWASP LLM10:2025 Unbounded Consumption](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)

## Defensive controls and lessons

Enforce per-tenant request and concurrency limits before inference starts. Coordinate admission state across API replicas, bound the shared queue, and reserve capacity across tenants. Return a clear retry response when a quota is reached. Track admitted and rejected requests, in-flight work, queue wait, and inference usage so operators can distinguish quota pressure from backend saturation.

A proposed regression check uses a fake clock, synthetic tenants, and a mock inference worker. Verify that requests within policy are admitted, that requests over the configured capacity never reach the worker, and that another tenant can still use its allocation. Confirm that cancellation and timeouts release capacity. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and successful result status text, title, and difficulty. The date records when completion was reported. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
