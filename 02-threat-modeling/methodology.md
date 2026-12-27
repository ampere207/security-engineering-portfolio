# Threat modeling methodology

## Model the system

Pin the revision and define the scenario, authorization, exclusions and assumptions. Inventory assets and classify their sensitivity. Draw external entities, processes, stores and directional data flows. Label flows with data types, protocols and trust boundaries. Record open questions alongside the diagram.

## Review with STRIDE

| Category | Question |
|---|---|
| Spoofing | Can an identity claim be trusted? |
| Tampering | What protects data or state integrity? |
| Repudiation | What evidence makes actions attributable? |
| Information disclosure | What keeps sensitive data within intended boundaries? |
| Denial of service | What preserves availability under load or failure? |
| Elevation of privilege | Where are permissions enforced? |

Record design hypotheses by flow or component. Use LINDDUN as an optional privacy supplement when personal data is in scope.

## Prioritize and verify

Rate likelihood as Low (unlikely given scope and controls), Medium (plausible under credible conditions), or High (common conditions or recurring exposure). Rate impact as Low (limited), Medium (material but contained) or High (major harm to users, business or service). Explain the rationale and flag uncertainty.

| Likelihood / impact | Low | Medium | High |
|---|---|---|---|
| Low | Low | Low | Medium |
| Medium | Low | Medium | High |
| High | Medium | High | High |

Describe business impact, translate mitigations into testable requirements, and record ownership, acceptance criteria and verification evidence. Revisit likelihood and impact after controls are verified and document residual risk and limitations.

Use the [threat model](../templates/threat-model.md), [risk register](../templates/risk-register.csv), and [security requirements](../templates/security-requirements.csv) templates.
