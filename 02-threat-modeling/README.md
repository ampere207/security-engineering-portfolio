# Threat modeling

## Overview and objectives

Review architecture and prioritize mitigations across four applications.

## Scope

Use the [review methodology](methodology.md) for assets, data flows, trust boundaries and design decisions. The root portfolio lists the [four systems](../README.md#architecture-review-projects).

## Planned tools and references

STRIDE, optional LINDDUN for privacy, and planned use of Draw.io or OWASP Threat Dragon.

## Planned deliverables

A model, editable diagram and risk register per system. Use the case study index below for the drafts.

## Evidence requirements

Cite architecture sources and distinguish hypotheses, existing controls and observed verification.

Templates are available for [threat-model.md](../templates/threat-model.md), [risk-register.csv](../templates/risk-register.csv).

## Case studies

| Application | Review artifacts |
|---|---|
| [BillFlow](billflow/README.md) | [Threat model](billflow/threat-model.md), [executive summary](billflow/executive-summary.md), [risk register](billflow/risk-register.csv), [architecture](billflow/diagrams/architecture.svg) |
| [HireMind AI](hiremind-ai/README.md) | [Threat model](hiremind-ai/threat-model.md), [privacy review](hiremind-ai/privacy-review.md), [executive summary](hiremind-ai/executive-summary.md), [risk register](hiremind-ai/risk-register.csv), [requirements](hiremind-ai/security-requirements.csv), [architecture](hiremind-ai/diagrams/architecture.svg) |
| [Atlas Flow](atlas-flow/README.md) | [Threat model](atlas-flow/threat-model.md), [executive summary](atlas-flow/executive-summary.md), [risk register](atlas-flow/risk-register.csv), [requirements](atlas-flow/security-requirements.csv), [Zero Trust](atlas-flow/zero-trust-review.md), [service authorization](atlas-flow/service-authorization-matrix.csv), [architecture](atlas-flow/diagrams/architecture.svg) |
| [ChangeFlow](changeflow/README.md) | [Threat model](changeflow/threat-model.md), [executive summary](changeflow/executive-summary.md), [risk register](changeflow/risk-register.csv), [requirements](changeflow/security-requirements.csv), [IAM governance](changeflow/iam-governance-review.md), [RBAC](changeflow/rbac-matrix.csv), [architecture](changeflow/diagrams/architecture.svg) |

## Progress

**In Progress.** All four case studies have drafts pending author review. Control verification remains pending.
