# Remediation and verification plan

| Order | Gap | Proposed action | Acceptance evidence |
|---|---|---|---|
| 1 | HM-G-01 | Approve role, operation, ownership and field rules across API and export surfaces. | Two synthetic recruiters exercise permitted and denied actions. Denials return no protected fields and create no work. Verify approved CSV consumers and field handling. |
| 2 | HM-G-02 | Approve classification, access and retention rules for input files, profiles, embeddings, runs and exported copies. Document deployment data protection. | A synthetic removal updates or invalidates relevant stores under the approved policy. Sanitized configuration proves permitted access and transport handling. |
| 3 | HM-G-03 | Document import approval, queue admission, worker limits and recovery semantics. | Bounded synthetic import and ranking fixtures stay within configured policy and reach documented states after a controlled interruption. |
| 4 | HM-G-04 | Standardize public error responses and approve a structured log field list. | A controlled internal exception yields a stable generic response and a correlated sanitized log event. |

Owners and due dates are pending. The source repository was left unchanged. Treat changes as proposed until the owner approves scope and test criteria.
