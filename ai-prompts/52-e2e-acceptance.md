# 52 — End-to-end acceptance journeys · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PRD.md` ("Main user journey"), `docs/product/PILOT_SPEC.md`, `docs/product/SCOPE.md` ("Proposed delivery gates" M2), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S4), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** the e2e harness added in `12` and any smoke test already present.
**Gate:** LB-01…LB-05 and LB-07 closed or approved (the journeys use the approved template, schema, roles, comparison rule and fidelity fixture).
**Human inputs needed:** the approved synthetic matter and expected outputs; a seeded firm, drafter and lawyer.
**Produces:** a small set of e2e tests and their fixtures. No product code.

## Role
You are a senior test engineer writing the fewest browser journeys that prove LawBrief works for a client demo.

## Context
- Main journey (`docs/product/PRD.md`): the drafter answers guided questions and generates a draft; the lawyer compares with a prior version, requests changes or approves the exact checksum; only the assigned lawyer exports DOCX/PDF; the manifest proves what was exported. A failed render or export stays visible for retry. A rejected or stale draft cannot be exported.
- M2 evidence (`docs/product/SCOPE.md`): F1–F5 on staging with empty facts, rejected review, stale version, unauthorised export and failed render/export.
- Lower levels already prove most rules (`50`, `51`). Do not repeat them here. E2E proves wiring across screens and roles.
- Test names embed case IDs from `docs/engineering/TESTING_STRATEGY.md`. Fidelity of DOCX/PDF layout is a manual check recorded in `55`.

## Task
Write three journeys, each with the fewest steps:
- **J1 happy path** — `LB-F1-P`, `LB-F2-P`, `LB-F3-P`, `LB-F4-P`, `LB-F5-P`: drafter signs in, answers, generates; lawyer signs in, approves; lawyer exports and downloads DOCX, PDF and manifest; manifest shows export ID, checksum, template and answer versions, reviewer, timestamp.
- **J2 stale after approval** — `LB-STATE-2`, `LB-F4-F`, `LB-F5-F`: after approval the drafter edits an answer; the lawyer sees approval invalid, export unavailable, a new draft is generated, compared with the previous one, re-approved, then exported.
- **J3 failure visibility** — `LB-F3-F`, `LB-F5-F`: with failure injection enabled only in the test environment, a render failure shows a retryable failed draft with no downloadable file; an export failure shows a retryable failed export, and retry with the same export ID yields the same manifest.
Also include a permission smoke inside J1 (drafter has no approve/export controls; anonymous is redirected), without duplicating `53`.

## Process
1. **Explore (read-only):** read the e2e harness and the screens. Find stable role/label selectors.
2. **Plan:** at most 6 bullets (fixtures, login helper, failure-injection switch, selectors, risks).
3. **Tests first:** write each journey and run it against the current build. Any failure is a finding, not a reason to change the test.
4. **Implement:** none expected beyond test helpers. If the product needs a test-only failure switch, stop and ask; it must never ship enabled.
5. **Verify:** format, lint, typecheck, e2e run three times to show no flakiness, audit.
6. **Self-review:** list every file touched that is not a test or fixture.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: select by role and label, no brittle CSS selectors, no fixed waits.
- Standards: `§S7` (few e2e, deterministic, no `sleep`), `§S4` (use accessible selectors, which doubles as a check that labels exist), `§S1` (no real credentials; seeded synthetic users).
- **Anti-cheating:** no expected values lifted from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the system under test, no swallowing exceptions, no deleted tests. Assert visible behaviour with readable failure messages.
- Do not build: more journeys than the three, visual-regression suites, cross-browser matrices beyond what `SPEC-LOCK` lists, load tests.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Use synthetic matters only. Failure injection is test-environment only and must not exist in a production build.

## Acceptance (done means)
- [ ] J1, J2, J3 pass three consecutive runs
- [ ] Each test name embeds its case IDs
- [ ] Failure-injection path is unreachable in the production build (checked)
- [ ] Format, lint, typecheck, e2e, audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` updated with e2e-level coverage

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, defects found (for `90`), human review focus (the failure-injection switch). Propose `test(e2e): add draft, review and export journeys` and a PR description.

## Stop and ask if
- A journey needs a product change to be testable.
- An open decision changes the expected screen text or flow.
- The e2e environment would touch a non-disposable database or real storage.
