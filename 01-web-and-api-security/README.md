# Web and API security

This module uses training challenges to understand where web and API controls fail and what an effective defense should enforce. The [Security Lab Journal](security-lab-journal/README.md) contains the challenge notes. First-party case studies will connect lessons from the labs to security requirements and regression tests in projects such as Aegis and UploadGuard.

## Challenge coverage

| Area | What the write-ups examine | Examples |
|---|---|---|
| Authentication and MFA | Server-side login decisions, pending verification state, password storage, and credential reuse | [CyberHeroes](security-lab-journal/tryhackme/cyberheroes.md), [No FA](security-lab-journal/cylab/no-fa.md), [Credential Stuffing](security-lab-journal/cylab/credential-stuffing.md) |
| Authorization and business logic | Object ownership, server-side policy enforcement, and the difference between what the interface shows and what the server permits | [Corridor](security-lab-journal/tryhackme/corridor.md), [Hashgate](security-lab-journal/cylab/hashgate.md), [Fool’s Mate](security-lab-journal/tryhackme/fools-mate.md) |
| Sessions and request trust | Session expiry and revocation, trustworthy rate-limit keys, and the limits of IP-based routing as a security control | [Old Sessions](security-lab-journal/cylab/old-sessions.md), [Crack the Gate 2](security-lab-journal/cylab/crack-the-gate-2.md), [North-South](security-lab-journal/cylab/north-south.md) |
| Input handling and injection | Bound SQL parameters, restricted database permissions, and the boundary between template source and user-supplied data | [Secret Box](security-lab-journal/cylab/secret-box.md), [SQL Map 1](security-lab-journal/cylab/sql-map-1.md), [SSTI2](security-lab-journal/cylab/ssti2.md) |
| Information disclosure | Sensitive data in cookies, HTML, diagnostic artifacts, and historical source revisions | [Cookie Monster Secret Recipe](security-lab-journal/cylab/cookie-monster-secret-recipe.md), [WebDecode](security-lab-journal/cylab/webdecode.md), [head-dump](security-lab-journal/cylab/head-dump.md), [Dev Diaries](security-lab-journal/tryhackme/dev-diaries.md) |
| AI-backed web applications | Access to model-serving interfaces and where an application should enforce authorization before retrieving protected data | [Oracle 9](security-lab-journal/tryhackme/oracle-9.md) |

The journal currently includes CyLab and TryHackMe entries, including retrospectives based on research. PortSwigger Web Security Academy and OWASP Juice Shop can supplement the journal when a lab illustrates a control worth documenting. Additional web topics include HTTPS, secure cookie attributes, CORS, Content Security Policy, and safe file handling.

## Planned API training

The [crAPI section](security-lab-journal/crAPI/README.md) will cover REST endpoint inventory, authentication and token handling, object and function authorization, request and response validation, data minimization, resource limits, and trust boundaries for third-party API calls. Use OpenAPI where available to document the surface, and an authorization matrix to capture expected behavior by role, operation, and resource ownership.

## Defensive verification

1. Document the observation, the reasoning behind it, and the control that would prevent or detect the issue.
2. In a first-party project, define expected behavior at a specific source revision. Use synthetic fixtures to cover both allowed and denied cases.
3. Link the resulting change and regression-test evidence when available. Record limitations and keep proposed controls pending verification until there is evidence.

Use OWASP Top 10, ASVS, and the API Security Top 10 to frame the discussion where relevant. Burp Suite and Postman can help document authorized HTTP and API behavior. Start with the [assessment report](../templates/assessment-report.md), [security requirements](../templates/security-requirements.csv), [authorization matrix](../templates/authorization-matrix.csv), and [control verification](../templates/control-verification.md) templates.

## Progress

**In Progress.** CyLab and TryHackMe notes are available. crAPI write-ups and first-party control verification are planned.
