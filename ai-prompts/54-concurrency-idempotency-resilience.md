# 54 — Concurrency, idempotency and resilience tests · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `docs/architecture/ADR.md` (ADR-003, ADR-004), `docs/product/PILOT_SPEC.md` (F3–F5 error states), `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md` ("Minimal incident runbook"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S6, §S7), `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** the concurrency tests in `23`, `24` and `35`.
**Gate:** LB-04 (approval invalidation rule), LB-05 (re-export rule) closed or approved.
**Human inputs needed:** none
**Produces:** deterministic race, replay and failure tests. No product code.

## Role
You are a senior test engineer proving LawBrief keeps its invariants when requests collide or dependencies fail.

## Context
- Docs name these rules: concurrent review is rejected (`LB-F4-F`); approval and export check the current checksum in the same transaction (ADR-003); replaying an export ID cannot substitute different content (ADR-004, `LB-STATE-4`); a failed export leaves the draft approved and a retryable record; a failed generation leaves no valid draft; storage or database outage keeps drafts unapproved/unexported and reconciles export IDs after recovery (`docs/operations/DEPLOYMENT.md`).
- DB guards from `14`: unique `(interviewId, version)`, one decisive review per draft, unique `exportId`. Version guard returns 409 (`02-STANDARDS.md §S6`).
- The job runner (`35`) claims atomically, times out, retries with capped back-off, and sweeps stuck jobs.
- Clock, ID source and failure injection are injectable; tests use no `sleep`.

## Task
Write deterministic tests for: two lawyers or two tabs deciding the same draft at once (one wins, the other gets 409, one `Review` row); approve racing with an answer edit (approval either commits against the old checksum and is then invalidated, or fails with 409, never leaves an exportable stale draft); export started while an answer edit commits; double-click export with the same and with different export IDs (one manifest, per the re-export rule); replay of a completed export ID returns identical manifest and keys; generate twice quickly (two versions, no duplicate version number); two answer saves with the same expected version (one 409); render timeout, storage timeout and partial-write failure (no file, retryable state, clean retry); stuck `running` job swept after timeout; process restart between claim and finish; retry succeeds and does not duplicate files; outage recovery reconciles the export record with stored files. Use real transactions with parallel connections in the integration setup.

## Process
1. **Explore (read-only):** read the transaction boundaries in `23`, `24`, `35`.
2. **Plan:** at most 6 bullets (which races, how to force interleaving deterministically, fakes).
3. **Tests first:** write them. Force interleaving with barriers or advisory locks in the test, not with timing. A red test is a defect candidate.
4. **Implement:** none. Defects go to `90-bugfix.md`.
5. **Verify:** format, lint, typecheck, run the suite ten times to show stability, audit.
6. **Self-review:** confirm no product file touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small helpers for barriers, case IDs in names.
- Standards: `§S5` (timeouts, back-off, no false success), `§S6` (409, idempotency, DB constraints), `§S7` (deterministic, no `sleep`, flaky is a bug).
- **Anti-cheating:** no expected values from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests. Readable failures.
- Do not build: chaos tooling, load testing (`57`), queue infrastructure.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Disposable database only. Synthetic data only.

## Acceptance (done means)
- [ ] Concurrent decision: one `Review`, one winner, the other 409 — `LB-F4-F`
- [ ] No interleaving leaves an exportable draft with invalid approval — `LB-STATE-2`, `LB-F5-F`
- [ ] Same export ID replay and double export covered — `LB-STATE-4`
- [ ] Render, storage and restart failures leave retryable state and no false file — `LB-F3-F`, `LB-F5-F`
- [ ] Ten consecutive green runs
- [ ] Format, lint, typecheck, tests and audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed (tests), commands and results, case IDs covered, defects found, new dependencies, assumptions, open questions, human review focus (interleaving helpers). Propose `test: add concurrency and idempotency coverage` and a PR description.

## Stop and ask if
- The expected outcome of a race is not defined by the docs or SPEC-LOCK (for example approval racing an edit).
- Forcing an interleaving needs a product-side hook.
- Results differ between runs (treat as a defect, not a retry candidate).
