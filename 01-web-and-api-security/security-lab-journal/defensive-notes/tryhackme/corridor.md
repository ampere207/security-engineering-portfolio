# Corridor

*TryHackMe · Web application security · Solved*

Corridor opened on a picture of a hallway with clickable doors. Each door led to a different URL. The puzzle was to work out what the URLs represented and whether the doors shown on the landing page were the only ones the server would serve.

## Observation

I compared door references to understand whether they were derived from visible values. The server returned an unlisted resource without an independent access check.

## Reasoning

The important distinction was that I could recognize the inputs because the candidate set was small and predictable.

## What I learned

Corridor illustrates an **insecure direct object reference (IDOR)**. The URL referred to a door resource, and the server returned the resource without enforcing whether the requester should be able to access it. The landing page controlled which doors users could see. The server needed its own access check for each door request.

Even a stronger hash would leave predictable door numbers easy to guess. The fix is to enforce access on the server for every requested object, then test that a request for an unauthorized object is rejected regardless of how its identifier is formatted.
