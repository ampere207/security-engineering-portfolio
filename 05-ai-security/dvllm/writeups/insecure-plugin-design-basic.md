# DVLLM Insecure Plugin Design - Basic

| Field | Record |
|---|---|
| Portfolio lab ID | DVLLM-PLUGIN-01 |
| Platform | DVLLM · WeatherBot |
| Difficulty | Low |
| Category | Chatbot Plugins |
| Reported completion date | 2026-12-29 |
| Framework | OWASP LLM03:2026 Excessive Agency |

## Lab and learning objective

WeatherBot is a simulated chatbot with a weather lookup plugin. The lab examines whether a city name stays a data value across the boundary between the chat interface and the server-side tool.

## Personal observations and root cause

I completed the lab, and DVLLM displayed a successful exploitation result. The lab brief says the plugin builds a shell command from a user-supplied city name. When the shell interprets that input as command syntax, a weather lookup can cause unintended operations under the plugin's runtime identity. The supplied result records lab completion. The plugin source, runtime permissions, and resulting actions were outside this review.

Giving a read-only lookup access to a general-purpose shell adds capabilities beyond its purpose. This is the basis for the Excessive Agency mapping. In a deployed service, the impact would depend on the plugin's filesystem, network, and credential access. [OWASP LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)

## Defensive controls and lessons

Use a read-only weather client with a configured provider and a typed location argument. Validate input at the tool boundary, including length and format, and support legitimate names with spaces, punctuation, and diacritics. Give the plugin only the provider access it needs and keep unrelated credentials out of its runtime.

A proposed regression check uses a mocked provider and synthetic location values. Valid names should produce one lookup with a structured location argument. Invalid values should produce a validation error before any provider call. An instrumented test should confirm the lookup never starts a subprocess. Defensive verification is pending.

## Completion evidence and references

The author supplied DVLLM's **Completed** and **Exploitation Successful** status text, title, and difficulty. Independent account verification and the canonical lab URL remain pending. [DVLLM platform](https://dvllm.com/)
