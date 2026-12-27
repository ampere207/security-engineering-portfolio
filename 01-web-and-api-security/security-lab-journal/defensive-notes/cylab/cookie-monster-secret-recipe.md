# Cookie Monster Secret Recipe

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Observation

The response set a cookie even though the page reported access denied. The cookie contained protected data in reversible encodings.

## Reasoning

The visible page describes the result of authentication. Both layers are reversible ways of representing bytes, so the application had already sent the underlying information to the browser.

## What to verify in a real application

Keep protected values on the server and use an opaque identifier when a browser needs to refer to session state. Review response headers and stored cookies on failed requests as well as successful ones. A denial page can coexist with an unintended disclosure elsewhere in the response.
