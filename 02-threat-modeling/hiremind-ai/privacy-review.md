# HireMind AI privacy review

This [LINDDUN](https://linddun.org/) supplement addresses candidate information and derived artifacts. The [threat model](threat-model.md) records the pinned source and data flows. The policy expectations below are proposed. The review establishes no legal conclusions, consent mechanism, approved data source or retention period.

## Candidate information lifecycle

1. **Collection and ingestion.** The upstream collection purpose and permission are unconfirmed. The source accepts an existing candidate input file for worker import (DF-05 through DF-07).
2. **Storage and derivation.** The worker persists candidate records, constructs representations and embeddings, and builds the retrieval index (DF-08, DF-09).
3. **Ranking and presentation.** A job description is parsed and used to retrieve and rank candidates. The run stores a shortlist and explanations for recruiter review (DF-02 through DF-06, DF-09, DF-11).
4. **Export.** The API supports a downloadable shortlist (DF-10). The recipient's storage and onward handling require a separate policy.
5. **Retention and deletion.** Approve triggers and ownership for profile data, input files, derived artifacts, run records, logs, backups and exported copies. A source record removal alone does not define how the index or existing shortlists should change.

## LINDDUN design review

| Category | Privacy objective and scope | Proposed control and evidence status | Owner question |
|---|---|---|---|
| Linking | Limit linkage of profiles, index mappings, runs and exports beyond shortlist work. | Scope identifiers and restrict mapping access. SR-04 and SR-06 proposed. | Which correlations serve the documented purpose? |
| Identifying | Minimize identity disclosure in browsing, ranking and export. | Use identifiers or summarized fields where full identity is unnecessary. SR-04 proposed. | When must a reviewer know the candidate identity? |
| Non-repudiation | Limit unnecessary permanent attribution while maintaining operational accountability. | Restrict audit access and retain minimal event metadata. SR-03 proposed. | Which events require durable attribution and for how long? |
| Detecting | Protect candidate presence or shortlist inclusion from unintended audiences. | Restrict candidate, result and export visibility and approve response semantics. SR-06 proposed. | Who may infer that a candidate is in the dataset? |
| Data disclosure | Protect files, profiles, embeddings, output and downloaded copies. | Approve field allowlists, access rules and export destinations. SR-04 and SR-06 proposed. | Which recipients, fields and destinations are approved? |
| Unawareness | Make processing purpose, derivation and recruiter use understandable to affected people. | Document the data source, workflow, explanation limits and owner-approved notice. SR-08 proposed. | Who provides notice and answers candidate questions? |
| Non-compliance | Keep processing and lifecycle decisions aligned with approved policy. | Record provenance, retention decisions and deletion responsibility. SR-02 and SR-07 proposed. | Which organizational requirements govern collection, reuse and deletion? |

## Data governance decisions

| Data | Purpose and sensitivity | Intended access | Retention and deletion expectation | Evidence status |
|---|---|---|---|---|
| Input files and profiles | Import and recruiting; confidential | Approved importing service and eligible recruiters | Owner sets triggers and responsible operator for files and records | Source paths observed; policy pending |
| Job text and extracted requirements | Matching; confidential | Authorized recruiters and ranking worker | Owner sets archiving and deletion rules | Processing observed in source; policy pending |
| Embeddings and index mappings | Retrieval; confidential derivatives | Approved application and worker processes | Owner defines refresh and removal rules as profiles change | Artifacts observed in source; policy pending |
| Run results and explanations | Review and decision support; confidential | Authorized reviewer and application processes | Owner sets run retention and records how removals affect prior results | Persistence observed in source; policy pending |
| CSV copies | Approved shortlist sharing; confidential | Designated recipients | Export recipient handles copies under an owner-approved policy | Download path observed in source; governance pending |
| Audit metadata | Accountability; internal or confidential depending on content | Designated operators or reviewers | Owner limits fields, access and retention | Proposed under SR-03 |

Auditability and privacy can pull in different directions. Keep an authorized reviewer able to reconstruct the decision through event and run IDs, actor and action metadata, and version references. Avoid copying full profiles into audit records. Use the [verification plan](control-verification.md) to check approved fields, access and lifecycle behavior. No privacy controls were tested.
