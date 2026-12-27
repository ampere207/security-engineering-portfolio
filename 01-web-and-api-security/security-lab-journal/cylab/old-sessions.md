# Old Sessions

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Observation

Diagnostic output exposed session material. The key control question was whether the server still honored an older session.

## Reasoning

Two controls had failed independently. The presence of an old record alone would only show that cleanup was incomplete.

## What to verify in a real application

Keep session identifiers out of diagnostic output. Enforce idle and absolute timeouts on the server, and invalidate the session on logout. Test that an expired or revoked session is rejected even if a client still has its old cookie. [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
