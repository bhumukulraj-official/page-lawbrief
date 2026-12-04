# 53 — Negative, security and privacy tests · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory.** Do not read the implementation first. Write from the docs.
**Run after:** `15` and `24` merged (can run alongside `51`)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` ("Roles and permissions", F1–F5 permission failures), `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `docs/architecture/ADR.md` (ADR-003, ADR-004), `docs/engineering/TESTING_STRATEGY.md` ("Security and operational checks"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S2, §S3), `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** the route-level test style from `15`. Read only the test helpers, not the services.
**Gate:** LB-03 (roles and named reviewer) closed or approved.
**Human inputs needed:** a human reviews every test in this stage before it merges (security-critical, `02-STANDARDS.md §S2`).
**Produces:** security and privacy tests only. No product code.

## Role
You are an independent security tester for LawBrief who treats every role as hostile outside its permissions.

## Context
- Roles: drafter/operator, lawyer/reviewer (assigned), worker/service, anonymous. No public signup. Single firm, but firm A versus firm B is tested with two synthetic firms.
- Forbidden actions (from the docs): drafter approve or export; worker approve, alter answers or alter template; anonymous anything; lawyer reviewing or exporting another firm's draft; non-assigned lawyer approve or export; drafter or worker activating a template; cross-firm read or edit of interviews, drafts, reviews, manifests and files.
- Hidden-data rules: drafters read export metadata only; answers must not appear in logs, manifests (beyond the approved fields) or error bodies; private file URLs expire and cannot be guessed (`LB-SEC-2`).
- Input rules: long answers, malformed dates and amounts, HTML/script and placeholder injection must be rejected or rendered inert; generated files contain no unapproved clauses (`LB-SEC-3`).
- Sessions and abuse: cookie flags, session rotation, CSRF on mutations, login and generate/export rate limits (`02-STANDARDS.md §S1`).
- Not applicable here: webhook forgery, SSRF, payments (no such features exist). If you find such an endpoint, report it as a scope violation.
- Cases: `LB-SEC-1`, `LB-SEC-2`, `LB-SEC-3`, denial halves of `LB-F1-F`…`LB-F5-F`.

## Task
Write a role × action matrix test generated from the table above, run against every route and server action the app exposes (enumerate them from the route tree, not from memory), plus: IDOR attempts with other firm IDs and sequential or guessed IDs; expired, tampered and cross-user download tokens; export attempts on unapproved, rejected and stale drafts; replay and CSRF-less mutations; session fixation after login; rate-limit trips with the fake clock; response-body checks that no answer text, stack trace, SQL or file path leaks in errors; log capture checks that answers and tokens are absent; file-name injection (path-traversal sequences, control characters) through the naming rule; placeholder injection and script content through answers; a scan proving every route has an auth guard.

## Process
1. **Explore (read-only):** read only the docs and test helpers. List routes and actions from the framework route tree.
2. **Plan:** at most 6 bullets. Ask if the roles or assignment rule are unclear.
3. **Tests first:** write all tests. Run them. A failing test is a candidate vulnerability: record it, do not fix it here.
4. **Implement:** none. Defects go to `90-bugfix.md` and `61-security-review.md`.
5. **Verify:** format, lint, typecheck, run the suite. Confirm each test would fail if its guard were removed (mutation check on at least five guards).
6. **Self-review:** confirm no product file was touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: matrix-driven tests, readable names with case IDs and role names.
- Standards: `§S1` (access, input, sessions, headers, logging), `§S2 Test integrity` (written from the docs, human-reviewed), `§S3` (no personal data in logs).
- **Anti-cheating:** no expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests. Assert status codes, error codes and payload absence with readable failure messages.
- Do not build: penetration-test claims, exploit tooling against anything but the local test app, tests that call external hosts.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Output is flagged for human review; never state that the app "is secure".

## Acceptance (done means)
- [ ] Matrix covers every role × every route/action × same firm and other firm — `LB-SEC-1`
- [ ] Token expiry, tampering, guessing, log and error leakage covered — `LB-SEC-2`
- [ ] Input limits, HTML/script, placeholder injection, no unapproved clauses in output — `LB-SEC-3`
- [ ] Each route has an auth-guard assertion
- [ ] Mutation check on five guards shows tests fail when a guard is removed
- [ ] Format, lint, typecheck, tests and audit pass; any red test listed as a finding
- [ ] `_state/PROGRESS.md` updated; human review flagged

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test or add a workaround.

## Output contract
Verification report: files changed (tests), commands and results, case IDs covered, findings (each with route, role, observed vs expected), new dependencies, assumptions, open questions, human review focus (the entire test file). Propose `test(security): add role matrix and negative tests` and a PR description.

## Stop and ask if
- A route's intended permission is not in the docs.
- A test would need real credentials or a real firm's data.
- You find an endpoint that fetches URLs, takes payments or accepts uploads (out of scope).
