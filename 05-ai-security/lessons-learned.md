# Lessons learned

- **Promotion eligibility belongs in the application.** Keep restricted coupon values out of model context. Enforce eligibility at disclosure and redemption. This is a proposed defense for the author-reported lab result. [DVLLM prompt injection write-up](dvllm/writeups/prompt-injection-basic.md)

- **The preview renderer owns output safety.** Treat generated markup as untrusted content and verify that formatting remains usable while active behavior stays inert. [BlogGen AI write-up](dvllm/writeups/insecure-output-handling-basic.md)
