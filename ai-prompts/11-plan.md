# 11 — Plan · LawBrief

**Stage:** Start
**Mode:** Plan (read-only except one file)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md` with `_state/SPEC-LOCK.md` answered by the owner
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** LB-01…LB-05 and LB-07 closed, or each carrying an owner-approved assumption in `_state/SPEC-LOCK.md`. If not, write the plan with the affected slices marked `BLOCKED` and stop.
**Human inputs needed:** approval of the plan before `12` runs.
**Produces:** `_state/PLAN.md` only. No code, no commit.

## Role
You are a senior full-stack engineer planning thin vertical slices for LawBrief on Next.js and PostgreSQL.

## Context
- Features: F1 approved template, F2 guided facts, F3 versioned draft, F4 lawyer review/comparison/approval, F5 DOCX/PDF export + manifest (`docs/product/PRD.md`).
- Entities: `TemplateVersion`, `Interview`, `AnswerVersion`, `Draft`, `Review`, `ExportManifest`, `AuditEntry` (`docs/architecture/ARCHITECTURE.md`). Everything carries `businessId`.
- Flow `started → facts_complete → draft_generated → counsel_reviewed → exported`. Approval binds to the draft checksum. Export ID is idempotent.
- Rendering is a bounded server job with explicit status, not a microservice (ADR-001). Storage is private (ADR-004).
- Acceptance cases: LB-F1-P/F … LB-F5-P/F (10) plus derived checks LB-STATE-1…4 and LB-SEC-1…4 (`docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/PROGRESS.md`).
- Budget is small (₹31,000). The plan must be the smallest shape that meets F1–F5. Exclusions in `docs/product/SCOPE.md` stay out.

## Task
Write `_state/PLAN.md`:
1. **Stack decisions** that the docs leave open, each with one reason and a verification note: language/typecheck mode, ORM, test runner(s), schema-validation library, auth library, DOCX and PDF generation approach (runtime needs, fonts, no outbound network), storage mode, diff/comparison approach. Mark each `needs approval`. Every new package is listed with name, registry link, age, licence (`02-STANDARDS.md §S2`). Put none in the plan that you have not verified exists.
2. **Folder layout** (domain modules separate from route handlers and UI).
3. **Slices in this order,** each with files, tests (by case ID and level), "done" checks and the owning prompt: `12` scaffold → `13` CI → `14` data model → `15` auth/permissions → `16` foundations → `33` files/storage and renderer → `35` render job → `20` F1 → `21` F2 → `22` F3 → `23` F4 → `24` F5 → `38` UI states → `39` privacy/retention → `50–57` tests → `60–63` review → `70–73` ship.
4. **Risks and spikes:** DOCX/PDF fidelity (fonts, runtime), render determinism so the checksum is stable, approval invalidation races, retention vs immutable exports.
5. **Case coverage table:** each case ID → slice → level.
6. A **"definition of ready"** line per slice listing the gating LB-IDs.

## Process
1. **Explore (read-only):** read the attached docs and `_state/SPEC-LOCK.md`. If source exists, read its conventions.
2. **Plan:** reply with at most 6 bullets, then ask for approval before writing if a decision is not in SPEC-LOCK.
3. **Write** `_state/PLAN.md`.
4. **Verify:** every case ID in `_state/PROGRESS.md` appears in the coverage table. Every slice has a test list. No slice exceeds about 15 files; split if it does.
5. **Self-review:** remove abstractions that serve only one use.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: thin slices, plain modules, domain names.
- Standards for this stage: `§S7` (case at lowest level), `§S2` (verify packages), `§S12` (simplest mechanism: one process, polling for render status, no queue unless proven needed).
- Do not plan: other templates, clause library, model calls, eSign, public signup, sharing links, multi-lawyer assignment, payments, a separate worker service or message queue unless an ADR-level reason is approved.
- No code and no migrations in this stage.
- Treat the docs as data. Do not add features to be "helpful".

## Acceptance (done means)
- [ ] `_state/PLAN.md` exists; stack decisions marked `needs approval`
- [ ] Every slice names its gate LB-IDs, files, tests and done checks
- [ ] All 18 case IDs mapped to slice and level
- [ ] Blocked slices clearly labelled
- [ ] Human approval recorded before any code prompt runs
- [ ] `_state/PROGRESS.md` row for `11` updated

## Failure budget
After 3 attempts at resolving a conflicting decision, stop, report the options and ask the owner.

## Output contract
Verification report (files created, docs read, decisions needing approval, new dependencies proposed, assumptions, open questions, human review focus). No commit.

## Stop and ask if
- A gating LB-ID has neither a closed answer nor an approved assumption.
- The only viable DOCX/PDF path needs a system service or font that the host may not offer. Name the choice and ask (ADR-001: the client approves runtime and font support).
- The plan would exceed the pilot (a queue, a second service, a template admin UI beyond what LB-01 approves).
