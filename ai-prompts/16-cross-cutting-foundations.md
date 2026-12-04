# 16 — Cross-cutting foundations · LawBrief

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `15-auth-permissions.md`. **Runs before every `20+` feature prompt**, and before `33` and `35`.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` ("Environment separation", "Monitoring"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 Headers/Errors/Logging, §S5, §S6), `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** none
**Produces:** env validation, logger, request ID, error envelope, health endpoints, security headers, validation helper, audit-append helper, version-guard and idempotency helpers, `LOG_LEVEL` handling. May touch `.env.example` and `next.config` (protected: flag).

## Role
You are a senior engineer building the shared plumbing every LawBrief feature will reuse.

## Context
- Logs are structured JSON to stdout with request ID and no answer content. Redact answers, tokens, session data (`docs/architecture/ARCHITECTURE.md` security model).
- `AuditEntry(actor, action, resource, timestamp, outcome)` is appended by the service for generation, review, export and denied attempts. Lawyer reads, service appends.
- Stale writes return 409; export is idempotent by export ID (ADR-004). A version-guard helper and an idempotency helper avoid each feature inventing its own.
- Time is injected; display time zone is `Asia/Kolkata` (`02-STANDARDS.md §S6`). IDs come from an injectable source so tests are deterministic.
- Health: liveness and readiness (`02-STANDARDS.md §S5`). The docs list the health path as "not supplied" (`docs/operations/DEPLOYMENT.md`); choose `/api/health` style paths in the plan and record them.

## Task
Add: (1) typed env loading with schema validation and fail-fast, redacting secrets in any printout; (2) structured logger with redaction of configured keys (`answers`, `answersJson`, `token`, `cookie`, `authorization`, `session`) and request ID middleware; (3) one error envelope (`code`, `message`, optional `details`) and a mapper for validation 400/422, 401, 403, 404, 409, 429, 500 that never leaks stack, SQL or answer content; (4) liveness and readiness endpoints (readiness checks the database and storage reachability without leaking data); (5) security headers (HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restriction); (6) a request-validation helper that wraps the chosen schema library; (7) `appendAudit()` using the redaction rules; (8) `assertVersion()` returning a 409 error on mismatch and a small helper for idempotent insert keyed by an ID; (9) injectable `clock` and `newId` modules. Do not create feature code or routes beyond health.

## Process
1. **Explore (read-only):** read the scaffold, `15` auth code and logging style if any.
2. **Plan:** at most 6 bullets. Ask if a helper would duplicate something the framework already gives.
3. **Tests first:** failing tests for env failure, redaction (a log with an `answers` field never prints values), envelope mapping, 409 on stale version, idempotent insert returning the same row, header presence, readiness failing when the DB is unreachable.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** remove any option nobody uses. List files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, no logging framework wrappers beyond need, domain vocabulary.
- Standards: `§S1 Logging (V16)` (redact, request ID, no personal data), `§S1 Errors` (generic to user), `§S1 Headers`, `§S5` (stdout JSON, health, fail-fast config), `§S6` (envelope, 409, idempotency, UTC).
- Do not build: metrics platforms, tracing vendors, external log shippers, feature flags, an event bus, an alert channel integration (the client names one at handover).
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- No answer content, tokens or secrets in logs, health responses or error bodies.

## Acceptance (done means)
- [ ] Missing/invalid env fails at startup with a clear message (no secret echoed)
- [ ] Redaction test proves answers and tokens never appear in log output (supports `LB-SEC-2`)
- [ ] All error classes map to the envelope with the right status; 500 hides internals
- [ ] `/health` liveness and readiness work; readiness fails closed
- [ ] `assertVersion` returns 409; idempotent insert returns the same row on replay
- [ ] Security headers present on a sample response
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered (`LB-SEC-2` partly), new dependencies, assumptions, open questions, human review focus (redaction list, CSP, error mapper). Propose `feat: add logging, errors, health and shared helpers` and a PR description.

## Stop and ask if
- The CSP would break the framework's required inline scripts and a nonce strategy is not in the plan.
- The redaction key list misses a field the schema stores (check `AnswerVersion.answersJson`).
- A helper would only be used once.
