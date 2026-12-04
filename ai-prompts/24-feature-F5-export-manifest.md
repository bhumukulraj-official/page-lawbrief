# 24 — F5 Export DOCX/PDF with manifest · LawBrief

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4-review-comparison-approval.md` (merged and green); `33` and `35` exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F5, state rules), `docs/architecture/ARCHITECTURE.md` (ExportManifest, invariants), `docs/architecture/ADR.md` (ADR-003, ADR-004), `docs/engineering/TESTING_STRATEGY.md` (LB-F5-P/F, LB-STATE-3, LB-STATE-4), `docs/operations/DEPLOYMENT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S5, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 result (`20-feature-F1-approved-template.md`) for style; `23` for `isApprovalValid` and the review transaction.
**Gate:** LB-03 (only the assigned lawyer exports), LB-05 (fidelity, fonts, file naming, manifest fields, retention, re-export rule), LB-07 (disclaimer wording in the files). Closed or approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the approved fidelity fixture and manifest field list; the re-export rule.
**Produces:** export service, manifest builder, export screen and downloads, tests.

## Role
You are a senior full-stack engineer on LawBrief building export that can only ship exactly what the lawyer approved.

## Context
- F5: actor lawyer/reviewer. Input: an approved draft version and the export action. Output: editable DOCX, PDF and an `ExportManifest` with draft checksum, template version, answer snapshot/version, reviewer, timestamp and export ID.
- Validation: approval and checksum must match the current draft; DOCX/PDF rendering must complete; files are private and authorised.
- Empty state: no approved draft means export is unavailable. Error state: a render or storage failure leaves the draft approved but the export `failed` and retryable; **retrying the same export ID does not create a different manifest**.
- Permission failure: drafter, worker, anonymous and cross-firm export is denied; an unapproved or stale draft cannot be exported.
- `ExportManifest(id,draftId,reviewId,exportId,templateVersionId,answerVersionId,draftChecksum,reviewerId,docxKey,pdfKey,createdAt)`; Lawyer read/create, Drafter reads metadata only, Worker creates after render. Export ID is idempotent. An export record exists only after both formats and the manifest are complete (ADR-004).
- State: `counsel_reviewed → exported` on success; a failed export leaves `counsel_reviewed`. Old exports are immutable evidence after any later change.
- Approval and export check the current checksum in the same transaction/authorisation path (ADR-003).
- Downloads use the expiring authorised tokens from `33`. Manifests exclude secrets and unneeded answer content (`LB-SEC-2`).
- Cases: `LB-F5-P`, `LB-F5-F`, `LB-STATE-3`, `LB-STATE-4`.

## Task
Build: (1) `startExport(user, draftId)` that, in one transaction, checks role, assignment, firm, that `isApprovalValid` is true for the current draft and checksum, and that no conflicting export exists; creates the export record with a server-generated export ID persisted **before** rendering; (2) an export job (via `35`) that renders DOCX and PDF from the approved draft's stored `DraftDocument`, builds the manifest from stored facts only, stores all three privately, and marks the export complete in one step, setting the interview to `exported`; any failure leaves the export `failed`, the draft `counsel_reviewed` and no published file; (3) replay of an export ID returns the same manifest and file keys and never re-renders different content; the manifest timestamp is fixed when the export record is created; (4) the export screen: unavailable state, in-progress status via polling, failed with retry, ready with expiring download links for DOCX, PDF and manifest; (5) audit entries for start, success, failure and denied attempts.

## Process
1. **Explore (read-only):** read the docs, `23`, `33`, `35` code.
2. **Plan:** at most 6 bullets. Ask and stop if LB-05 (re-export rule, manifest fields) or LB-03 is open.
3. **Tests first:** failing tests named by case ID. Integration: assigned lawyer exports an approved draft, files and manifest tie to export ID, checksum, versions, reviewer and timestamp, files private (`LB-F5-P`); drafter, worker, anonymous and cross-firm denied; unapproved, rejected and stale (answer edited after approval) drafts denied (`LB-F5-F`); injected renderer and storage failures leave a retryable failed export, no files, draft still `counsel_reviewed` (`LB-F5-F`); replay of the same export ID returns the identical manifest (`LB-STATE-4`); after a new draft the old export is unchanged (`LB-STATE-4`); DOCX and PDF extracted text equal the approved draft text (`LB-STATE-3`). Show they fail first.
4. **Implement:** smallest change that passes. Manifest builder is a pure function.
5. **Verify:** format, lint, typecheck, tests, audit. Record the fidelity result as `NOT RUN` until the client reviewer checks the fixture.
6. **Self-review the diff:** confirm no code path reads browser-supplied content into a file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1/F3/F4, domain names (`exportId`, `docxKey`, `pdfKey`), comments for rules only.
- Standards: `§S1 Access control` and `Business logic` (same-transaction approval check), `§S1 File handling` (private, expiring, opaque keys), `§S5` (timeouts, no false success), `§S6` (idempotent export ID, 409 on state change), `§S1 Logging` (no answers in logs or manifests beyond the approved fields).
- Do not build: sharing links, email delivery, eSign or execution, extra formats, bulk export, export of unapproved drafts "for preview" (a preview is out of scope), re-export with a new ID unless SPEC-LOCK approves it.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Synthetic matters only.
- Do not change protected files unless *Produces* lists them.

## Acceptance (done means)
- [ ] `LB-F5-P`: assigned lawyer exports DOCX, PDF and manifest with all listed fields; files private
- [ ] `LB-F5-F`: unapproved, rejected, stale and cross-firm exports denied; render or storage failure leaves a retryable failed export and no false file
- [ ] `LB-STATE-3` text match proven; fidelity against the client fixture recorded as `NOT RUN` pending the reviewer
- [ ] `LB-STATE-4`: same export ID cannot substitute different content; old exports immutable
- [ ] Tests at integration level; format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 denial and token tests, S5 failure behaviour
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus (the start-export transaction, manifest builder, token use, tests). Propose `feat(export): export approved drafts as docx, pdf and manifest` and a PR description.

## Stop and ask if
- LB-03, LB-05 or LB-07 is open, or the re-export rule is undefined.
- Making DOCX and PDF match the approved draft would require changing its text.
- Any path would export from a draft whose approval is not currently valid.
