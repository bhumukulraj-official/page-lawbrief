# 15 — Auth and permissions · LawBrief

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no (write the denial tests in a second, fresh chat first if you can; see Process step 3)
**Run after:** `14-data-model.md` (users, roles and `businessId` exist in the schema)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` ("Roles and permissions", F1–F5 permission failures), `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/architecture/ADR.md` (ADR-003), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 Access, Auth/sessions, Abuse limits), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** LB-03 (drafter vs lawyer permissions and the named reviewer). Also SPEC-LOCK entries for the sign-in method, how "assigned" lawyer is represented, and whether the lawyer may edit interviews.
**Human inputs needed:** named reviewer identity (synthetic in dev), approved sign-in method.
**Produces:** auth, sessions, CSRF, rate limits, role and ownership checks, user-provisioning script, denial-path tests. Touches `.env.example` (`SESSION_SECRET`).

## Role
You are a senior security-minded engineer building firm-scoped role authorisation for LawBrief on Next.js.

## Context
- Roles (`docs/product/PILOT_SPEC.md` §2): **Drafter/operator** starts interviews, enters facts, generates drafts, views comparison, requests/records changes, cannot approve or export. **Lawyer/reviewer** reviews the exact draft, requests changes or approves, exports after approval. **Worker/service** renders; cannot approve or alter answers/template. **Anonymous**: no access, no public signup.
- ADR-003: one maintained authentication mechanism, secure sessions, firm-scoped authorisation. Only the assigned lawyer approves, rejects and exports. No client portal, no multi-lawyer assignment. The client names the reviewer and owns offboarding.
- Export checks "current approval and checksum in the same transaction/authorization path" (ADR-003).
- Every template, interview, answer, draft, review and export query checks firm and role. No public routes (`ARCHITECTURE.md`).
- Audit entries record denied attempts (`ARCHITECTURE.md`). Logs redact answers and tokens.
- Case IDs this prompt starts to prove: `LB-SEC-1` (drafter cannot approve/export, worker cannot approve, anonymous and firm A cannot read firm B). Denial parts of `LB-F1-F`…`LB-F5-F` are completed in each feature prompt.

## Task
Implement authentication with the maintained library chosen in `_state/PLAN.md`, secure cookie sessions (`HttpOnly`, `Secure`, `SameSite`), session rotation at login, server-side logout, CSRF protection for mutations, and a login rate limit. Build one authorisation module: `can(user, action, resource)` style checks with deny by default, plus `businessId` scoping helpers that every later query must use. Define actions at least: read/edit interview, generate draft, read draft, review (approve/request changes), export, read audit, activate template. Represent the worker as a service identity that can only call the render path. Add a one-off script to provision a user (role, business) so no public signup route exists. Add a route/page guard so every non-public path denies anonymous users. Record audit entries for login failure and denied authorisation.

## Process
1. **Explore (read-only):** read docs, schema from `14`, and existing guards if any.
2. **Plan:** at most 6 bullets (library, session store, role/ownership model, guard placement, CSRF approach, risks). Ask if LB-03 or the sign-in method is open.
3. **Tests first:** write the denial matrix from the docs, not from the code: every role × every action × same firm and other firm. Prefer a fresh chat for this step so the tests follow the docs. Show them failing.
4. **Implement:** smallest change that passes. Keep framework glue thin; the permission table is plain data plus one function.
5. **Verify:** format, lint, typecheck, matrix tests, rate-limit test with injected clock, session rotation and logout tests.
6. **Self-review:** every endpoint added later must call the guard; add a test that fails if a route lacks it, if the stack allows.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one permission table, no role class hierarchy, errors in the repo error envelope.
- Standards: `§S1 Access control` (deny by default, server-side every request), `§S1 Authentication and sessions` (Argon2id if passwords, CSRF, rate limit, paste allowed), `§S1 Logging` (denials audited, no secrets), `§S6` (401/403 and 429 envelope).
- Do not build: public signup, password reset by email, OAuth/SSO, MFA, client portal, multi-lawyer assignment, per-matter sharing.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- No real credentials, no real names. Seed users are synthetic.
- Never trust hidden UI or a client-sent role or `businessId`.

## Acceptance (done means)
- [ ] Anonymous request to any non-public route is denied (401/redirect) — `LB-SEC-1`
- [ ] Drafter cannot approve or export; worker cannot approve or alter answers/template; firm A user cannot read firm B data — `LB-SEC-1`
- [ ] Lawyer other than the assigned one cannot approve or export (if SPEC-LOCK defines assignment that way)
- [ ] Session cookie flags, rotation at login, server-side logout, CSRF and login rate limit each have a test
- [ ] Denied attempts write audit entries with no secret or answer content
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks: S1 access-control matrix, S1 sessions
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, human review focus (the permission table, session config, CSRF, rate-limit code and every test added). Propose `feat(auth): add sessions and role checks` and a PR description.

## Stop and ask if
- LB-03 is open or the "assigned lawyer" rule is undefined.
- The chosen library cannot rotate sessions or protect against CSRF with the stack's idiom.
- Anyone asks for signup, SSO or a client-facing role.
