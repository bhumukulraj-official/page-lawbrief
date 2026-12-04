# 35 — Bounded render and export jobs · LawBrief

**Stage:** Build (foundation; runs before every `20+` prompt)
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `33-files-and-storage.md`
**Attach / @-reference:** `docs/architecture/ADR.md` (ADR-001, ADR-004), `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `docs/product/PILOT_SPEC.md` (F3, F5 error states), `docs/operations/DEPLOYMENT.md` ("Monitoring", "Minimal incident runbook"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S6, §S12), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** LB-05 for the retention job. The retention job is **not built** until retention is decided; this prompt builds only the render/export job runner.
**Human inputs needed:** none; the maximum render time and timeout values are proposed in the plan and approved by the human.
**Produces:** a job runner with explicit status, timeout, retry and sweep logic; fault-injection hooks for tests. No new service.

## Role
You are a senior backend engineer building the smallest reliable job mechanism for document rendering inside one Next.js app.

## Context
- ADR-001: "Run rendering in a bounded server job/route with explicit status." No microservice and no message queue. The docs name a "Worker/service" that renders only and cannot approve or change answers/template.
- F3: a render failure leaves the interview intact and the draft `failed` and retryable; no partial file is shown as valid. F5: a render or storage failure leaves the draft approved but the export `failed` and retryable; the same export ID cannot produce a different manifest.
- Incident runbook: storage or database outage keeps drafts unapproved/unexported and preserves retryable state, then reconciles export IDs and manifests after recovery (`docs/operations/DEPLOYMENT.md`).
- Monitoring wants generation/render failures counted without client facts in the alert (`DEPLOYMENT.md`).
- Retry policy: exponential back-off with jitter and a cap; every outbound or slow call has a timeout (`02-STANDARDS.md §S5`).
- `LB-F3-F` and `LB-F5-F` failure states and `LB-STATE-4` (replay) depend on this.

## Task
Add a job runner module used by `22` (draft render) and `24` (export). It must: claim a job atomically in the database (no double processing, safe under two concurrent callers); run with a hard timeout and a global concurrency cap; write explicit status (`pending`, `running`, `succeeded`, `failed` and the draft/export status mapping the plan chose); record a sanitised error code (never raw error text with answers); retry only idempotent steps with capped exponential back-off and jitter; leave status `failed` and retryable after the cap; and include a sweep that moves jobs stuck in `running` past the timeout to `failed`. Expose a polling-friendly status read for the UI (no websockets). The job runs under the worker service identity from `15`, which can render but cannot approve or edit answers/template. Provide test hooks that inject a failing renderer, failing store and a fake clock.

## Process
1. **Explore (read-only):** read `14` schema, `15` identity, `33` modules. Reuse the idempotency helper from `16`.
2. **Plan:** at most 6 bullets (where status lives, claim query, timeout values, sweep trigger, risks). Ask if a new table is needed beyond the entity list.
3. **Tests first:** failing integration tests for double-claim (two concurrent claims, one wins), timeout, retry cap, stuck-job sweep, failed job leaves no valid draft/export, and sanitised error storage. Show they fail first.
4. **Implement:** smallest mechanism that passes; no external queue.
5. **Verify:** format, lint, typecheck, tests (deterministic clock, no `sleep`), audit.
6. **Self-review:** remove options nobody uses.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, explicit status values, injectable clock.
- Standards: `§S5` (timeouts, back-off with jitter and cap, never show false success), `§S6` (idempotent export ID, 409 on stale), `§S1 Logging` (no answers in logs or errors), `§S12` (record render time and the chosen timeout).
- Do not build: an external queue or broker, a separate worker service, cron or retention jobs (until LB-05 retention is decided and `39` runs), websockets, an alerting integration.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- A failed job must never publish a file or a manifest.

## Acceptance (done means)
- [ ] Two concurrent claims on one job: exactly one runs (integration test)
- [ ] Timeout, retry cap and stuck-job sweep each tested with the fake clock
- [ ] Failed job: no valid draft, no export record, status `failed`, retry possible — supports `LB-F3-F`, `LB-F5-F`
- [ ] Stored error contains a code only, no answers or tokens
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S5 timeout and back-off tests, S1 log redaction
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered (supports `LB-F3-F`, `LB-F5-F`, `LB-STATE-4`), new dependencies, assumptions (timeout values), open questions, human review focus (claim query and transaction boundaries). Propose `feat(jobs): add bounded render and export job runner` and a PR description.

## Stop and ask if
- The plan or the host cannot support an in-app bounded job (for example serverless time limits shorter than the render time).
- A scheduled retention or deletion job is requested before LB-05 retention is decided.
- A change would let the worker identity approve or alter inputs.
