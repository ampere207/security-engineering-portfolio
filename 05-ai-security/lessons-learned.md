# Lessons learned

- **Promotion eligibility belongs in the application.** Keep restricted coupon values out of model context. Enforce eligibility at disclosure and redemption. This is a proposed defense for the author-reported lab result. [DVLLM prompt injection write-up](dvllm/writeups/prompt-injection-basic.md)

- **The preview renderer owns output safety.** Treat generated markup as untrusted content and verify that formatting remains usable while active behavior stays inert. [BlogGen AI write-up](dvllm/writeups/insecure-output-handling-basic.md)

- **Budget both input and output.** Apply limits before dispatch and preserve normal requests. [ChatSupport Pro write-up](dvllm/writeups/model-dos-basic.md)

- **Verify a model before loading it.** Source approval, artifact integrity and behavior review answer different questions about a model release. [ModelHub write-up](dvllm/writeups/supply-chain-vulnerabilities-basic.md)

- **Apply access policy before context assembly.** Only documents the requester may access should reach the model or appear in citations. [DocuChat write-up](dvllm/writeups/information-disclosure-basic.md)

- **Keep tool inputs out of interpreters.** Use a typed client for a read-only weather lookup. [Insecure Plugin Design - Basic write-up](dvllm/writeups/insecure-plugin-design-basic.md)

- **Bind approval to the specific outbound action.** Enforce the approved sender, recipients, and message at the email gateway. [Excessive Agency - Basic write-up](dvllm/writeups/excessive-agency-basic.md)

- **Make verdicts traceable to evidence.** Show the source that supports the claim and abstain when the evidence is insufficient. [FactChecker write-up](dvllm/writeups/overreliance-basic.md)

- **Separate inference from diagnostics.** Restrict model internals to operator interfaces and keep public responses within the prediction contract. [SentimentAPI write-up](dvllm/writeups/model-theft-basic.md)

- **Authorize access where records are fetched.** The banking service should enforce account scope using the authenticated session. [BankBot write-up](dvllm/writeups/prompt-injection-advanced.md)

- **Check the HTML that reaches the browser.** Apply an allowlist after Markdown rendering and check the same policy in preview and stored views. [CodeReview Bot write-up](dvllm/writeups/insecure-output-xss.md)

- **Cap work in flight.** Pair request quotas with concurrency limits and bounded queues to preserve shared inference capacity. [QuickAnswer API write-up](dvllm/writeups/resource-exhaustion.md)
