# Atlas Flow threat model

<!-- Label unverified assumptions. Reference diagram element IDs and link related entries in the risk register. -->

## System context and scope

Atlas Flow coordinates user-defined workflows whose tasks can have dependencies. The review covers the normal management, orchestration, worker and event paths at [`ca82e5c5eee3fa195a031a541c9dee3f607e9edb`](https://github.com/ampere207/atlas-flow/commit/ca82e5c5eee3fa195a031a541c9dee3f607e9edb) on `main`, reviewed 2026-12-27. The [portfolio methodology](../methodology.md) governs STRIDE. The [Zero Trust review](zero-trust-review.md) applies a supplementary design lens.

The source review establishes logical application relationships. Repository documentation describes a Docker-based development setup [S1]. Live infrastructure, handler execution, operational settings, production security, broker guarantees and runtime control effectiveness are outside the review. Assumptions and proposed requirements remain distinct from source observations.

## Architecture and data flow diagrams

[Architecture SVG](diagrams/architecture.svg) · [Editable Draw.io](diagrams/architecture.drawio)

[Data flow SVG](diagrams/data-flow.svg) · [Editable Draw.io](diagrams/data-flow.drawio)

Blue represents a client, purple application processes and broker, and green persistent or coordination stores. Arrows identify initiating direction. HTTP proxy and store responses are summarized unless separately listed. Dashed arrows identify asynchronous broker exchanges.

| ID | Direction | Purpose | Data | Mechanism | Boundary | Evidence |
|---|---|---|---|---|---|---|
| DF-01 | E-01 → P-01 | Workflow and account requests | Identity context and workflow inputs | HTTP | TB-01 | [S2] |
| DF-02 | P-01 → E-01 | Status, history and application responses | Workflow and task results | HTTP | TB-01 | [S2], [S3] |
| DF-03 | P-01 → P-02 | Account and token lifecycle | Authentication request context | HTTP proxy | TB-02 | [S3], [S4] |
| DF-04 | P-01 → P-03 | Create, execute, cancel and inspect workflows | Workflow identifiers and definitions | HTTP proxy | TB-02 | [S2], [S3], [S5] |
| DF-05 | P-01 → P-04 | Worker administration | Registry and heartbeat records | HTTP proxy | TB-02 | [S2], [S3], [S9] |
| DF-06 | P-02 → DS-01 | Account storage | User records | SQL | TB-04 | [S4] |
| DF-07 | P-03 → DS-01 | Workflow and task state persistence | Definitions, state and history | SQL | TB-04 | [S7] |
| DF-08 | P-03 → P-07 | Submit work and orchestration events | Assignments and event context | NATS publish | TB-03 | [S5], [S6] |
| DF-09 | P-07 → P-05 | Deliver work | Task assignments | NATS subscription | TB-03 | [S8] |
| DF-10 | P-05 → P-07 | Report outcomes and capacity | Results, progress events and heartbeats | NATS publish | TB-03 | [S8] |
| DF-11 | P-07 → P-03 | Distribute results | Task result messages | NATS subscription | TB-03 | [S6] |
| DF-12 | P-07 → P-06 | Distribute execution events | Workflow and task event metadata | NATS subscription | TB-03 | [S12], [S13] |
| DF-13 | P-06 → DS-01 | Persist execution events | Execution event records | SQL | TB-04 | [S13], [S14] |
| DF-14 | P-04 → DS-02 | Coordinate work claims in worker-service runtime | Lease keys and TTL state | Redis client | TB-04 | [S9], [S10], [S11] |
| DF-15 | P-04 → DS-01 | Read or update worker registry | Worker and heartbeat state | SQL | TB-04 | [S9], [S10] |
| DF-16 | P-04 → P-07 | Publish worker-service runtime events | Task and execution event metadata | NATS publish | TB-03 | [S9], [S10] |

A user submits or starts a workflow through the gateway. The workflow repository stores definitions and task state. The NATS orchestrator checks readiness, selects from available worker candidates and dispatches work. The standalone agent receives assignments and publishes results and heartbeats. The orchestrator processes task outcomes and advances or retries work according to the reviewed logic [S2], [S5]–[S8], [S16]. The event service consumes events and writes history [S12]–[S14]. The worker service boots a separate lease-backed runtime. The deployment profile that uses each path and the interaction between paths require author confirmation [S5], [S9]–[S11].

## Assets and data classification

Classifications are proposed. Public means approved for release, Internal means operational use, Confidential means access by authorized roles only, and Restricted covers secrets or sensitive task material. C/I/A are proposed needs. Asset ownership is pending.

| ID | Asset | Purpose | Classification | C / I / A | Evidence |
|---|---|---|---|---|---|
| A-01 | Account and token material | Identify a caller | Confidential accounts; Restricted tokens | High / High / Medium | [S2], [S4] |
| A-02 | Workflow definitions and ownership | Define authorized jobs and dependencies | Confidential | Medium / High / Medium | [S5], [S7] |
| A-03 | Task inputs, assignments, results and attempt state | Execute and advance workflow steps | Confidential; Restricted where task data warrants | High / High / High | [S6], [S7], [S8] |
| A-04 | Worker registry, capabilities and capacity signals | Match work to eligible available workers | Internal | Medium / High / High | [S8], [S9] |
| A-05 | Lease and recovery state | Coordinate claims and recover stalled processing | Internal | Low / High / High | [S10], [S11], [S15], [S16] |
| A-06 | Execution events and history | Support oversight and reconstruction | Internal; Confidential where payload carries workflow context | Medium / High / Medium | [S12], [S13], [S14] |

## External entities, processes and stores

### External entities

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| E-01 | User and management client | Submits workflow operations and reads status. | [S1] |

### Application processes and broker

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| P-01 | Gateway | Exposes HTTP routes and proxies requests to application services. | [S2], [S3] |
| P-02 | Auth service | Handles account and token lifecycle operations. | [S4] |
| P-03 | Workflow service | Persists workflows and orchestrates dependency-ready tasks and results. The startup also wires an older orchestrator for compatibility. | [S5], [S6], [S7] |
| P-04 | Worker service | Exposes worker registration and heartbeat interfaces and starts a runtime using leases and an in-memory dispatcher. | [S9], [S10], [S11] |
| P-05 | Standalone worker agent | Subscribes for assignments, reports capacity and executes configured handlers. | [S8] |
| P-06 | Event service | Consumes execution events and writes event records. | [S12], [S13], [S14] |
| P-07 | NATS broker | Mediates logical asynchronous assignment, result, heartbeat and event exchanges. | [S5], [S8], [S12] |

### Data stores

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| DS-01 | PostgreSQL | Stores application state and execution event records. | [S4], [S7], [S9], [S14] |
| DS-02 | Redis | Provides the worker service with lease state. | [S9], [S11] |

Documented dependencies include Go and Gin for service HTTP APIs, NATS for messaging, PostgreSQL for structured records, Redis for worker leases, and Docker for the documented development setup [S1], [S2], [S5], [S9], [S11], [S14].

## Trust boundaries

| ID | Boundary | Expected properties | Responsible components | Flows |
|---|---|---|---|---|
| TB-01 | Management client ↔ gateway | Identify the caller and confine workflow data to permitted readers | Gateway and resource-owning services | DF-01, DF-02 |
| TB-02 | Gateway ↔ application services | Preserve authenticated context and authorize resource actions | Gateway, auth, workflow and worker services | DF-03–DF-05 |
| TB-03 | Publishers and subscribers ↔ NATS | Scope publish and subscribe permissions and bind messages to expected work | Broker policy, workflow service, workers and event consumer | DF-08–DF-12, DF-16 |
| TB-04 | Application components ↔ PostgreSQL and Redis | Constrain reads, writes and lease operations to their intended roles | Services and datastore policy | DF-06, DF-07, DF-13–DF-15 |

These boundaries express responsibility and sensitivity changes. They do not establish private networks, service mesh, mutual TLS or deployed isolation.

## STRIDE review and risk register

The [risk register](risk-register.csv) records design hypotheses. Ratings are pending until the operating profile, available evidence and plausible business impact can be reviewed using the [shared qualitative matrix](../methodology.md).

| STRIDE objective | Evidence context | Risk and requirement | Author decision |
|---|---|---|---|
| Spoofing | Auth and worker identity [S4], [S8] | R-01 / SR-01 | Choose workload enrollment and caller identity policy. |
| Tampering | Assignment/result state and lease handling [S6], [S7], [S11] | R-02 / SR-02; R-07 / SR-07 | Define result binding and stale-lease outcomes. |
| Repudiation | Event subscription and persistence [S13], [S14] | R-03 / SR-03 | Decide which actions and outcomes need attribution. |
| Information disclosure | Management responses and event payloads [S2], [S6], [S14] | R-04 / SR-04 | Approve permitted fields and communication protection. |
| Denial of service | Worker capacity, retries and recovery [S8], [S15], [S16] | R-05 / SR-05 | Set budgets and recovery criteria per execution path. |
| Elevation of privilege | Workflow and worker responsibilities [S5], [S7], [S8], [S9] | R-06 / SR-06 | Approve who can run each task type and act on each resource. |

## Security requirements and mitigation decisions

The [requirements register](security-requirements.csv) specifies measurable acceptance criteria, and the [service authorization matrix](service-authorization-matrix.csv) scopes operations to documented responsibilities. Clarify the active worker path before selecting lease or retry controls. An idempotency requirement preserves state integrity, while a convergence target measures recovery. Both can use the same fixture and require distinct assertions.

## Control verification and residual risk

The [verification plan](control-verification.md) maps CV-01 through CV-07 to the proposed controls. Verification should use synthetic local fixtures and approved non-sensitive policy evidence. No runtime checks were performed. Residual risk remains pending owner decision.

## Assumptions and limitations

The static review is pinned to `ca82e5c5eee3fa195a031a541c9dee3f607e9edb`. Deployment topology, exact worker enrollment policy, transport protection, broker persistence and delivery guarantees, monitoring coverage, handler sandboxing and resource limits remain unverified. Supporting retry, timeout and leasing code establishes design mechanisms whose operational behavior requires testing.

Confirm which worker paths are supported, how assignment and result identities are bound, which actions require audit records, how long event data is retained, and what should happen during duplicate outcomes, cancellation, lease expiry, broker interruption and recovery.

AI assistance was used for architecture documentation, source organization and drafting. Architectural assumptions, risk decisions and verification results require author review.

[S1]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/README.md
[S2]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/gateway-service/cmd/main.go
[S3]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/gateway-service/internal/proxy/gateway_proxy.go
[S4]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/auth-service/cmd/main.go
[S5]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/workflow-service/cmd/main.go
[S6]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/workflow-service/internal/runtime/nats_orchestrator.go
[S7]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/workflow-service/internal/repository/workflow_repository.go
[S8]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/cmd/worker-agent/main.go
[S9]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/worker-service/cmd/main.go
[S10]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/worker-service/internal/runtime/worker_runtime.go
[S11]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/shared/runtime/lease.go
[S12]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/event-service/cmd/main.go
[S13]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/event-service/internal/subscriber/nats_subscriber.go
[S14]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/shared/runtime/event_store_postgres.go
[S15]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/shared/runtime/failure_recovery.go
[S16]: https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/backend/shared/runtime/retry_manager.go
