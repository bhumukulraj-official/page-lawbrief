# 57 — Performance smoke · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md` and `38-ui-states-and-a11y.md`
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S12, §S5), `ai-prompts/_state/PLAN.md`
**Anchor:** the integration test setup.
**Gate:** none
**Human inputs needed:** staging details only if you run against staging (via `70`); otherwise a local disposable database.
**Produces:** a small load script, query-plan notes and results in `_state/PERF_EVIDENCE.md`. No product change unless an index fix is trivial and listed.

## Role
You are a performance-minded engineer checking that LawBrief meets the defaults for one firm and one template, nothing more.

## Context
- The docs sell no availability, response-time or recovery SLA (`docs/product/PRD.md`), so `02-STANDARDS.md §S12` defaults apply: p95 under 500 ms for typical API calls at pilot size; LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range phone profile.
- Baseline workload: one firm, one template, one draft/matter at a time, versions bounded (ADR-002). Do not build for scale the docs exclude.
- Hot queries: review queue by firm and status; draft versions per interview; interview with current answer version; export lookup by export ID; manifest by draft.
- Render and export are bounded jobs (ADR-001): measure their duration and the chosen timeout separately from API p95. The fidelity-sensitive part is not a performance concern.
- Rate limits exist on login, generate and export (`15`); the smoke test must stay under them or use the injected clock.

## Task
(1) Run `EXPLAIN` (with analyse) on each hot query with pilot-sized synthetic data (for example a few hundred interviews, several drafts each) and record that indexes are used and no sequential scan dominates; (2) check list endpoints and screens for N+1 patterns by counting queries per request in a test; (3) write a short load smoke (a few concurrent drafters and one lawyer, one to two minutes) against a local or staging build and record p50/p95 per endpoint, error count and the render and export durations; (4) record bundle size and web vitals on a throttled mobile profile for the interview and review screens; (5) record numbers with the command and environment, and mark anything not run as `NOT RUN`.

## Process
1. **Explore (read-only):** read the queries and routes; list the hot paths.
2. **Plan:** at most 6 bullets (data size, tool, concurrency, thresholds).
3. **Tests first:** an automated N+1 query-count test with a fixed ceiling per list endpoint. Show it failing if the ceiling is lowered.
4. **Implement:** the load script and notes. Index fixes: stop and route to `90` unless a missing foreign-key index is the only change, then list it for review.
5. **Verify:** format, lint, typecheck, tests, run the smoke twice and record both.
6. **Self-review:** list any non-test or non-script file touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: a script a human can re-run, with real commands in the README section.
- Standards: `§S12` (defaults, `EXPLAIN`, smoke sized to pilot, simplest mechanism), `§S5` (timeouts), `§S2` (no unverified load tool).
- Do not build: autoscaling, caching layers, queue infrastructure, CDN configuration, benchmarks against production, or load beyond one firm's pilot.
- Do not run load against a shared or production environment.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Synthetic data only; load output must not contain answer text.

## Acceptance (done means)
- [ ] `EXPLAIN` recorded for each hot query, indexes used
- [ ] N+1 ceiling test in place for list screens and endpoints
- [ ] Smoke result recorded: p95 per endpoint, error count, render and export durations, with environment
- [ ] Web vitals and bundle size recorded for interview and review screens, or `NOT RUN` with reason
- [ ] Any number outside the defaults is listed as a finding, not hidden
- [ ] Format, lint, typecheck, tests and audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` and `_state/TEST_EVIDENCE.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, tune numbers to look better or add a workaround.

## Output contract
Verification report: files changed, commands and results with numbers, findings, new dependencies, assumptions, open questions, human review focus (any index change). Propose `test(perf): add query plan and load smoke evidence` and a PR description.

## Stop and ask if
- A result is far outside the defaults and the fix needs a design change.
- The load tool needs a package or binary that cannot be verified.
- You would have to point the script at a shared or production system.
