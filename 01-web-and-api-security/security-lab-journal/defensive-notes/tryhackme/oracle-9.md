# Oracle 9

*TryHackMe · AI application security · Solved*

Oracle 9 presented a chatbot that acknowledged a sealed transmission and asked for authorization. I wanted to understand what the application treated as proof of authorization and where it enforced that decision.

## Observation

An independently exposed model service revealed configuration. It showed that the chatbot treated a model-level instruction as an access decision.

## Reasoning

The chat sounded as though it was asking for permission, but the condition I found was a model instruction that the application treated as an access check.

## What I learned

- **Model configuration is part of the attack surface.** Restrict access to model-serving interfaces and configuration data separately from access to the chat interface.
- **Keep access decisions in application code.** Verify the requester’s identity and permissions before retrieving protected data or passing it to the model. A system prompt can guide the model’s behavior, but it cannot establish who is authorized to see a record.
- **Test what the application exposes.** Check that an unauthenticated client cannot read private model configuration and that a user without access never receives the protected data through chat.
