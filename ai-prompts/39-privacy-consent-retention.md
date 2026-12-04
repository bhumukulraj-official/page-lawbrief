# 39 — Privacy, retention and data inventory · LawBrief

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `24-feature-F5-export-manifest.md` and `35-background-work.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/operations/DEPLOYMENT.md` ("Backups, retention and recovery ownership"), `docs/handover/HANDOVER.md`, `docs/product/PILOT_SPEC.md` (LB-05, LB-07), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S1 Logging, §S5), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 result (`20-feature-F1-approved-template.md`) for style.
**Gate:** LB-05 (private retention), LB-07, and the SPEC-LOCK answers on data fiduciary, retention periods, erasure versus immutable exports, notice/consent for people named in drafts, and "no minors". No retention or deletion code until these are approved.
**Human inputs needed:** client counsel's decisions on retention, erasure and notice; the named retention owner.
**Produces:** a data inventory, an audited owner-run retention/deletion procedure, config for retention values, tests, and a notice hook only if the owner requests it. Touches `.env.example` (`DRAFT_RETENTION_DAYS`, `EXPORT_RETENTION_DAYS`).

## Role
You are a senior engineer adding the technical privacy hooks a legal-draft product needs, without making legal decisions.

## Context
- Matter content is personal and confidential: party names, addresses, contact details, dates, amounts in `AnswerVersion.answersJson`; rendered drafts; DOCX/PDF; manifests; audit entries (`docs/architecture/ARCHITECTURE.md`). No SMS/WhatsApp, email, payment or AI provider is used.
- The client lawyer/owner owns matter and document retention; the client technical contact owns backups (`docs/operations/DEPLOYMENT.md`). Retention and deletion "require written agreement". Baseline: seven daily encrypted backups.
- Tension to surface: exports "remain immutable evidence" (`ARCHITECTURE.md`) versus erasure on request (`02-STANDARDS.md §S3`). Counsel decides which wins and when; the build never decides.
- People named in drafts are third parties. Whether notice or consent applies is a counsel question. DPDP core obligations commence on 13 May 2027 per the reviewed sources.
- Security logs: keep one year where the rule applies, free of answer content. Audit entries must answer what, when, how many and which data for breach reporting (Rule 7).
- No minors' data unless the owner says otherwise (`§S3` children).
- Env names: `DRAFT_RETENTION_DAYS`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`.

## Task
Deliver, within the decisions approved in SPEC-LOCK: (1) existing `docs/` files are protected, so write the data inventory to `_state/DATA_INVENTORY.md` for `72` to publish in the handover pack (or to a new file the plan names): each field, purpose, store, who sees it, retention, and the processors (host, database, storage); (2) retention configuration read from env and validated; (3) an owner-run, audited procedure (script, not an endpoint) that lists records past retention and, only after an explicit confirm flag, deletes or anonymises exactly the approved scope, including stored files, writing an `AuditEntry` with counts and no content; (4) an owner-run access/export-of-record and correction procedure if counsel requires it; (5) the breach-readiness query: a documented query or script that answers which firm, which records and when, from audit entries; (6) a notice/consent hook only if the owner approved one, with no pre-ticked box, versioned notice and easy withdrawal.

## Process
1. **Explore (read-only):** read the docs, schema, and every place answers or files are stored or logged.
2. **Plan:** at most 6 bullets. Ask and stop if retention, erasure rule or notice approach is unapproved.
3. **Tests first:** failing integration tests on a disposable database: records inside retention are untouched; records past it are listed in dry run and untouched; with the confirm flag they are removed together with their files; the audit entry holds counts and IDs only; an unapproved scope is refused; a log scan finds no answer content (`LB-SEC-2`). Show they fail first.
4. **Implement:** smallest change that passes; scripts are one-off, not scheduled, unless the owner approves a schedule in SPEC-LOCK.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** confirm nothing deletes on its own and nothing touches immutable evidence outside the approved rule.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain scripts, explicit dry-run default, domain names.
- Standards: `§S3` (inventory, retention, erasure, breach readiness, no processing of minors), `§S1 Logging` (no personal data), `§S5` (admin tasks are scripts), `§S2` (never real data).
- Do not build: automatic deletion, a data-subject portal, cookie banners, analytics or tracking, a consent UI the owner did not request, legal text about compliance. Never write that the product "is compliant". Flag everything for counsel.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Never run deletion against any database that is not disposable.
- Do not change protected files unless *Produces* lists them.

## Acceptance (done means)
- [ ] Inventory lists every stored personal-data field, purpose, location, retention and processor
- [ ] Retention procedure defaults to dry run; confirmed run deletes only the approved scope and its files; audit entry has no content
- [ ] Breach-readiness query reproduces what, when, how many and which firm from audit entries
- [ ] Tests prove no answer content in logs or audit entries (`LB-SEC-2` log part)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S3 hooks, S1 logging
- [ ] Items for counsel listed; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered (`LB-SEC-2` partly), new dependencies, assumptions, open questions, items for the client's counsel, human review focus (the deletion script and its confirm flag). Propose `feat(privacy): add retention procedure and data inventory` and a PR description.

## Stop and ask if
- Retention periods, the erasure-versus-immutability rule or notice/consent are not approved.
- A matter might involve a minor.
- Any deletion would touch an export the owner treats as evidence without an approved rule.
