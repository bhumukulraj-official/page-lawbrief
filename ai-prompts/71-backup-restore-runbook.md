# 71 — Backup, restore drill and incident runbook · LawBrief

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` ("Backups, retention and recovery ownership", "Monitoring and cost control", "Minimal incident runbook"), `docs/engineering/TESTING_STRATEGY.md` ("Security and operational checks"), `docs/product/SCOPE.md` (M3), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S5), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/STAGING_EVIDENCE.md`
**Anchor:** none
**Gate:** LB-05 (retention and backup scope) and LB-07 (named signatory, contacts).
**Human inputs needed (human-only):** the client technical contact who owns database and document backups; the client lawyer/owner who owns matter retention; the incident notification channel; counsel's review of breach-notification steps.
**Produces:** a new runbook file (for example `docs/operations/RUNBOOK.md`; existing docs are not edited), backup and restore scripts, `_state/RESTORE_EVIDENCE.md`. Scripts are admin one-offs, not endpoints.

## Role
You are an operations engineer proving LawBrief's data can be restored and giving the client a usable incident runbook.

## Context
- Proposed baseline (`docs/operations/DEPLOYMENT.md`): daily encrypted PostgreSQL and private-document backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Recovery point/time and acceptable data loss are not sold as an SLA.
- Owners: the client lawyer/owner owns matter and document retention; the client technical contact owns database and document backups. Retention and deletion need written agreement.
- Incident cases in the docs: incorrect draft/template/export (stop generation/export, preserve template/answer/draft/checksum evidence, obtain lawyer correction, identify affected drafts, never silently alter an approved draft); client/matter exposure (revoke sessions and document access, stop sharing, preserve sanitised evidence, notify lawyer/owner); bad deploy/migration (stop writes, compare version/migration, roll back only if schema-compatible, else forward-fix or restore); storage/database outage (keep drafts unapproved/unexported, preserve retryable state, reconcile export IDs and manifests).
- `LB-SEC-4`: backup restore and one representative interview/draft/export verification are recorded before M3.
- `02-STANDARDS.md §S3`: breach readiness: inform each affected person and the Data Protection Board without delay, detailed report within 72 hours; audit logs answer what, when, how many, which data. Counsel confirms.
- Monitoring items named by the docs: render failures, review conflicts, unauthorised export attempts, storage growth, database health and backup age, alerting without client facts or secrets.

## Task
Write the runbook and the scripts: (1) backup procedure for PostgreSQL and the private document store, encryption, retention of seven dailies, credential separation; (2) restore procedure to an isolated environment; (3) a restore drill on staging with synthetic data: restore, then verify one interview, draft, review, manifest and export files (checksums equal the manifest and the approved draft) and record timings and result in `_state/RESTORE_EVIDENCE.md`; (4) incident steps for the four cases above, including the order of actions and who is told; (5) a draft breach-intimation section for counsel to approve, with the audit-log query from `39`; (6) monitoring and alert checklist with the client-chosen channel left blank for the human; (7) a list of contacts to be filled by the client.

## Process
1. **Explore (read-only):** read the docs, staging evidence, deployment config and `39` outputs.
2. **Plan:** at most 6 bullets. Stop and ask if backup ownership or the channel is missing.
3. **Tests first:** a script test that a backup file restores to an isolated database and row counts match; it must fail if the backup is truncated.
4. **Implement:** scripts and runbook. Run the drill on staging data only.
5. **Verify:** drill result with real timestamps and commands; export file checksums equal the manifest; a deliberately corrupted backup is detected.
6. **Self-review:** confirm no secret, no real data, no production access.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short numbered steps, copy-paste commands from real scripts.
- Standards: `§S5` (backups drilled and recorded, admin tasks as scripts), `§S3` (breach readiness, security logs without personal data), `§S1 Secrets`.
- **Human-only:** production backups, credentials, notifying individuals or the Data Protection Board, deciding retention, deciding whether an incident is a breach.
- Do not build: automated incident paging, external monitoring vendors, disaster-recovery SLAs, anything that restores over production.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Never run restore against a non-disposable database.
- Do not claim the runbook satisfies any law. Mark the breach section "for counsel review".

## Acceptance (done means)
- [ ] Backup and restore scripts work on staging synthetic data
- [ ] Drill recorded: commands, timings, verification of interview, draft, review, manifest and export checksums — `LB-SEC-4` (restore part)
- [ ] Truncated or corrupted backup is detected
- [ ] Runbook covers the four incident cases and monitoring items from the docs
- [ ] Breach section present, marked for counsel review
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` and `_state/TEST_EVIDENCE.md` updated

## Failure budget
If the same step still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop or fake a drill result.

## Output contract
Verification report: files changed, commands and results with timings, case IDs covered, new dependencies, assumptions, open questions, items for counsel, human review focus (restore script, encryption and credential separation). Propose `docs: add backup, restore and incident runbook`.

## Stop and ask if
- Backup ownership, retention or the alert channel is undecided.
- Restore would need production access or real data.
- Restored export files do not match their manifest (report as a data-integrity defect).
