# Architecture Decision Records — LawBrief

These records cover the ₹31,000 bounded pilot for one firm and one client-approved agreement template.

## ADR-001 — Next.js full-stack application with server-side document generation

- **Status:** Accepted
- **Context:** The pilot needs a guided interview, versioned draft review and controlled DOCX/PDF export. It does not need a public legal portal or a separate document microservice.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained DOCX/PDF generation path. Generate files from the approved template and a stored answer snapshot; never let browser content or a model add clauses. Run rendering in a bounded server job/route with explicit status.
- **Consequences:** One deployment keeps the pilot bounded. The client must approve runtime/font support and export fidelity. More templates, eSign, clause libraries or AI drafting require a new ADR and scope/price review.

## ADR-002 — Immutable template, answer and draft versions

- **Status:** Accepted
- **Context:** Legal review must bind to the exact document that was approved. Silent answer, template or draft changes would invalidate the review and export evidence.
- **Decision:** Store `TemplateVersion`, `Interview`/`AnswerVersion`, `Draft`, `Review`, `ExportManifest` and `AuditEntry` in PostgreSQL. A draft stores an immutable answer snapshot, template version and rendered checksum. Approval binds to that checksum; any change creates a new draft version and invalidates the prior approval. Exported files and manifests are immutable.
- **Consequences:** Review and export can be reproduced and compared. Storage grows with bounded versions; the client must approve retention. Exact schema, indexes and file retention are set after LB-01 to LB-05 close.

## ADR-003 — Drafter and lawyer authorization with export gated by approval

- **Status:** Accepted
- **Context:** The person supplying facts and the lawyer approving legal output have different authority. The worker must never approve its own render.
- **Decision:** Use one maintained authentication mechanism with secure sessions and firm-scoped authorization. Drafters may enter facts/generate drafts/request review; only the assigned lawyer may approve/reject and export. Worker may render only. Export checks the current approval and checksum in the same transaction/authorization path; anonymous and cross-firm access is denied.
- **Consequences:** No public signup or client self-service portal is built. The client must name the reviewer and own offboarding. Multi-lawyer assignment, client collaboration or eSign needs a new ADR and price.

## ADR-004 — Private object storage and deterministic export manifest

- **Status:** Accepted
- **Context:** DOCX/PDF drafts and manifests contain confidential facts and must be retrievable only by authorized firm users. A failed render must not leave a false export.
- **Decision:** Store rendered DOCX/PDF and manifests in private object storage (or a private database-backed equivalent) referenced by key, with authorized expiring downloads. Create an export record only after both formats and the manifest are complete. The manifest includes export ID, draft checksum, template version, answer version, reviewer and timestamp. Retrying the same export ID is idempotent and cannot substitute different content.
- **Consequences:** The client must supply/approve private storage, backup and retention. Export fidelity depends on the approved runtime/fonts and must be verified at M2. A public sharing link, eSign provider or external document service is a later-phase decision.
