# 22 — F3 Generate a versioned draft and warn on empty fields · LawBrief

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2-guided-facts.md` (merged and green); `33` and `35` exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F3, state rules), `docs/architecture/ARCHITECTURE.md` (Draft, invariants), `docs/architecture/ADR.md` (ADR-001, ADR-002), `docs/engineering/TESTING_STRATEGY.md` (LB-F3-P/F), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S6, §S7), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 result (`20-feature-F1-approved-template.md`) for module and test style; `21` for the service/route shape.
**Gate:** LB-01 (template content and placeholders), LB-02 (empty-field behaviour: block, or explicit marker), LB-07 (disclaimer wording). Checksum scope and draft status values from SPEC-LOCK. Closed or approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** approved synthetic template and answer sets, expected rendered text for at least two matters agreed with the client lawyer.
**Produces:** draft builder, checksum, generate service, draft list/detail screen, tests.

## Role
You are a senior full-stack engineer on LawBrief building deterministic, checksummed draft generation that adds nothing to the approved template.

## Context
- F3: the drafter requests, the worker renders. Input: interview answers and the active approved template version. Output: an immutable `Draft` version with rendered text/object key, answer snapshot, template version and a warning list.
- Validation: required-answer check; placeholder allow-list; **no added clauses**; output labelled "legal draft — not legal advice" (final wording LB-07).
- Empty state: no answers or no template produces no draft and a clear blocker. Error state: a render failure leaves the interview intact and the draft `failed`/retryable; no partial file is presented as valid. Permission failure: worker cannot change answers/template; anonymous and cross-firm denied.
- `Draft(id,interviewId,answerVersionId,templateVersionId,version,checksum,objectKey,status,disclaimer)`.
- State: `facts_complete → draft_generated` on success; a failed generation leaves no valid draft and stays retryable.
- Approval binds to this checksum (ADR-002); it must be stable for identical inputs and change for any change in template version, answer version or rendered content.
- Answers are escaped before rendering and placeholder names come from the template's allow-list (`ARCHITECTURE.md` security model). Audit entries for generation never hold answer content.
- Cases: `LB-F3-P`, `LB-F3-F`, `LB-SEC-3` (no unapproved clauses in output).

## Task
Build: (1) a pure `buildDraftDocument(template, answers, disclaimer, emptyFieldRule)` producing the `DraftDocument` from `33`: only approved template text, escaped answers and the disclaimer; unknown placeholders cause an error, never a guess; empty required answers either block or insert the explicit marker per LB-02 and always return warnings; (2) `computeChecksum(draftDocument, templateVersionId, answerVersionId)` with the algorithm recorded in SPEC-LOCK (default SHA-256 over canonical content); (3) `generateDraft(interviewId)` that checks role, firm, state `facts_complete` and the active template, creates a new draft version through the job runner from `35` under the worker identity, stores the rendered text privately, records the checksum and status `failed` on error with no partial file, and moves the interview to `draft_generated` only on success; (4) the draft detail screen showing version, warnings, disclaimer and failure/retry state; (5) audit entries.

## Process
1. **Explore (read-only):** read the docs, F1/F2 code and `33`/`35`. Note which gates are closed.
2. **Plan:** at most 6 bullets. Ask and stop if LB-01, LB-02 or LB-07 is open, or if the empty-field rule is undefined.
3. **Tests first:** failing tests named by case ID. Unit: output equals template text with escaped answers and the disclaimer and nothing else (`LB-F3-P`, `LB-SEC-3`); `<script>` and placeholder-like text in answers stay inert; unknown placeholder errors; checksum identical for identical input, different for each changed input (and a property test over random answers); empty required answers per rule with warnings (`LB-F3-F`). Integration: success creates version N+1 and `draft_generated`; render failure injected → status `failed`, interview unchanged, no stored file (`LB-F3-F`); worker cannot edit answers or template; cross-firm and anonymous denied; a second generate creates a new version without altering the first (ADR-002). Show they fail first.
4. **Implement:** smallest change that passes; builder and checksum stay plain functions.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** confirm nothing outside the approved template text can reach the output.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1/F2, no template engine with logic, no helper named `utils`.
- Standards: `§S1 Input and injection` (escape for the output context, allow-listed placeholders), `§S1 Business logic` (state check in server), `§S6` (409 when state or version is stale, immutable versions), `§S7` (deterministic clock/IDs, property test), `§S1 Logging` (no answers in logs or errors).
- Do not build: clause suggestions, boilerplate paragraphs, summarisation, an LLM call, a second template, rich-text editing, drafter-editable draft text.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. Synthetic matters only.
- Do not change protected files unless *Produces* lists them.

## Acceptance (done means)
- [ ] `LB-F3-P`: draft contains only approved template text plus escaped answers, the template and answer versions, checksum and disclaimer
- [ ] `LB-F3-F`: empty required facts follow the approved rule with warnings; render failure leaves no valid draft and no partial file; worker cannot alter answers/template
- [ ] `LB-SEC-3` output part: injected text never adds a clause
- [ ] Checksum determinism and sensitivity proven at unit level
- [ ] Tests at unit and integration levels; format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S1 denial tests, S6 immutability test
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (checksum algorithm and scope), (6) open questions, (7) human review focus (builder, escaping, checksum, state guard). Propose `feat(draft): generate checksummed draft versions` and a PR description.

## Stop and ask if
- LB-01, LB-02 or LB-07 is open, or the checksum scope is unapproved.
- The template needs conditional text or logic not covered by LB-01/LB-02.
- Any change would let browser-supplied text reach the draft without going through answers.
