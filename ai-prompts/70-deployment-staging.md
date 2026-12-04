# 70 — Deploy to staging · LawBrief

**Stage:** Ship
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `55`, `60`–`63` complete, no open critical or high finding
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (all sections), `docs/product/SCOPE.md` ("Proposed delivery gates" M2), `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S1 Secrets/Headers, §S2), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/TEST_EVIDENCE.md`
**Anchor:** none
**Gate:** LB-05 (hosting, private storage, fonts, retention), LB-03 (named reviewer account for staging), LB-07 (disclaimer wording in staging).
**Human inputs needed (human-only):** the client's staging host, HTTPS domain, PostgreSQL database, private storage and approved fonts; staging secrets entered by the human in the host's secret store; named staging users. The agent never receives production credentials and never touches production.
**Produces:** staging deployment steps in the README or a new runbook file, the migration step, a smoke script, `_state/STAGING_EVIDENCE.md`. May produce Docker/host config files (protected: flag). No production change.

## Role
You are a release engineer deploying LawBrief to a staging environment that mirrors production, using only synthetic matters.

## Context
- Runtime: one Next.js app with server-side document generation, maintained DOCX/PDF rendering and PostgreSQL (`docs/operations/DEPLOYMENT.md`). Sequence in the docs: pin Node.js, libraries and approved fonts; `npm ci`, `npm test`, `npm run build`; provision PostgreSQL and private storage; back up before migration; apply `npx prisma migrate deploy` (proposed); deploy staging with `npm run start` behind HTTPS; run F1–F5 smoke and failure cases; verify content, checksum binding, invalidation and manifest; replay the same export ID.
- Environments are separate: synthetic development, staging and production firms, databases, template versions and document prefixes. Variable names are listed in `DEPLOYMENT.md` and in `.env.example`.
- There is no external provider. "Provider onboarding" means the client's host, storage and fonts: confirm each exists and is billed to the client.
- M2 needs F1–F5 on staging with empty facts, rejected review, stale version, unauthorised export and failed render/export evidence (`docs/product/SCOPE.md`).
- Migrations run as a separate step and are backward-compatible; every release has a written rollback step. Schema rollback may need a forward fix or restore.
- Health paths and monitoring destination are "not supplied" in the docs: record the real ones in the runbook.

## Task
Write and execute the staging deploy: (1) a repeatable procedure with exact commands from `package.json` and the host; (2) the migration step with a backup first; (3) env and secret list with names only; (4) a smoke script that runs the F1–F5 happy path and the failure cases against staging with synthetic data; (5) the rollback step (previous release, schema-compatible or forward fix or restore); (6) readiness and health check results; (7) record in `_state/STAGING_EVIDENCE.md`: build ID, commit, migration IDs, template/question/export versions, smoke result, fidelity-check status (`NOT RUN` until the client reviewer checks the DOCX/PDF), restore status (`71`).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, `.env.example`, scripts and staging details supplied by the human.
2. **Plan:** at most 6 bullets (steps, secrets needed, rollback). Stop and ask if any human input is missing.
3. **Tests first:** the smoke script must fail against a deliberately broken deploy (for example, missing migration) before it is trusted.
4. **Implement:** run the procedure on staging only. Do not guess hosts. Do not put a secret in any file.
5. **Verify:** smoke result, health endpoints, HTTPS, security headers, log output without answer content.
6. **Self-review:** list every file changed and every protected file touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: commands copied from real scripts, nothing invented.
- Standards: `§S5` (env validation, JSON logs, health, separate migration step, rollback), `§S1 Secrets and Headers` (HTTPS, HSTS, CSP, no secrets in the bundle), `§S2` (pinned runtime, no `curl | sh`).
- **Human-only:** production deploy, production credentials and DNS, billing, client sign-off, domain registration, storage access policy approval. Never do these.
- Do not build: production deployment, autoscaling, CDN, monitoring vendors, multi-region, eSign or any provider integration.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Staging data is synthetic. No real client facts or reviewer credentials. Keep `.env*` out of context.

## Acceptance (done means)
- [ ] Staging runs behind HTTPS with migrations applied and health green
- [ ] Smoke covers F1–F5 plus missing facts, unapproved template, rejected review, stale version, unauthorised export and failed render/export — `LB-SEC-4` (smoke part)
- [ ] Same export ID replayed on staging returns the same manifest — `LB-STATE-4`
- [ ] Rollback step written and tested on staging (or marked `NOT RUN` with reason)
- [ ] Evidence file filled from real runs; unrun items `NOT RUN`
- [ ] No secret in the repo or logs; protected files touched are listed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same step still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a check or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, human review focus (host config, secrets handling, rollback). Propose `docs: add staging deployment procedure` (and `ci`/`build` commits for config) and a PR description.

## Stop and ask if
- The host cannot run the chosen DOCX/PDF path or lacks the approved fonts.
- Any credential would be needed in the chat.
- A step would touch production or real client facts.
