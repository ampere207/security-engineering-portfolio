# HireMind AI threat model

<!-- Label unverified assumptions. Reference diagram element IDs and link related entries in the risk register. -->

## System context and scope

HireMind AI provides candidate discovery and shortlist decision support for recruiters. This draft covers ingestion, retrieval, ranking, presentation and export at [`38fa36a465d8513e9e156878a59f7f79fc16baeb`](https://github.com/ampere207/HireMind-AI/commit/38fa36a465d8513e9e156878a59f7f79fc16baeb) on `main`, reviewed 2026-12-27. The reviewed Compose definition describes a development stack [S2]. Production deployment, actual candidate datasets, hiring policy and legal conclusions are outside scope.

The review follows the [portfolio STRIDE methodology](../methodology.md), with a [supplementary privacy review](privacy-review.md). Source-confirmed architecture is distinguished from repository documentation [S1], design assumptions, proposed requirements and pending verification. No live systems or runtime behavior were examined.

## Architecture and data flow diagrams

[Architecture SVG](diagrams/architecture.svg) · [Draw.io](diagrams/architecture.drawio)

[Logical data flow SVG](diagrams/data-flow.svg) · [Draw.io](diagrams/data-flow.drawio)

Blue nodes denote external actors, purple nodes processes, and green nodes stores. Boundary IDs identify logical responsibility changes. Read/write arrows may be summarized by the direction of the initiating request.

| ID | Direction | Purpose | Data | Mechanism | Boundary | Evidence |
|---|---|---|---|---|---|---|
| DF-01 | E-01 → P-01 | Recruiter interaction and shortlist presentation | Job text, candidate and run views | Browser and Next.js | TB-01 | [S1], [S14] |
| DF-02 | P-01 → P-02 | Sign-in and authenticated application actions | Account or bearer session context | HTTP API client | TB-02 | [S3], [S5] |
| DF-03 | P-02 → P-01 | Application results and status | Candidate, job and run records | HTTP response | TB-02 | [S3], [S6], [S7] |
| DF-04 | P-02 → DS-01 | Record lookup and persistence | Users, candidate, job and task/run state | SQLAlchemy session | TB-03 | [S5], [S6], [S7], [S13] |
| DF-05 | P-02 → DS-02 | Queue import or ranking work | Task arguments and identifiers | Celery submission | TB-03 | [S6], [S7], [S15] |
| DF-06 | DS-02 → P-03 | Deliver queued work | Import reference or ranking run ID and weights | Celery worker | TB-03 | [S2], [S8], [S15] |
| DF-07 | DS-04 → P-03 | Read candidate import input | Candidate records from a supplied file | File read | TB-04 | [S6], [S8] |
| DF-08 | P-03 → DS-03 | Build and read retrieval artifacts | Candidate embeddings, FAISS index and mapping | Local artifact read/write | TB-04 | [S8], [S9] |
| DF-09 | P-03 → DS-01 | Read candidates and job text; persist status and shortlist | Profiles, rules and neural scores, explanations | SQLAlchemy session | TB-03 | [S8], [S13] |
| DF-10 | P-02 → E-01 | Deliver completed shortlist CSV | Shortlist fields selected by export handler | HTTP download | TB-01, TB-02 | [S7], [S14] |
| DF-11 | P-02 → DS-03 | Read retrieval artifacts for retrieval-only request | FAISS index, identifiers and similarity data | Local index access | TB-04 | [S7], [S9] |

The worker parses job text using NLP and rules, retrieves up to 2,000 candidates using semantic similarity, computes feature-based scores, and applies a neural cross-encoder to up to 500 candidates. It stores up to 100 shortlist entries with explanations. The export handler requires a completed run and emits candidate ID, rank, score and reasoning [S7], [S8]. The stages serve different purposes. Retrieval reduces the search space. Reranking evaluates candidate and job pairs within a smaller set. The reviewed path establishes local ranking components. Model acquisition and artifact provenance remain open [S8], [S9], [S10], [S11], [S12].

## Assets and data classification

The proposed classifications are Public for approved releases, Internal for operations, Confidential for candidate and job data and Restricted for credentials and candidate artifacts requiring stricter handling. C/I/A are qualitative confidentiality, integrity and availability needs. Accountable roles are pending owner decision.

| ID | Asset and purpose | Classification | C / I / A | Evidence |
|---|---|---|---|---|
| A-01 | Recruiter account and session data for access decisions | Confidential account; Restricted credential material | High / High / Medium | [S3], [S5] |
| A-02 | Candidate source files and profiles for discovery | Confidential | High / High / Medium | [S6], [S8], [S13] |
| A-03 | Job descriptions and extracted requirements for matching | Confidential | Medium / High / Medium | [S10], [S13] |
| A-04 | Embeddings, index mappings and model artifacts for retrieval and scoring | Confidential candidate derivatives; Internal model metadata | High / High / Medium | [S8], [S9], [S12] |
| A-05 | Ranking results, explanations and CSV for recruiter review | Confidential | High / High / Medium | [S7], [S8], [S14] |
| A-06 | Queue messages and task state for background work | Internal; Confidential where references disclose candidate context | Medium / High / High | [S8], [S13], [S15] |

## External entities, processes and stores

### External entities

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| E-01 | Recruiter and browser | Enters job context, reviews candidates and exports shortlists | [S1], [S14] |

### Application processes

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| P-01 | Next.js web client | Recruiter UI, session-aware API calls and export initiation | [S2], [S3], [S14] |
| P-02 | FastAPI API | Auth, candidate operations, rank submission, retrieval and export | [S4], [S5], [S6], [S7] |
| P-03 | Celery worker and ML pipeline | Import, embedding and index construction, scoring, reranking and persistence | [S8], [S9], [S10], [S11], [S12] |

### Data stores

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| DS-01 | PostgreSQL | Users, profiles, jobs, ranking runs and task records | [S2], [S13] |
| DS-02 | Redis | Celery messaging in the documented development stack | [S2], [S15] |
| DS-03 | Local FAISS artifacts | Embeddings cache, retrieval index and candidate mapping | [S1], [S8], [S9] |
| DS-04 | Candidate input file | Source artifact consumed by the import worker | [S6], [S8] |

Dependencies include Next.js, FastAPI, SQLAlchemy, PostgreSQL, Celery and Redis. The reviewed processing path uses spaCy, Sentence Transformers and FAISS. The cross-encoder scores relevance. The reviewed path does not establish a generative model or commercial inference service [S1], [S2], [S9], [S10], [S12].

## Trust boundaries

| ID | Logical boundary | Expected security properties | Responsibility | Flows |
|---|---|---|---|---|
| TB-01 | Recruiter ↔ web surface and downloads | Protect session context and confine candidate output to intended recruiters | Web and export handlers | DF-01, DF-10 |
| TB-02 | Web client ↔ API | Authenticate and authorize requests and minimize response fields | API authentication and route logic | DF-02, DF-03, DF-10 |
| TB-03 | API/worker ↔ broker and database | Restrict service access, preserve task and data integrity, correlate outcomes | API, worker and datastore configuration | DF-04–DF-06, DF-09 |
| TB-04 | API/worker ↔ local input and model-derived artifacts | Establish provenance and limit artifact access and lifecycle | Ingestion and retrieval components | DF-07, DF-08, DF-11 |

These are responsibility boundaries. Actual network isolation, service identities and file permissions were not established.

## STRIDE review and risk register

| Category | Objective and evidence context | Risk and requirement | Author question |
|---|---|---|---|
| Spoofing | Recruiter identity across session and API [S3], [S5] | R-01 / SR-01 | Which identities may use each application surface? |
| Tampering | Dataset, artifact, scoring and run integrity [S8], [S9], [S11], [S12] | R-02 / SR-02; R-08 / SR-08 | Which versions and review states must be reproducible? |
| Repudiation | Ranking and export accountability [S7], [S13] | R-03 / SR-03 | Which actions require auditable attribution? |
| Information disclosure | Candidate results, artifacts and exports [S7], [S8], [S9] | R-04 / SR-04; R-07 / SR-07 | What fields and retention periods are appropriate? |
| Denial of service | Availability and recovery of import and ranking work [S2], [S8] | R-05 / SR-05 | Which throughput and recovery targets matter? |
| Elevation of privilege | Least privilege across candidate and export operations [S6], [S7] | R-06 / SR-06 | Which roles and resources belong in the permission matrix? |

The [risk register](risk-register.csv) contains business-level hypotheses. Likelihood and impact are pending because actual exposure, data sensitivity and usage are unconfirmed. Apply the shared qualitative matrix after the author agrees on both inputs. No risk has been accepted.

## Security requirements and mitigation decisions

The [requirements register](security-requirements.csv) defines acceptance criteria for session identity, artifact provenance, accountability, minimization, bounded processing, access, lifecycle controls and human oversight. Treat fraud or other recruiter signals as inputs to a review process. Monitor evaluation quality and fairness separately from security controls. A ranking difference is not itself a security finding. Pin dataset, index, model and configuration references so reviewers can distinguish intentional changes from data or artifact drift.

## Control verification and residual risk

The [verification plan](control-verification.md) records eight proposed checks. Run them later against synthetic fixtures at an approved revision. Source-confirmed behavior describes static implementation structure and does not establish runtime control effectiveness. Residual risk remains **Pending owner decision**.

## Assumptions and limitations

Review limited to pinned source and documented development configuration. The presence of real candidates, external inference, configurable organization boundaries, retention policy, enterprise identity, production monitoring or automated hiring decisions was not established. Confirm dataset provenance, model artifact policy, eligibility and access rules, export destinations, deletion ownership and the human review process.

AI assistance was used for architecture documentation, source organization and drafting. Architectural assumptions, risk decisions and verification results require author review.

[S1]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/README.md
[S2]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/docker-compose.yml
[S3]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/web/src/lib/api.ts
[S4]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/main.py
[S5]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/routers/auth.py
[S6]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/routers/candidates.py
[S7]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/routers/rank.py
[S8]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/tasks/tasks.py
[S9]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/services/retrieval.py
[S10]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/services/jd_parser.py
[S11]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/services/ranking.py
[S12]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/services/reranker.py
[S13]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/models/models.py
[S14]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/web/src/app/dashboard/rankings/page.tsx
[S15]: https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/apps/api/app/core/celery_app.py
