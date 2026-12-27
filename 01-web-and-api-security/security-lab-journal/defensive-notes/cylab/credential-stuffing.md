# Credential Stuffing

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

The lab supplied a list of previously exposed username and password pairs and a separate login service. The question was whether an account had reused its credentials across services.

## Observation

The service accepted credentials reused from another source. The issue was credential reuse across services.

## What I learned

Enforce MFA, encourage unique passwords, and monitor failures across accounts and sources. Rate limits help contain repeated attempts, while MFA addresses the case where a leaked pair is correct on its first use. [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
