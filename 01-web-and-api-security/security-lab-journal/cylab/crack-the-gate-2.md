# Crack the Gate 2

*CyLab Security Academy · Web Exploitation · Solved*

The lab gave me a known account and a password list. The login’s rate limiter was supposed to slow repeated attempts. The question was how the server decided that two requests came from the same client.

## Observation

I compared routine login failures with a successful result. The behavior showed that the limiter used an identity signal controlled by the requester.

## Reasoning

Looking at the request let me distinguish the submitted credentials from the HTTP metadata the server could use when counting failed attempts. Status and body length were useful for triage.

## What I learned

A rate limiter depends on the integrity of its key. I would test both the direct and proxied paths, confirm that client-supplied metadata cannot reset attempt counts, and apply account-based limits alongside source-based controls.
