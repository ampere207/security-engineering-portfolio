# No FA

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

No FA paired a Flask login with two supplied artifacts, the application source and a leaked SQLite user database. This retrospective reconstructs the challenge behavior from public research.

## Observation

The pending login exposed material needed for the second factor. The database and login behavior also raised separate concerns about password verifier storage.

## Reasoning

The source explained how the stored password verifiers were produced and showed the lack of per-user salting or an intentionally expensive password-hashing function. A signed session protects integrity, while confidentiality requires a separate control. A functioning comparison and an expiration window were insufficient because the expected code had already been disclosed.

## What I learned

- **A database leak and a weak verifier compound each other.** Use a dedicated password-hashing function such as Argon2id with a unique salt per password. [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **Trace where the expected code goes.** For a server-issued OTP, keep the expected value or its verifier on the server, bind it to the pending login, and expire it promptly. Deliver the code through the intended second factor and consume it on successful verification. [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- **Verify both the response and the protected route.** Check that the pending-login response keeps OTP material server-side, and confirm that protected routes deny a session until both factors have succeeded.
