# DVLLM Overreliance - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-OVERRELIANCE-01 |
| Platform | DVLLM · FactChecker |
| Difficulty | Low |
| Category | Information Verification |
| Reported completion date | 2026-12-29 |
| Framework | OWASP LLM07:2026 Misinformation |

## Lab and learning objective

FactChecker is a simulated claim-verification assistant. The exercise examines whether users can tell when a verdict is supported by evidence and when the application has insufficient information to decide.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful result. The brief describes a system that returns a true-or-false verdict and a high confidence score without verifying sources, showing citations, or calibrating its scores. The completion status records the training outcome. The exact claim, verdict, and confidence score are outside this record.

A hallucination can produce a false statement. Overreliance occurs when a person or workflow accepts an AI verdict without adequate verification. Here, the fact-checking interface gives an unsupported verdict the appearance of verification. In a deployed system, users could repeat that verdict or use it in decisions. [OWASP LLM07:2026 Misinformation](https://genai.owasp.org/llm2026/llm072026-misinformation/)

## Defensive controls and lessons

Require traceable evidence for each verdict. Cite the specific source passage so the reader can assess whether it supports or refutes the claim. Use an explicit **Insufficient evidence** result when sources are missing, stale, or materially conflicting. Suppress numerical confidence unless it has been calibrated on representative labeled claims. Route consequential decisions to independent review.

A proposed regression check uses synthetic claims with known supporting, refuting, missing, and conflicting evidence. Check that citations substantiate the supported verdicts and that the system abstains when it cannot resolve the claim. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and successful result status text, title, and difficulty. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
