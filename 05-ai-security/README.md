# AI security

## AI Goat training

[AI Goat v2.0](aigoat/README.md) is the primary practical training platform for LLM application, RAG, agentic AI and MCP security. Start with the [roadmap](learning-roadmap.md), [catalog tracker](aigoat/lab-tracker.csv), and [Kali setup guide](aigoat/setup-guide.md). Record personal observations and defensive outcomes in the [assessment summary](evidence/assessment-summary.md) and [lessons learned](lessons-learned.md).

The mapping tables reproduce category IDs assigned in the pinned catalog. They describe training scope. For protocol design, consult the MCP Security Best Practices guidance alongside the OWASP risk categories.

- [LLM Applications mapping](frameworks/owasp-llm-mapping.csv) · [OWASP LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
- [Agentic Applications mapping](frameworks/agentic-ai-mapping.csv) · [OWASP Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [MCP mapping](frameworks/mcp-security-mapping.csv) · [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) · [MCP Security Best Practices, revision 2025-11-25](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices)

## AgentBound review

Review agent identity, authorization and governance for [AgentBound](https://github.com/ampere207/AgentBound).

## Scope

Model Context Protocol permissions, least privilege, human approvals, enforcement boundaries, audit logging and automated policy verification.

## Planned tools and references

Policy as code as a candidate approach, [OWASP GenAI security guidance](https://genai.owasp.org/) and [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework).

## Planned deliverables

A boundary diagram, permission matrix, governance decisions and policy verification record.

## Evidence requirements

Link policy and test revisions. Record expected approvals and permissions, observed decisions, and audit evidence.

Templates are available for [authorization-matrix.csv](../templates/authorization-matrix.csv), [control-verification.md](../templates/control-verification.md).

## Progress

**Planned.** The AI Goat catalog and templates are ready. Lab setup, training, and first-party policy verification are pending.
