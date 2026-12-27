# Hashgate

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

Hashgate starts with an organization’s login portal and ends with a question about profile ownership. This retrospective reconstructs the challenge behavior from public research. [CyLab challenge page](https://learn.cylabacademy.org/library/750)

## Observation

The profile reference looked opaque, but it was derived from a predictable identifier. An ordinary account received protected profile data because the server did not enforce ownership.

## Reasoning

The guest profile established a baseline for what an ordinary account should see. The account remained a guest when it received protected content.

## What I learned

Hashing a predictable identifier changes its appearance. The application still needs an authorization check on every profile request, including direct requests for a profile the interface never links to. I’d cover both sides in a regression test. An ordinary account should receive its own profile, and a request from the same session for another account should return no protected data. [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
