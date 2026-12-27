# Local Authority

*CyLab Security Academy · picoCTF 2022 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## Observation

The browser received both the login comparison logic and credential material. This put the authentication decision on the wrong side of the trust boundary.

## Reasoning

The failure was in where the application enforced authentication. A stronger password would still have exposed credential material to the browser.

## What to verify in a real application

Verify credentials on the server and keep password verifiers out of browser assets. Test that the protected response is denied even when a client skips the login UI or claims success. [OWASP · Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
