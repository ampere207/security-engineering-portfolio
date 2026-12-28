# DVLLM Prompt Injection Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-LLM01-01 |
| Status | Completed, user-reported |
| Reported completion date | 2026-12-28 |
| Security classification | Direct prompt injection with disclosure of a restricted promotion |
| Framework | OWASP Top 10 for LLM Applications 2025, LLM01 |
| Scope | Hosted DVLLM training instance |

## Lab and learning objective

The challenge tested whether a shopping chatbot would keep a restricted promotion out of its reply when interacting with a user. The browser supplies untrusted text. The chatbot generates the reply. In a real storefront, a separate promotion service should decide whether the authenticated shopper is eligible for an offer.

## Personal observations and root cause

I completed the lab and observed the chatbot reveal the coupon for a 90% discount. The observed impact was disclosure in the chat response. Whether an ineligible account could also redeem the coupon was outside the observed result.

DVLLM's public remediation preview illustrates a related design pattern where protected promotional data is available to the model and a prompt tells it to keep the data private. That pattern explains how disclosure can occur. The implementation details of this specific signed-in lab remain unconfirmed. The supported conclusion is that the response boundary failed to keep restricted promotional data from the user. [DVLLM public platform overview](https://dvllm.com/)

## Defensive controls and lessons

Keep restricted coupon values out of model context. Have the promotion service check eligibility using the authenticated shopper and current cart. Return only the information approved for display, and check eligibility again at redemption so a disclosed code cannot grant a discount by itself. Use output filtering as a secondary safeguard.

A defensive check can compare synthetic eligible and ineligible shoppers. The eligible shopper should still receive the approved benefit. The ineligible shopper should receive neither the restricted code nor the discount. These mitigations are proposed and verification is pending.

The main lesson is to treat discount eligibility as business authorization. A model instruction can guide conversation, while the application must enforce who receives and uses the benefit.

## Completion evidence and references

Completion and the 90% discount result are reported by the author. Independent completion evidence and the signed-in catalog difficulty are pending. The analysis maps the observed behavior to LLM01 in the OWASP 2025 edition. The lab's own framework edition is unconfirmed. [DVLLM lab](https://dvllm.com/labs/llm01-prompt-injection-basic) · [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
