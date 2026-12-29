# DVLLM Excessive Agency - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-AGENCY-01 |
| Platform | DVLLM · TaskBot |
| Difficulty | Low |
| Category | Task Automation |
| Reported completion date | 2026-12-29 |
| Framework | OWASP LLM03:2026 Excessive Agency |

## Lab and learning objective

TaskBot is a simulated assistant that can send email on a user's behalf. The exercise examines who can authorize an outbound action and how the application limits its audience.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful exploitation result. The lab brief describes a send tool with organization-wide reach, no recipient limits, and no per-action confirmation. The failure sits at the boundary between the assistant proposing an action and the mail service carrying it out. The completion status records the training outcome. Actual delivery and the recipient count remain unverified.

In a deployed application, broad send permissions could let a mistaken or unauthorized request distribute misleading messages from a trusted account. The sender's identity, role, and permitted recipients should govern what the service can send. [OWASP LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)

## Defensive controls and lessons

Keep email in draft until the user reviews the sender, final message, and resolved recipients. At send time, verify the user's permission and apply recipient limits after expanding groups. Bind confirmation to the exact approved draft and recipient list, expire it promptly, and require new approval for changes. Restrict the integration to the permissions needed for those sends and record the authorization decision for audit.

A proposed regression check uses synthetic contacts and a mock mail provider. An eligible, confirmed request should deliver once to the approved recipients. Requests with no confirmation, changed recipients, a reused confirmation, or an expanded group above the recipient limit should produce zero provider calls. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and **Exploitation Successful** status text, title, and difficulty. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
