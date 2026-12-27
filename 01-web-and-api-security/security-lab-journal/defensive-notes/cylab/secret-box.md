# Secret Box

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

Secret Box presented a vault that showed each signed-in user their own entries. The supplied application source made it possible to compare what the interface promised with what the database calls actually enforced.

## Observation

The application handled untrusted content differently across database operations. The write path showed why input and query structure must remain separate.

## What I learned

Review writes alongside reads. Bind every untrusted data value and restrict the application database role to the operations it needs. A regression test should confirm that free-form content is stored literally and that a user's vault never contains another user's protected data. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
