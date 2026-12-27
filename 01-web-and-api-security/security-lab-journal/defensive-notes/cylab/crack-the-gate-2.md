# Crack the Gate 2

*CyLab Security Academy · Web Exploitation · Solved*

The lab gave me a known account and a password list. The login’s rate limiter was supposed to slow repeated attempts. The question was how the server decided that two requests came from the same client.

## Observation

I compared routine login failures with a successful result. The behavior showed that the limiter used an identity signal controlled by the requester.

## What I learned

A rate limiter depends on the integrity of its key. I would test both the direct and proxied paths, confirm that client-supplied metadata cannot reset attempt counts, and apply account-based limits alongside source-based controls.
