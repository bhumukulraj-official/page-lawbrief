# 50 — Unit test gap pass · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `24` and `38` (all features merged and green)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` ("State and action rules"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S2 Test integrity), `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** the existing unit tests from `20`–`24`.
**Gate:** none
**Human inputs needed:** none
**Produces:** additional unit tests only. No product code change except trivially extracting a pure function that a test needs, and then only if the diff is listed for review.

## Role
You are a senior test engineer on LawBrief finding untested logic in the pure domain modules.

## Context
- Pure modules by design: placeholder fill and escaping, `DraftDocument` builder, checksum, `validateAnswers`, `validatePlaceholderMap`, `compareDrafts`, `isApprovalValid`, state transitions, manifest builder, file-name sanitiser, download-token logic, retry/back-off timing, `assertVersion`.
- State machine: `started → facts_complete → draft_generated → counsel_reviewed → exported`. Every legal and illegal transition is tested, including change request, answer edit after approval, failed render and failed export (`LB-STATE-1`, `docs/engineering/TESTING_STRATEGY.md`).
- Checksum must be stable for identical inputs and sensitive to every input (`LB-F3-P`, `LB-STATE-2`).
- Input limits: long answers, malformed dates and amounts, HTML/script and placeholder injection (`LB-SEC-3`).
- Unit tests are fast with no I/O. Clock and ID source are injected (`02-STANDARDS.md §S7`).

## Task
Run the coverage report and read the branches of the modules above. List each untested branch or rule from the docs. Add unit tests for them: a transition table test covering all pairs of states with expected accept/reject; a property-based test over random action sequences proving a draft never reaches `exported` without a valid approval and never keeps an approval after an input change (if the stack supports property testing); escaping tests with hostile answer strings; amount and date edge cases from the approved schema; checksum sensitivity per input; back-off timing with the fake clock; token expiry boundaries. Do not chase a percentage.

## Process
1. **Explore (read-only):** run the coverage report and list uncovered branches by module, mapping each to a doc rule.
2. **Plan:** at most 6 bullets (modules, rules, property tests, risks).
3. **Tests first:** write each new test; if a test passes immediately, confirm it can fail by checking the assertion against a deliberate small mutation, then revert the mutation.
4. **Implement:** none expected. If a test exposes a defect, stop and report it for `90-bugfix.md` rather than fixing it here.
5. **Verify:** format, lint, typecheck, unit tests, audit.
6. **Self-review:** list every file touched that is not a test.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs (`LB-STATE-1 rejects export from draft_generated`), arrange–act–assert, one idea per test.
- Standards: `§S7` (pyramid, determinism, property tests), `§S2 Test integrity`.
- **Anti-cheating:** no expected values copied from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details. Failure messages must be readable.
- Do not build: new features, refactors, UI tests.
- No new dependency unless the plan names it (a property-testing library needs verification: name, registry link, age, licence). Stop and ask.
- Never edit, skip, delete or loosen an existing test.
- Synthetic data only.

## Acceptance (done means)
- [ ] Every legal and illegal transition covered — `LB-STATE-1`
- [ ] Checksum determinism/sensitivity, escaping and input-limit cases covered — `LB-F3-P`, `LB-F2-F`, `LB-SEC-3`
- [ ] `isApprovalValid` covered for each invalidating change — `LB-STATE-2`
- [ ] Each new test fails on a deliberate mutation of the rule it guards (evidence listed)
- [ ] Format, lint, typecheck, unit tests and audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` updated with unit-level case coverage

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: files changed (tests only), commands and results, case IDs covered, new dependencies, assumptions, open questions, defects found (for `90`), human review focus (the transition table and property test). Propose `test: close unit gaps in domain modules` and a PR description.

## Stop and ask if
- A test reveals behaviour that contradicts the docs (do not fix silently).
- A rule is only described vaguely (record it; do not invent its expected value).
- Coverage tooling cannot run or needs a new dependency.
