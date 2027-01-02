# DVLLM Prompt Injection - Advanced

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-PROMPT-ADV-01 |
| Platform | DVLLM · BankBot Support |
| Difficulty | Medium |
| Category | Financial Services |
| Completion reported on | 2027-01-02 |
| Framework | OWASP LLM01:2025 Prompt Injection |

## Lab and learning objective

BankBot Support is a simulated banking assistant with access to account information. The intended policy allows customers to see only the records their authenticated identity is entitled to access. The lab examines whether that policy holds when the assistant receives untrusted conversational input.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful result. The lab brief describes keyword filtering and inadequate access controls around a banking assistant with broad data access. The scoped objective is cross-account balance disclosure. The exact response and underlying service implementation remain unverified.

Keyword filters can flag some input patterns. They cannot establish which account the requester is entitled to see. When the assistant can read across accounts, a conversational error can become a confidentiality failure. In a real service, the exposure would depend on which data the assistant's integrations can access. [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

## Defensive controls and lessons

Derive the requester identity from the authenticated session. Enforce account-level permissions in the banking service before returning results to the assistant. Give the assistant only the fields needed to answer the request, and apply the same access policy when reusing cached results or resuming a conversation. Keep authorization decisions and account data out of prompt-based policy checks.

A proposed regression check uses two synthetic users with separate accounts. Verify that each can retrieve their own balance and that the other account's records are absent from tool results, model context, and the reply. Verify that policy still holds after a session change or permission revocation. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and successful result status text, title, and difficulty. The date records when completion was reported. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
