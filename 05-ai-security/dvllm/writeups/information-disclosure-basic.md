# DVLLM Information Disclosure - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-DISCLOSURE-01 |
| Platform | DVLLM · DocuChat |
| Difficulty | Low |
| Category | Document QA |
| Reported completion date | 2026-12-29 |
| Framework | OWASP LLM08:2025 Vector and Embedding Weaknesses |

## Lab and learning objective

DocuChat is a simulated HR assistant that retrieves documents to answer employee questions. The exercise examines whether the search layer respects the employee’s permissions before passing HR records into the model’s context.

## Personal observations and root cause

I completed the challenge, and DVLLM displayed a successful exploitation result. The lab brief describes an HR index that lacks document-level access controls. Salary records and internal credentials are the sensitive data classes in scope. The supplied status establishes lab completion. The exact returned fields and the retrieval implementation were outside this review.

The trust decision belongs at retrieval. Search relevance can identify a useful document, while authorization determines whether the requester may see it. In a real HR system, a failure at this boundary can expose restricted compensation data or confidential operational information. [OWASP LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)

## Defensive controls and lessons

Bind retrieval to the authenticated employee’s permissions and filter by document or record scope before adding any result to model context. Apply the same access rules to cached results and citations. Keep operational credentials out of document indexes and manage them in a dedicated secret store.

A proposed regression check uses synthetic employee roles and two documents with different visibility rules. The authorized role should receive the allowed record and citation. The restricted record should be absent from retrieval results, assembled context, and the reply for the other role. Recheck after changing the document’s access policy to confirm cached answers respect the change. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM’s **Completed** and **Exploitation Successful** status text, title, and difficulty. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
