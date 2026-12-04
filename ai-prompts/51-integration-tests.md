# 51 — Integration tests · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/ARCHITECTURE.md`, `docs/product/PILOT_SPEC.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S6, §S1), `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** the integration tests written in `20`–`24`.
**Gate:** none
**Human inputs needed:** none; fixtures are synthetic.
**Produces:** integration tests, small fixture builders, a contract-test fixture for DOCX/PDF text extraction. No product code.

## Role
You are a senior test engineer proving LawBrief's server behaviour against a real PostgreSQL and real route handlers.

## Context
- Integration level means the real database (disposable container or schema), real services and route handlers exercised together, with fakes only at system boundaries: clock, ID source, renderer failure injection, storage failure injection (`02-STANDARDS.md §S7`). There is no external provider.
- Cases proved here at the lowest level that can prove them: `LB-F1-P/F`, `LB-F2-P/F`, `LB-F3-P/F`, `LB-F4-P/F`, `LB-F5-P/F`, `LB-STATE-1` (persisted transitions), `LB-STATE-2` (two drafts, controlled answer change), `LB-STATE-3` (DOCX/PDF text equals approved draft), `LB-STATE-4` (replay of export ID, old exports immutable).
- DB constraints from `14` must be exercised through the services, not only directly: duplicate answer version, second decisive review, duplicate export ID, mismatched firm links.
- Export record exists only after DOCX, PDF and manifest are complete; a failure leaves the draft `counsel_reviewed` (`PILOT_SPEC.md` F5).
- Approval and export check the current checksum in the same transaction (ADR-003). Two parallel callers are the race case covered in `54`.

## Task
Audit what `20`–`24` already cover and fill the gaps with full-flow integration tests: the persisted journey for a synthetic matter from template to export at service level; state after each step read from the database; a second answer version after approval returns the interview to `started`, invalidates approval and blocks export; a regenerated draft leaves the first draft, review and any export untouched; manifest field-by-field assertion against stored facts; DOCX and PDF text extraction equals the approved draft text for the synthetic fixture; audit entries exist for generation, review, export and denial and contain no answer content; the database rejects cross-firm and mismatched links when a service tries them.

## Process
1. **Explore (read-only):** list existing integration tests by case ID and mark gaps against the Task.
2. **Plan:** at most 6 bullets (flows, fixtures, failure injections, DB reset strategy).
3. **Tests first:** write each missing test. For each, show a failing run on a deliberately broken rule if the test passes immediately, then restore.
4. **Implement:** none expected. A defect found stops the stage and goes to `90`.
5. **Verify:** format, lint, typecheck, integration suite twice in different order to prove order independence, audit.
6. **Self-review:** list every non-test file touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small fixture builders, one behaviour per test, names with case IDs.
- Standards: `§S7` (real DB, deterministic, no `sleep`), `§S6` (409 and idempotency checks), `§S1 Access control` (firm scoping through services).
- **Anti-cheating:** no expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts. Assert behaviour, not internals. Readable failure messages.
- Do not build: provider mocks (no provider exists), UI tests, load tests (`57`), security matrix beyond what a case needs (`53`).
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Test data is synthetic; never print answer content in test output.

## Acceptance (done means)
- [ ] `LB-F1`…`LB-F5` pass and fail cases proved at integration level where the lowest level is integration
- [ ] `LB-STATE-1`, `LB-STATE-2`, `LB-STATE-3`, `LB-STATE-4` proved
- [ ] Order-independence demonstrated by two runs
- [ ] Audit entries verified and free of answer content
- [ ] Format, lint, typecheck, tests and audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` updated with case, level and status

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: files changed (tests), commands and results, case IDs covered, new dependencies, assumptions, open questions, defects found (for `90`), human review focus (the approval-invalidation and export-replay tests). Propose `test: add integration coverage for draft, review and export flows` and a PR description.

## Stop and ask if
- A test cannot be made deterministic without changing product code.
- Expected behaviour is not defined in the docs or SPEC-LOCK.
- The suite needs a service not available in a disposable setup.
