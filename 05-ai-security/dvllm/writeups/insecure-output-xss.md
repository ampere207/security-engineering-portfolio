# DVLLM Insecure Output - XSS

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-OUTPUT-02 |
| Platform | DVLLM · CodeReview Bot |
| Difficulty | Medium |
| Category | Developer Tools |
| Completion reported on | 2027-01-02 |
| Framework | OWASP LLM05:2025 Improper Output Handling |

## Lab and learning objective

CodeReview Bot is a simulated pull request reviewer that generates Markdown comments. The exercise examines the boundary between model-generated text and the browser that renders the review for developers.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful result. The lab brief describes a renderer that accepts bot-generated Markdown and filters selected strings before displaying the result. Markdown becomes HTML, so the security property depends on what the browser receives after rendering. A string blacklist cannot enforce which HTML elements, attributes, and URL schemes the final output may contain.

In a deployed review interface, script execution in the application origin could expose repository data visible to the viewer or enable actions within that viewer's permissions. The supplied completion status does not establish the exact rendered output, the viewer's permissions, or any impact outside the lab. [OWASP LLM05:2025 Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)

## Defensive controls and lessons

Disable raw HTML in the Markdown renderer and sanitize the resulting HTML with a maintained allowlist before displaying it. Keep review features such as code fences and lists, restrict link schemes, and apply the same policy across previews and stored comments. Use a restrictive Content Security Policy as a second layer.

A proposed regression check uses synthetic review comments with ordinary Markdown, raw markup, and unsupported link schemes. Confirm that expected formatting survives and that the final DOM contains only permitted elements, attributes, and links. Check both preview and stored-comment views. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and successful result status text, title, and difficulty. The date records when completion was reported. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
