# 21 — F2 Collect required facts through guided questions · LawBrief

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1-approved-template.md` (merged and green)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F2, state rules), `docs/architecture/ARCHITECTURE.md` (Interview, AnswerVersion), `docs/architecture/ADR.md` (ADR-002), `docs/engineering/TESTING_STRATEGY.md` (LB-F2-P/F, LB-SEC-3), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 Input, §S4, §S6), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** the F1 result (`20-feature-F1-approved-template.md`): imitate its module split, route shape and test naming.
**Gate:** LB-02 (question schema, required/conditional fields, date and amount formats, empty-field behaviour). LB-03 for who may edit (lawyer read-only by default). Closed or approved in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the approved question schema (synthetic until supplied), sample valid and invalid answer sets agreed with the client lawyer.
**Produces:** answer validation module, interview and answer-version services, interview screens, tests.

## Role
You are a senior full-stack engineer on LawBrief building guided fact collection with immutable answer versions.

## Context
- F2: actor drafter. Input: answers to the approved question schema (parties, dates, amounts, other template fields). Output: a saved `Interview` with answer versions and completion status.
- Validation: required fields, types, length limits, date/amount formats, conditional questions; answers are escaped before rendering.
- Empty state: a new interview shows no answers and cannot generate a complete draft. Error state: invalid or missing required answers preserve entered values and identify exact fields; **no silent placeholder is invented**.
- Permission failure: only the assigned drafter (and the lawyer read-only) can read; cross-firm access denied.
- State: `started → facts_complete` when required answers are complete. An answer edit returns the interview to `started` for affected drafts (`PILOT_SPEC.md` "State and action rules").
- `AnswerVersion(id,interviewId,version,answersJson,createdBy,createdAt)` is immutable once used by a draft. Editing answers creates a new version; concurrent edits use a version guard (409).
- `Interview(id,businessId,templateId,status,currentAnswerVersion,createdBy)`. Answers are personal data of third parties: never log them (`02-STANDARDS.md §S3`).
- Cases: `LB-F2-P`, `LB-F2-F`, input-limit part of `LB-SEC-3`.

## Task
Build: (1) a pure `validateAnswers(questionSchema, answers)` returning field-level errors (required, type, length, date and amount format, conditional visibility, HTML/script rejection or neutralisation per SPEC-LOCK, unknown keys rejected); (2) `startInterview(user)` that uses `getActiveTemplate` and fails with the F1 blocker; (3) `saveAnswers(interviewId, expectedVersion, answers)` that writes a new `AnswerVersion` in a transaction, updates `currentAnswerVersion`, sets `facts_complete` only when required answers are complete and returns to `started` otherwise, and returns 409 on a stale version; (4) the interview screen driven by the question schema with preserved input, field-level errors tied to inputs, labelled fields and mobile layout; (5) read access for the lawyer (read-only) and denial for cross-firm and anonymous users; (6) audit entries for answer saves with no answer content.

## Process
1. **Explore (read-only):** read the docs, F1 code and the schema loader. Find the closest existing form.
2. **Plan:** at most 6 bullets. If LB-02 is open or the conditional-question syntax is undefined, ask and stop.
3. **Tests first:** failing tests named by case ID. Unit: required, type, length, date, amount, conditional, script/HTML, unknown key (`LB-F2-F`, `LB-SEC-3`), valid set (`LB-F2-P`). Integration: version created and `facts_complete` set (`LB-F2-P`), invalid input preserved with field errors (`LB-F2-F`), stale version returns 409, an edit returns to `started` and never mutates an older version, cross-firm read and edit denied, lawyer cannot edit, drafter edit allowed. Show they fail for the right reason.
4. **Implement:** smallest change that passes. Validation stays in the plain module; the route only authenticates, authorises, calls and maps errors.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unused options. List files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1, schema-driven validation not hard-coded fields, short error messages in the F1 wording.
- Standards: `§S1 Input and injection` (allow-list schema, length caps, escape for output context), `§S1 Access control` (firm scope, drafter/lawyer matrix), `§S6` (409 stale version, 422 field errors), `§S4` (labels, error text with suggestion, focus to first error, 320 px), `§S3` (no answers in logs).
- Do not build: free-form clause entry, rich text editors, file attachments, auto-fill from external lookups, an AI assistant for answers, multi-user co-editing.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Never log, snapshot or fixture real names, addresses or amounts. Synthetic answers only.
- Do not change protected files unless *Produces* lists them.

## Acceptance (done means)
- [ ] `LB-F2-P`: valid required and conditional answers save with an answer version and complete the interview
- [ ] `LB-F2-F`: missing, malformed, overlong and script answers rejected with field-level errors and preserved input; cross-firm denied
- [ ] `LB-SEC-3` input part: long answers, malformed dates/amounts and HTML/script covered at unit level
- [ ] Stale version returns 409 and an edit never mutates an earlier version
- [ ] Tests at unit and integration levels; screen covered at e2e only through `52`
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 matrix, S4 axe run on the interview screen is queued for `56`
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus (validator, escaping decision, version guard). Propose `feat(interview): collect required facts with answer versions` and a PR description.

## Stop and ask if
- LB-02 is open, or the schema's conditional rules are ambiguous.
- Escaping vs rejecting script content is not decided in SPEC-LOCK.
- A requested field needs a data type the schema cannot express.
