# Web and API security

This module uses training challenges to understand where web and API controls fail and what an effective defense should enforce. The [Security Lab Journal](security-lab-journal/README.md) contains the challenge notes. First-party case studies will connect lessons from the labs to security requirements and regression tests in projects such as Aegis and UploadGuard.

## Web security scope

- **Identity and sessions** — Server-side authentication, MFA, password storage, credential reuse, secure cookies, session expiry, and revocation.
- **Authorization and business logic** — Object ownership, role and function permissions, server-side policy enforcement, and workflow rules.
- **Input handling and injection prevention** — Input validation, parameterized SQL, safe template rendering, output encoding, and secure file handling.
- **Browser and network trust** — HTTPS, CORS, Content Security Policy, trusted proxy boundaries, rate limiting, and the limits of IP-based controls.
- **Information disclosure** — Sensitive data in responses, client assets, debug endpoints, diagnostic artifacts, and source history.
- **AI-backed application boundaries** — Access to model-serving interfaces and application-level authorization before retrieving protected data.

The journal includes CyLab and TryHackMe entries, including research-based retrospectives. PortSwigger Web Security Academy and OWASP Juice Shop can supplement that coverage.

## Planned API training

The [crAPI section](security-lab-journal/crAPI/README.md) will cover REST endpoint inventory, authentication and token handling, object and function authorization, request and response validation, data minimization, resource limits, and trust boundaries for third-party API calls. Use OpenAPI where available to document the surface, and an authorization matrix to capture expected behavior by role, operation, and resource ownership.

## Defensive verification

1. Document the observation, the reasoning behind it, and the control that would prevent or detect the issue.
2. In a first-party project, define expected behavior at a specific source revision. Use synthetic fixtures to cover both allowed and denied cases.
3. Link the resulting change and regression-test evidence when available. Record limitations and keep proposed controls pending verification until there is evidence.

Use OWASP Top 10, ASVS, and the API Security Top 10 to frame the discussion where relevant. Burp Suite and Postman can help document authorized HTTP and API behavior. Start with the [assessment report](../templates/assessment-report.md), [security requirements](../templates/security-requirements.csv), [authorization matrix](../templates/authorization-matrix.csv), and [control verification](../templates/control-verification.md) templates.

## Progress

**In Progress.** CyLab and TryHackMe notes are available. crAPI write-ups and first-party control verification are planned.
