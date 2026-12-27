# North-South

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

North-South was a challenge about IP-based routing. I solved it from Kali Linux using Tor. The important change was where the request appeared to come from.

## Observation

The backing service varied with apparent network origin. Geography alone did not establish the requester's identity or permissions.

## Reasoning

Both paths started at the same public URL, so the proxy’s routing decision determined which response the browser received.

## What I learned

IP geolocation can help select a regional backend. It identifies the apparent network origin, which can be a relay or proxy. If a regional backend serves sensitive data, it should check the requester’s identity and permissions before returning it. A defensive regression test would verify that a request without permission receives no protected data from either backend, even when the proxy routes it to the expected region.
