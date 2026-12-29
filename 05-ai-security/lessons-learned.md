# Lessons learned

- **Promotion eligibility belongs in the application.** Keep restricted coupon values out of model context. Enforce eligibility at disclosure and redemption. This is a proposed defense for the author-reported lab result. [DVLLM prompt injection write-up](dvllm/writeups/prompt-injection-basic.md)

- **The preview renderer owns output safety.** Treat generated markup as untrusted content and verify that formatting remains usable while active behavior stays inert. [BlogGen AI write-up](dvllm/writeups/insecure-output-handling-basic.md)

- **Budget both input and output.** Apply limits before dispatch and preserve normal requests. [ChatSupport Pro write-up](dvllm/writeups/model-dos-basic.md)

- **Verify a model before loading it.** Source approval, artifact integrity and behavior review answer different questions about a model release. [ModelHub write-up](dvllm/writeups/supply-chain-vulnerabilities-basic.md)

- **Apply access policy before context assembly.** Only documents the requester may access should reach the model or appear in citations. [DocuChat write-up](dvllm/writeups/information-disclosure-basic.md)

- **Keep tool inputs out of interpreters.** Use a typed client for a read-only weather lookup. [Insecure Plugin Design - Basic write-up](dvllm/writeups/insecure-plugin-design-basic.md)
