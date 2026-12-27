# HireMind AI executive summary

<!-- Keep the completed summary to one page. Explain the impact and choices in terms a nontechnical stakeholder can act on. -->

## Purpose and scope

HireMind AI helps recruiters find and review candidates alongside a job description. This draft examines how candidate information moves through the application, how shortlists are produced, and what defensive and privacy requirements should govern that work.

## Key observations and business impact

Recruiters use a dashboard backed by an API. Background jobs import candidate records and build a search index. A ranking run retrieves candidates, scores and reranks them, then returns a shortlist with explanations and a CSV export option. Protecting profiles and keeping ranking decisions traceable matter even when the application uses synthetic data.

## Priority decisions and recommended actions

Confirm the permitted data sources, who may access or export a shortlist, how long profiles and derived data should remain available, and who reviews ranking decisions. Agree on the dataset and model version records needed to explain a result.

## Verification status and limitations

The [review](threat-model.md) is based on a pinned source revision. No live system, real candidate records or runtime controls were reviewed. Proposed controls and privacy expectations remain subject to author review.
