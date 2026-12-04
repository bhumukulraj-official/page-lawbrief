# 13 — CI and repo guardrails · LawBrief

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md` (scripts for format, lint, typecheck, unit, integration, e2e, audit exist and pass)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S2 CI hygiene, §S7, §S8, §S9), `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** the CI host choice (the plan names it; assume GitHub Actions only if `_state/PLAN.md` says so). After the files land, a human sets branch protection and required reviewers.
**Produces:** CI workflow files, `CODEOWNERS`, PR template, commit-message check, helper scripts for scans. These are protected files; flag them all for human review.

## Role
You are a senior engineer who makes the quality rules for LawBrief fail the build instead of relying on memory.

## Context
- Everything the app produces is a legal draft. A silent change to a test, a template file, or a hidden character in template text could alter an approved document. Guardrails must catch test deletion and invisible characters (`02-STANDARDS.md §S2`).
- Release gate (`docs/engineering/TESTING_STRATEGY.md`): no unresolved critical/high security, unauthorised-export or data-loss defect.
- Scripts that exist after `12`: `[FILL FROM AGENTS.md]` for format, lint, typecheck, test, build, audit.
- Evidence rows are `NOT RUN` until a recorded run exists. CI output alone is not the evidence register.
- Protected set: `AGENTS.md`, `.cursor/rules/**`, workflows, `Dockerfile`/compose, `package.json` scripts, lockfiles, lint/format/TS config, `.env*`, applied migrations, existing tests.

## Task
Add a pipeline that runs on every PR: install from lockfile (`npm ci`), format check, lint, typecheck, unit and integration tests against a disposable PostgreSQL service, build, dependency audit, secret scan, invisible-character scan (U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF) over the diff and over template/fixture files, a test-deletion check (fails if a test file is removed or the test count or assertion count drops versus the base), a protected-file check (fails unless the PR carries a label or marker a human adds), and a Conventional Commits check. Pin every third-party action by full commit SHA, set least-privilege `permissions`, run no remote scripts. Add `CODEOWNERS` for the protected paths, a PR template (summary, case IDs, test plan, security/privacy impact, AI-assistance record, "protected files changed: yes/no"), and document what stays manual: branch protection, required reviewers, secrets in the CI host.

## Process
1. **Explore (read-only):** read `package.json` scripts, existing config and `_state/PLAN.md`.
2. **Plan:** at most 6 bullets (jobs, action SHAs to verify, scans, manual items). Ask if the CI host is not named.
3. **Tests first:** write fixtures proving each scan fails on a bad input (a diff with a bidi character, a deleted test, a changed workflow without the marker). Show they fail for the right reason before the check exists.
4. **Implement** the minimum workflows and scripts.
5. **Verify:** run each scan locally on good and bad fixtures. Show the pipeline config validates with the host's own linter if one exists.
6. **Self-review:** list every file changed that is not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small scripts, readable names, no clever shell.
- Standards: `§S2` (SHA-pinned actions, least privilege, test integrity, invisible characters), `§S7` (deterministic tests, no skip/only), `§S8` (commit and PR format), `§S9`.
- Verify every action's commit SHA against its official repository before using it. Do not take SHAs from memory.
- Do not build: deployment jobs, release automation to production, publishing steps, any workflow that uses a production secret.
- No new dependency unless `_state/PLAN.md` names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- CI must not print secrets or answer content. Test fixtures are synthetic.

## Acceptance (done means)
- [ ] Pipeline runs format, lint, typecheck, tests, build, audit, secret scan and invisible-character scan
- [ ] Test-deletion and protected-file checks fail on seeded bad inputs and pass on clean ones (evidence shown)
- [ ] Conventional Commits check active
- [ ] All actions SHA-pinned, workflow `permissions` least privilege
- [ ] `CODEOWNERS` and PR template added; manual steps listed in the README
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a check or add a workaround.

## Output contract
Verification report: files changed (all protected), commands and results, new dependencies (should be none), assumptions, open questions, human review focus: every workflow permission and every action SHA. Propose `ci: add pull request checks and guardrails` and a PR description.

## Stop and ask if
- An action's SHA cannot be verified or the action is unmaintained.
- The scans would need a paid service or a real secret.
- A check would require editing an existing test.
