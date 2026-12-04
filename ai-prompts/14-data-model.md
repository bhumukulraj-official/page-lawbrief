# 14 — Data model · LawBrief

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `13-ci-guardrails.md`; the disposable test database works
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model and access", "State flow and invariants"), `docs/architecture/ADR.md` (ADR-002, ADR-004), `docs/product/PILOT_SPEC.md` §2, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** LB-01 (template content/placeholder map), LB-02 (answer shape), LB-03 (reviewer assignment), LB-04 (invalidation), LB-05 (manifest fields, retention). `ARCHITECTURE.md` says exact schema and indexes follow LB-01…LB-05. Each must be closed or carry an approved assumption in `_state/SPEC-LOCK.md`.
**Human inputs needed:** approved gap defaults from SPEC-LOCK (export ID source, one export per approved draft, checksum scope).
**Produces:** schema, reversible migrations, DB constraints, indexes, synthetic seed data (one firm, one drafter, one lawyer, one synthetic template). New migration files are protected once applied; list them for human review.

## Role
You are a senior backend engineer modelling an immutable-version legal-draft workflow in PostgreSQL.

## Context
- Entities (`docs/architecture/ARCHITECTURE.md`): `TemplateVersion(id,businessId,version,jurisdiction,content,placeholderMap,approvedBy,approvedAt)`; `Interview(id,businessId,templateId,status,currentAnswerVersion,createdBy)`; `AnswerVersion(id,interviewId,version,answersJson,createdBy,createdAt)`; `Draft(id,interviewId,answerVersionId,templateVersionId,version,checksum,objectKey,status,disclaimer)`; `Review(id,draftId,reviewerId,decision,reason,draftChecksum,createdAt)`; `ExportManifest(id,draftId,reviewId,exportId,templateVersionId,answerVersionId,draftChecksum,reviewerId,docxKey,pdfKey,createdAt)`; `AuditEntry(actor,action,resource,timestamp,outcome)`. Plus users with a role (drafter, lawyer) and a business (firm).
- All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-firm or mismatched template/answer/draft relationships.
- Immutability (ADR-002): a template version is immutable once used; an answer version is immutable once used by a draft; drafts, reviews, exports and manifests are immutable. A change creates a new version.
- Interview status values: `started`, `facts_complete`, `draft_generated`, `counsel_reviewed`, `exported`. Draft status includes at least `failed` and the draft-level states needed for review and approval (confirm in SPEC-LOCK).
- Export ID is idempotent. Export record exists only after DOCX, PDF and manifest are complete; a failed export is a retryable record without files (F5).
- Timestamps UTC `timestamptz`. Public IDs opaque (`02-STANDARDS.md §S6`). Personal data in `answersJson` is sensitive: never seed real data.

## Task
Define the schema and migrations for the entities above. Enforce in the database: unique `(interviewId, version)` on answer versions; unique draft version per interview; composite foreign keys so a draft's answer version belongs to the same interview and its template version belongs to the same business; one decisive review per draft; unique `exportId`; at most one manifest per approved draft unless SPEC-LOCK says otherwise; check constraints on status and decision values; `businessId` on every row; immutable columns protected by triggers or by write paths that never update them (state which in the plan). Add indexes on every foreign key and on: review queue by business and status, drafts by interview, manifest by export ID. Write reversible migrations. Seed synthetic data only: one firm, one drafter, one lawyer, one approved synthetic template with its placeholder map. Keep domain logic out of the migration.

## Process
1. **Explore (read-only):** read the docs and the closest existing schema or conventions in the repo. Locate the ORM config.
2. **Plan:** at most 6 bullets (tables, constraints, immutability approach, index list, seed). Stop and ask if any gate is open.
3. **Tests first:** integration tests against the real test database proving each constraint rejects bad rows (cross-firm link, duplicate answer version, second decisive review, duplicate export ID, invalid status). Show they fail first.
4. **Implement** the schema and migrations. Run up and down.
5. **Verify:** format, lint, typecheck, constraint tests, migration up/down on a disposable database. Run `EXPLAIN` on the three hot lookups and record the plans.
6. **Self-review:** every column has a doc source. Remove anything the docs do not need.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic base tables, no soft-delete flags the docs do not ask for.
- Standards: `§S6` (DB enforces invariants, `timestamptz`, opaque IDs, index foreign keys), `§S1` (scope by `businessId`), `§S3` (no real personal data, minimal columns).
- Do not build: a template library, comment threads, multi-reviewer assignment, sharing-link tables, soft delete, user self-signup tables, payment or provider tables.
- Do not store provider payloads or real facts. Seed must be synthetic.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Applied migrations are never edited; add a new one.
- Retention columns or jobs: do not add until LB-05 retention is decided.

## Acceptance (done means)
- [ ] Every constraint in the Task is proven by a failing-then-passing test
- [ ] Migrations run up and down on a disposable database
- [ ] Seed creates one synthetic firm, drafter, lawyer and template; no real data
- [ ] `EXPLAIN` evidence recorded for the three hot lookups
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S6 constraints, S1 scoping column present on every table
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered (supports `LB-STATE-1`, `LB-SEC-1`), new dependencies, assumptions, open questions, human review focus (migrations, immutability mechanism). Propose `feat(db): add template, interview, draft, review and export schema` and a PR description.

## Stop and ask if
- Any of LB-01…LB-05 has no closed answer or approved assumption.
- The docs and SPEC-LOCK disagree on draft status values or who may re-export.
- A needed column would store more personal data than the question schema (LB-02) requires.
