# IntroToBurp

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## Observation

A normal invalid code was rejected. A malformed verification request exposed protected data, indicating the application failed to enforce completion of the second factor.

## Reasoning

The rejected code showed the app could reject at least one form of invalid input. The server also needed to enforce the second-factor state before granting access.

## What to verify in a real application

Keep the session in a pending state until server-side verification succeeds. Add regression cases for incomplete and invalid input, and assert that every protected route still denies access in the pending state. [OWASP · Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
