# ChangeFlow IAM governance review

ChangeFlow stores roles per project and allows a member to hold multiple roles. Source policy combines project membership, role, resource context and workflow state. This review uses [OWASP ASVS 5.0 authorization](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x17-V8-Authorization.md) and [NIST SP 800-53 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) account management (AC-2), separation of duties (AC-5) and least privilege (AC-6) as design references. It makes no compliance determination.

## Confirmed project roles

| Role | Documented responsibility and source policy |
|---|---|
| ADMIN | Manages project membership and force-releases locks. The policy helper includes ADMIN in several role checks. Action-specific assignment and conflict checks still apply where coded. |
| REQUESTER | Represents a change requester. The policy allows project members to create requests, with withdrawal scoped to the requester or an admin. |
| DEVELOPER | Evaluates requests and manages configuration items. Check-out requires ECO assignment. Check-in requires the current lock holder. |
| CCA | Change Control Authority. Decides on changes, issues ECOs and creates baselines, with ADMIN also permitted by those role checks. |
| REVIEWER | Reviews change versions. The rule rejects an actor included in the author set. |
| AUDITOR | Audits changes and baselines. The change audit rule rejects actors in the participation set passed by the service. Baseline audit has a distinct role rule. |

See the [schema](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/prisma/schema.prisma), [permission rules](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/core/permissions.ts) and [workflow service](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/services/change-control.ts). The [RBAC matrix](rbac-matrix.csv) captures expected route and state conditions. Enforcement is pending verification.

## Identity lifecycle and administrative governance

| Decision area | Source context | Proposed control and owner decision |
|---|---|---|
| Grant and modify | Member actions support add, role update and removal with activity recording. | Approve role grants at project scope, require a recorded reason, and review privilege combinations before assignment. |
| Remove access | Project actions load membership context. | Define when removal or role changes take effect across routes and existing sessions. Verify denial and absence of subsequent project mutations with synthetic fixtures. |
| Review access | Role membership is persisted per project. | Assign an access-review owner, choose the review cadence and establish a documented way to remove stale and conflicting access. |
| Separate duties | Source explicitly checks self-review and self-audit for change requests. CCA decisions and baseline audits have different checks. | Decide whether to forbid self-approval, how to handle overlapping roles, and when different reviewers, implementers and auditors are needed. |
| Govern overrides | ADMIN has a force-release capability. | Define who authorizes overrides, require a reason, and correlate the event to the original lock, actor and resulting state. |
| Govern version promotion | Draft edits and formal change transitions have distinct rules. | Bind approval and audit evidence to the reviewed artifact version. Require normal authorization before publication and separate it from suggested edits. |
| Retain evidence | Activity and decision records support traceability. AI records have distinct input/output and acceptance metadata. | Agree on event fields, retention, access and redaction. Keep project artifacts and prompt content out of routine audit extracts. |

Change management integrity depends on more than the presence of an approver role. Authority must apply to the specific project, item, version and lifecycle transition. Independence must be evaluated against who authored or implemented that change. Administrative recovery needs a traceable outcome so later reviewers can distinguish a governed override from ordinary workflow behavior.

Relevant source anchors: [membership actions](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/members.ts), [project action wrapper](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/_action.ts), [activity records](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/activity.ts), and [AI acceptance trace](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/app/api/ai/accept/route.ts). The [verification plan](control-verification.md) specifies proposed checks. Ownership, review cadence, data retention and exception handling remain pending author decisions.
