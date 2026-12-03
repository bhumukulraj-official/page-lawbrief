# Deployment, integrations and operations — LawBrief

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private document storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side document generation, maintained DOCX/PDF rendering and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database, private draft/export storage and the approved fonts for DOCX/PDF fidelity.
- Client lawyer/template owner supplies approved template content/placeholders/jurisdiction/version (LB-01), question schema/required/conditional fields/date/amount formats/empty behavior (LB-02), drafter versus lawyer/reviewer permissions and named reviewer (LB-03), comparison/change-request/approval invalidation (LB-04), DOCX/PDF fidelity/fonts/file naming/manifest/retention (LB-05), jurisdiction/disclaimer wording and acceptance signatory.
- No eSign, additional template, external legal-research or document-service account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify the approved template/placeholder mapping, required facts, immutable draft checksum, comparison/change request, approval invalidation and DOCX/PDF/manifest output with synthetic matters. Confirm a rejected/stale/unapproved draft cannot be exported and no clause is added. Any future eSign, extra templates or external legal service needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production firms, databases, template versions and document prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and drafter/lawyer sessions.
- `TEMPLATE_VERSION`, `TEMPLATE_CONTENT_KEY`, `QUESTION_SCHEMA_VERSION`, `JURISDICTION_LABEL` — approved template/interview configuration.
- `DRAFT_RETENTION_DAYS`, `APPROVAL_INVALIDATION_RULE`, `COMPARISON_MODE` — version/review behavior.
- `DOCX_FONT_SET`, `PDF_FONT_SET`, `EXPORT_FILE_NAMING`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS` — private rendering/export.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit real client facts, legal drafts, reviewer credentials or session secrets. Use synthetic matters until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, DOCX/PDF libraries and approved fonts in the lockfile/image. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private document storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F5 smoke and failure cases: missing required facts, unapproved template/placeholder, rejected review, stale version and unauthorized/failed export.
4. Verify draft content uses only approved template/answers, comparison and approval bind to the exact checksum, later changes invalidate approval, and DOCX/PDF/manifest match. Replay the same export ID and confirm no different manifest; confirm unapproved/stale export is denied.
5. Deploy production only after client approval. Record version, migration, template/question/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client lawyer/owner owns matter/document retention and the client technical contact owns database/document backups. Proposed baseline until LB-05/LB-07 close: daily encrypted PostgreSQL and private-document backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Template/answer/draft/review/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe generation/render failures, review conflicts, unauthorized export attempts, storage growth, database health and backup age. Alert through one client-approved channel without client facts/draft contents or secrets. No external per-document provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect draft/template/export:** stop generation/export, preserve template/answer/draft/checksum evidence, obtain lawyer correction and identify affected drafts; never silently alter an approved draft.
- **Client/matter exposure:** revoke affected sessions/document access, stop public sharing, preserve sanitized evidence and notify the lawyer/owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Storage/database outage:** keep drafts unapproved/unexported, preserve retryable state and reconcile export IDs/manifests after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
