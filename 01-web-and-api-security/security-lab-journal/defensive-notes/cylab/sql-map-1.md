# SQL Map 1

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

SQL Map 1 combined an injection flaw in an authenticated search feature with weak password storage. The login page was the entry point to the application, while the search feature exposed the database weakness.

## Observation

Unexpected catalog search behavior pointed to SQL injection. Access to authentication data illustrated the separate impact of overbroad database permissions.

## Reasoning

An ordinary catalog search gave the investigation a baseline and helped distinguish the intended search output from unrelated data the application should never have returned. Search exposed data outside its purpose, and the password storage design made the exposed verifier easier to misuse.

## What I learned

Bind search values and give the search component access only to its intended data. Store password verifiers using a dedicated, salted password-hashing function. In a regression test, verify that an ordinary session can search the catalog while receiving only catalog data. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
