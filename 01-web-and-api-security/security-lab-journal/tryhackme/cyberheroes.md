# CyberHeroes

*TryHackMe · Web application security · Solved*

CyberHeroes presents a members-only login. The room’s central question is where the app decides whether someone can get in. This retrospective reconstructs the challenge behavior from public research. [TryHackMe room](https://tryhackme.com/room/cyberheroes)

## Observation

The failed login produced no network request. That pointed to a browser-side decision, and the page had received credential material before any server-side authentication.

## Reasoning

The browser had evaluated the input locally, so there was no server response to investigate for that attempt.

## What I learned

When reviewing the design, check what the browser receives before login and what the server requires before returning protected content. A regression test should request that content directly with no session and confirm that the response includes no protected data.
