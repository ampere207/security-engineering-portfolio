# Aegis assessment scope

The assessment uses the [pinned GitHub revision](../evidence/source-revisions.md). Reviewed surfaces include GitHub OAuth and session handling, the repository ownership dependency and analysis WebSocket, GitHub token persistence, repository import and Git workspace operations, analysis job submission, and the optional model context path. The published GitHub revision differed from the local checkout.

Aegis uses GitHub identity and repository access to import source material for analysis. It persists repository and analysis state and gives worker code access to source and results. Source review shows that optional PR analysis can build a bounded context containing diff excerpts. The owner must approve which repository material can cross that boundary.

This review includes 25 applicable ASVS requirements. The [supplementary CIS mapping](cis-controls-mapping.csv) also covers dependency inventory, hardening, and data governance. Full federation, standalone WebSocket protocol requirements, exhaustive cryptographic and dependency review, live GitHub OAuth, production data isolation, and provider retention are outside verified coverage. The application source and deployment were left unchanged.
