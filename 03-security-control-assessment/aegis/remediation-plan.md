# Remediation and verification plan

| Order | Gap | Proposed action | Acceptance evidence |
|---|---|---|---|
| 1 | AG-G-01 | Approve minimum GitHub scopes per supported workflow and define who may import, analyze and view repository resources. Decide what happens to queued work after access changes. | Mocked OAuth and local synthetic accounts establish exact requested scopes and expected owner and non-owner behavior across HTTP, WebSocket and jobs. |
| 2 | AG-G-02 | Define expiry, sign-out, upstream grant revocation, encryption-key rotation and legacy token migration. | Controlled fixtures verify session rejection after logout, expected app-versus-provider revocation, safe token storage, and approved behavior during key rotation. |
| 3 | AG-G-03 | Inventory workspaces, results, graph and vector derivatives, and model context. Approve disclosure and retention rules. | A synthetic marker is present only in approved outputs. Mock provider requests omit disallowed fields. Removing a repository applies the documented cleanup policy. |
| 4 | AG-G-04 | Document workload limits, worker isolation and public error schemas. | Bounded synthetic workloads follow the agreed limits and recovery policy. Controlled failures return generic public errors and sanitized operator events. |

The application owner must confirm the operating profile and assign accountable roles before implementation or risk acceptance.
