# 23 — F4 Lawyer review, comparison and approval · LawBrief

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3-draft-generation.md` (merged and green)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F4, state rules), `docs/product/SCOPE.md` ("Go / no-go conditions"), `docs/architecture/ARCHITECTURE.md` (Review, "State flow and invariants"), `docs/architecture/ADR.md` (ADR-002, ADR-003), `docs/engineering/TESTING_STRATEGY.md` (LB-F4-P/F, LB-STATE-1, LB-STATE-2), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S4, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 result (`20-feature-F1-approved-template.md`) for style; `22` for the draft and checksum modules.
**Gate:** LB-03 (named reviewer, assignment), LB-04 (comparison display, change-request semantics, approval invalidation, state a change request returns to). Closed or approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the named reviewer (synthetic account in dev), agreed comparison format, two synthetic matters that differ by one answer.
**Produces:** comparison module, review service, review queue and review screen, approval-validity logic, tests.

## Role
You are a senior full-stack engineer on LawBrief building lawyer review where approval is bound to the exact draft checksum.

## Context
- F4: actor lawyer/reviewer. Input: an exact draft version, optional comparison against a prior version, approve or request changes with comments. Output: a `Review` record; draft status `counsel_reviewed` only on approval; a change request returns the draft to the drafter.
- Validation: the reviewed version must be current and unapproved; comparison shows answer and template changes; approval is bound to the checksum of the rendered draft.
- Empty state: no draft awaiting review shows an empty queue. Error state: a stale draft, changed answers or a changed template invalidates the review and requires regeneration and re-review.
- Permission failure: drafter and worker cannot approve; a lawyer cannot review another firm's draft; only the assigned lawyer reviews (ADR-003).
- `Review(id,draftId,reviewerId,decision,reason,draftChecksum,createdAt)`; Lawyer create/read, Drafter read, Worker read. One decisive review per draft (DB constraint from `14`).
- State: `draft_generated → counsel_reviewed` on approval. Any answer, template or draft change after approval invalidates the approval; old exports remain immutable (`PILOT_SPEC.md`).
- A rejected or change-requested draft cannot be exported (`LB-F4-F`). Concurrent review is rejected (`LB-F4-F`).
- Cases: `LB-F4-P`, `LB-F4-F`, `LB-STATE-1`, `LB-STATE-2`.

## Task
Build: (1) a pure `compareDrafts(draftA, draftB)` returning changed answers (by question), template-version change and rendered-text differences as plain data, with text markers for added/removed so the screen never relies on colour alone; (2) `reviewDraft(user, draftId, decision, reason, expectedChecksum)` that, in one transaction, checks role, assignment, firm, that the draft is current, in `draft_generated`, not already decided, and that `expectedChecksum` equals the stored checksum; writes the `Review`; sets `counsel_reviewed` on approval, or returns the draft to the drafter on change request per SPEC-LOCK; (3) a pure `isApprovalValid(review, draft, interview)` used everywhere approval is read: true only if the checksum matches and no newer answer version, template version or draft exists (derive validity; do not edit a `Review` row); (4) a queue screen with the empty state, a review screen with comparison, approve and request-changes forms requiring a reason for change requests; (5) audit entries for each decision and for each denied attempt, with no answer content.

## Process
1. **Explore (read-only):** read the docs, `22` code and the permission table from `15`.
2. **Plan:** at most 6 bullets. Ask and stop if LB-03 or LB-04 is open, or the change-request return state is undefined.
3. **Tests first:** failing tests named by case ID. Unit: comparison identifies a single changed answer and a changed template version (`LB-STATE-2`); `isApprovalValid` for each invalidating change; every legal and illegal transition (`LB-STATE-1`), with a property-based test over transition sequences if the stack supports it. Integration: approval records reviewer and checksum (`LB-F4-P`); change request returns the draft and requires a new version (`LB-F4-F`); stale checksum, changed answers, changed template rejected; two simultaneous decisions: one wins, other gets 409 (`LB-F4-F`); drafter and worker approval denied; other firm denied; non-assigned lawyer denied; editing an answer after approval invalidates it and the first approval stays as history (`LB-STATE-2`). Show they fail first.
4. **Implement:** smallest change that passes. All checks in the server transaction; the UI only mirrors them.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** confirm approval can never be set by anything except `reviewDraft`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1/F3, comments only for rules (`// LB-F4: approval binds to checksum`), no state-machine library unless the plan names it.
- Standards: `§S1 Access control` and `Business logic` (server-side, same-transaction checks), `§S6` (409 stale or decided, one decisive review enforced by DB), `§S4` (comparison readable without colour, errors in text, live-region status, keyboard use, 320 px), `§S1 Logging` (denials audited).
- Do not build: multiple reviewers, comment threads, client collaboration, in-app editing of draft text, auto-approval, sharing links, a rules engine.
- No new dependency unless the plan names it (a text diff library needs verification: `02-STANDARDS.md §S2`). Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Synthetic matters only.
- Do not change protected files unless *Produces* lists them.

## Acceptance (done means)
- [ ] `LB-F4-P`: the assigned lawyer compares versions, requests changes or approves the exact current checksum; reviewer and checksum recorded
- [ ] `LB-F4-F`: drafter/worker approval, stale draft, changed answers or template, and concurrent review are rejected and need re-review; a rejected draft is not exportable
- [ ] `LB-STATE-1` transitions F3→F4 covered; `LB-STATE-2` comparison and invalidation proven
- [ ] Tests at unit and integration levels; format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 denial matrix, S4 comparison without colour-only cues (axe run queued for `56`)
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus (the review transaction, `isApprovalValid`, permission checks, tests). Propose `feat(review): add lawyer comparison and checksum-bound approval` and a PR description.

## Stop and ask if
- LB-03 or LB-04 is open, or the "assigned lawyer" rule is undefined.
- The docs' "rejected" and "request changes" turn out to need different outcomes.
- Any path would approve without a matching checksum, or allow a second lawyer to approve.
