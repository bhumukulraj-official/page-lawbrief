# Architecture — LawBrief

Status: proposed minimal design for the ₹31,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side document generation.** Modules: identity/firm configuration → approved template version → guided interview/answer versions → draft renderer/checksum → lawyer comparison/review → private DOCX/PDF/manifest export → audit/error handling. Every mutation passes server-side validation and firm/role authorization. Rendering uses a maintained DOCX/PDF path with approved fonts.

Data flow: approved template + answer snapshot → immutable draft → checksum → lawyer review/approval → DOCX/PDF/manifest → private storage. A failed render/export leaves visible retryable state; no partial file is presented as valid. Any input change after approval invalidates it.

## Conceptual data model and access

- `TemplateVersion(id,businessId,version,jurisdiction,content,placeholderMap,approvedBy,approvedAt)` — Drafter read; Lawyer/template owner read/approve; Worker read.
- `Interview(id,businessId,templateId,status,currentAnswerVersion,createdBy)` — Drafter read/write; Lawyer read; Worker read.
- `AnswerVersion(id,interviewId,version,answersJson,createdBy,createdAt)` — Drafter create/read; Lawyer read; Worker read. Immutable once used by a draft.
- `Draft(id,interviewId,answerVersionId,templateVersionId,version,checksum,objectKey,status,disclaimer)` — Drafter read/create; Lawyer read/review; Worker create/render.
- `Review(id,draftId,reviewerId,decision,reason,draftChecksum,createdAt)` — Lawyer create/read; Drafter read; Worker read. Approval binds to checksum.
- `ExportManifest(id,draftId,reviewId,exportId,templateVersionId,answerVersionId,draftChecksum,reviewerId,docxKey,pdfKey,createdAt)` — Lawyer read/create; Drafter read metadata; Worker create after render. Export ID is idempotent.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Lawyer read; service append. Redact answers and file secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-firm or mismatched template/answer/draft relationships. Files are private and referenced by key. Exact indexes/retention are implemented after LB-01 to LB-05 close.

## State flow and invariants

`started → facts_complete → draft_generated → counsel_reviewed → exported`

- Required answers complete: `started → facts_complete`; answer edits return affected matters to `started`.
- Successful generation: `facts_complete → draft_generated`; failed generation leaves no valid draft and is retryable.
- Lawyer approval: `draft_generated → counsel_reviewed`; change request returns to the drafter and requires a new draft version.
- Successful DOCX/PDF/manifest export: `counsel_reviewed → exported`; failed export leaves `counsel_reviewed` and a retryable export.
- Any answer/template/draft change after approval invalidates it and requires regeneration/re-review; old exports remain immutable evidence.

Reject stale reviews, unapproved exports and actions that do not apply to the current state. Approval and export checks use the current checksum. Replaying an export ID cannot substitute different content.

## Security and privacy model

- Single-firm scope. Every template, interview, answer, draft, review and export query checks firm and role; no public routes.
- Use one maintained auth mechanism with secure sessions. Drafters cannot approve/export; only the assigned lawyer can; worker cannot approve or alter inputs.
- Store secrets server-side; files are private with authorized expiring downloads. Validate answer types/lengths, dates/amounts, placeholder names and rich text; parameterize database access.
- Escape answers before rendering and restrict template placeholders. Record audit entries for generation, review, export and denied attempts; redact answer content and tokens from logs.
- Use synthetic matters until the client approves production data, retention and backup. No external AI/document provider receives facts by default.

## Product-specific safety / design decisions

- Export contains only the approved template plus answers; no clauses are added.
- Output is marked legal draft, not legal advice; no enforceability or jurisdiction-complete claim.
- Approval binds to the exact draft checksum; any later input change invalidates it.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
