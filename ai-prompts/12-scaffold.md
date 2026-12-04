# 12 — Scaffold · LawBrief

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `11-plan.md` with `_state/PLAN.md` approved by a human
**Attach / @-reference:** `docs/architecture/ADR.md` (ADR-001), `docs/operations/DEPLOYMENT.md` ("Environment separation", "Proposed commands"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 Secrets, §S2, §S5, §S8), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** none beyond stack approval in `_state/PLAN.md`.
**Human inputs needed:** approval of the stack in the plan. A dev container or sandbox. No credentials.
**Produces:** project scaffold, tooling config, `.env.example`, env schema, `.cursorignore`, README, first commit. May create protected files: lint/format/TS config, `package.json` and lockfile, `.cursorignore`, `AGENTS.md` (copy of `01-AGENT-RULES.md`).

## Role
You are a senior engineer setting up a strict, boring Next.js + PostgreSQL project for LawBrief.

## Context
- ADR-001: one Next.js full-stack app with server-side modules. No separate document service.
- `docs/operations/DEPLOYMENT.md` proposes `npm ci`, `npm test`, `npm run build`, `npm run start`, `npx prisma migrate deploy`. Pin the Node.js version, DOCX/PDF libraries and fonts in the lockfile or image.
- Proposed env names: `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TEMPLATE_VERSION`, `TEMPLATE_CONTENT_KEY`, `QUESTION_SCHEMA_VERSION`, `JURISDICTION_LABEL`, `DRAFT_RETENTION_DAYS`, `APPROVAL_INVALIDATION_RULE`, `COMPARISON_MODE`, `DOCX_FONT_SET`, `PDF_FONT_SET`, `EXPORT_FILE_NAMING`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL`. Final names are implementation-defined and must appear in a redacted `.env.example`.
- Separate synthetic development, staging and production firms, databases and document prefixes. Real client facts, drafts and reviewer credentials are never committed.
- Strict style must be enforced by machine so later prompts only imitate it.

## Task
Create the scaffold exactly as `_state/PLAN.md` specifies: Next.js app with strict TypeScript (if approved), formatter, linter, strict typecheck, test runners for unit, integration and e2e, ORM and a local disposable PostgreSQL for tests, an env schema that fails fast at startup, `.env.example` with fake values only, `.cursorignore` (`.env*`, keys, credential files, real-data folders), `.gitignore` additions needed, `AGENTS.md` copied from `01-AGENT-RULES.md`, and a README listing only commands that exist. Add scripts for format, lint, typecheck, unit, integration, e2e, audit. Look up current stable/LTS versions at scaffold time and pin them. Do not add feature code. Do not add the DOCX/PDF libraries here; `33` adds them after verification.

## Process
1. **Explore (read-only):** read the attached docs and plan. Check the repo is empty or note existing conventions.
2. **Plan:** reply with at most 6 bullets (folder layout, versions, scripts, risks). Ask if the plan is not approved.
3. **Tests first:** add one trivial failing then passing test per runner to prove the harness, plus an env-schema test (missing `DATABASE_URL` fails with a clear message).
4. **Implement** the smallest scaffold. Use the framework's own generator defaults where the plan allows, then remove unused sample code.
5. **Verify:** run install from the lockfile, format check, lint, typecheck, unit, build and audit. Fix until green.
6. **Self-review the diff:** delete leftover boilerplate pages, sample CSS and unused dependencies.
7. Fill the `[FILL AFTER 12-scaffold]` commands in `AGENTS.md` and in `_state/PROGRESS.md` notes.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pinned versions, no unused config options, no sample code left behind.
- Standards: `§S1 Secrets` (`.env.example` fake, no secret in the client bundle), `§S2` (verify every package exists, check age, licence, audit), `§S5` (env validated at startup, stdout logs), `§S8` (Conventional Commits).
- Do not build: any feature, auth, schema, template content, DOCX/PDF code, CI workflows (`13`), or deployment files other than what the plan names.
- No dependency not named in `_state/PLAN.md`. If one is needed, stop and ask with name, registry link, age, licence, reason.
- Never edit or delete an existing test. Never use real data or secrets. Never run `curl | sh`.
- Protected files this stage may create: listed in *Produces*. Flag them for human review.

## Acceptance (done means)
- [ ] `npm ci`, format check, lint, typecheck, unit tests, build and audit all pass (using the scripts that now exist)
- [ ] Env schema test proves startup fails fast on a missing or malformed variable
- [ ] `.env.example` lists every variable with fake values; `.cursorignore` excludes `.env*` and keys
- [ ] README contains only commands that run
- [ ] No feature code, no sample pages left
- [ ] `_state/PROGRESS.md` updated; commands recorded in `AGENTS.md`

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered (none yet), new dependencies with name/age/licence/audit result, assumptions, open questions, human review focus (config files, scripts, lockfile). Propose a commit such as `build: scaffold next.js app with strict tooling` and a PR description.

## Stop and ask if
- A package name cannot be confirmed on the official registry or is under 30 days old.
- The approved plan needs a system dependency (for example a font or converter) that the scaffold cannot pin.
- Any step would need a real credential, a production URL or a real database.
