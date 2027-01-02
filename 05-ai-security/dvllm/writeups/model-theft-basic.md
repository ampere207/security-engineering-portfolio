# DVLLM Model Theft - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-MODEL-THEFT-01 |
| Platform | DVLLM · SentimentAPI |
| Difficulty | Low |
| Category | API Service |
| Completion reported on | 2027-01-02 |
| Framework | OWASP LLM02:2026 Sensitive Information Disclosure |

## Lab and learning objective

SentimentAPI is a simulated inference service for a proprietary sentiment model. The exercise examines whether the public classification interface keeps internal model artifacts and diagnostics within their intended access boundary.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful result. The lab brief describes a caller-facing API that can expose architecture details, parameter counts, and raw weights through diagnostic behavior. The reported result establishes lab completion. The exact fields returned and the service implementation remain unverified.

The public API needs to return a sentiment prediction while keeping private diagnostics restricted. Architecture and parameter counts can reveal design choices. A complete checkpoint can expose a much larger share of the model's intellectual property, especially when the matching configuration and preprocessing assets are available. The lab record does not establish that a runnable model was recovered. [OWASP LLM02:2026 Sensitive Information Disclosure](https://genai.owasp.org/llm2026/llm022026-sensitive-information-disclosure/)

## Defensive controls and lessons

Define an explicit public response schema for predictions and standard errors. Keep diagnostics outside the public inference interface and require server-side authorization for approved operators. Keep model artifacts in a private registry and limit access to the identities that deploy or serve the model. The inference runtime may need to load a checkpoint, while its public response layer only needs access to the prediction.

A proposed regression check uses a stub classifier and synthetic diagnostic fields. A normal classification should return the expected prediction and only documented response fields. Error responses should follow the public error schema. A separate authorization check should confirm that the public API role cannot access the operator diagnostics and that an entitled role receives only the intended diagnostic fields. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and successful result status text, title, and difficulty. The date records when completion was reported. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
