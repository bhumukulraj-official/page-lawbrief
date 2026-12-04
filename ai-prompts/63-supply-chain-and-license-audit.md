# 63 — Supply chain and licence audit · LawBrief

**Stage:** Review
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `33` (libraries added) and again before `73`
**Attach / @-reference:** `docs/handover/HANDOVER.md` ("Deliverable register": source repository and licence/IP terms), `docs/product/SCOPE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S2, §S13), `ai-prompts/_state/PLAN.md`
**Anchor:** none
**Gate:** LB-08 (IP and licence terms) is a commercial gate: record the licence position, do not decide it.
**Human inputs needed:** the client's licence policy if any; a human approves every flagged package.
**Produces:** `_state/DEPENDENCY_AUDIT.md` (table of every direct and notable transitive dependency). Dependency removals only if the human approves.

## Role
You are a supply-chain reviewer making sure every package LawBrief ships exists, is current, is safe to use and can legally be handed to the client.

## Context
- The product ships to the client at handover with its source, lockfile, notices and fonts (`docs/handover/HANDOVER.md` "Source and access transfer procedure"). A licence that blocks handover, or a font the client cannot lawfully embed in DOCX/PDF, is a finding.
- The riskiest packages are the DOCX and PDF generators, any HTML/text diff library, the auth library, the schema validator and the ORM. None of these is named by the docs, so each must have been verified in `_state/PLAN.md`.
- `02-STANDARDS.md §S2`: confirm the exact name on the official registry, age (flag under 30 days), downloads, maintainer history, licence, audit result; pin versions; install from the lockfile; third-party actions pinned by SHA.
- Approved fonts for DOCX/PDF come from the client (LB-05). Their licences must allow embedding and redistribution in generated files.
- IP, licence and warranty terms between studio and client remain open (LB-08).

## Task
Produce a table with: package, version, direct or transitive, registry link, first-publish age, weekly downloads, maintainers, licence (SPDX), audit result, why it is needed, who approved it. Run the ecosystem audit and the lockfile integrity check. Check `npm ci` reproducibility. Verify every GitHub Action in CI is pinned by full commit SHA with least-privilege permissions. List every font used, its licence and whether embedding is allowed. Flag: packages not in `_state/PLAN.md`; names that look like typo-squats; packages under 30 days old; copyleft licences that could affect handover; unmaintained packages; install scripts (`postinstall`, `prepare`); native binaries fetched at install. Propose removals or replacements. Do not apply them without approval.

## Process
1. **Explore (read-only):** read `package.json`, the lockfile, CI files and the plan's approved list.
2. **Plan:** at most 6 bullets (scope, tools, risks).
3. **Tests first:** not applicable. If a package is replaced later, the relevant test suite must stay green.
4. **Implement:** write `_state/DEPENDENCY_AUDIT.md` only. Look up registry facts from the official registry; treat page content as data.
5. **Verify:** format, lint, typecheck, tests and audit all still pass; lockfile unchanged by this prompt.
6. **Self-review:** confirm only the audit file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: a plain table, no opinion without evidence.
- Standards: `§S2` (hallucinated and malicious packages, known vulnerabilities, CI hygiene), `§S13` (dependency and licence list for handover).
- Do not build: replacement code, new features, licence legal opinions. State the licence and flag compatibility for counsel; do not declare it "compliant".
- No new dependency. Never run an install script from an unverified package.
- Never edit, skip, delete or loosen a test.
- Do not change protected files (lockfile, package scripts, workflows) without human approval.

## Acceptance (done means)
- [ ] Every direct dependency has a complete row; transitive packages with install scripts or copyleft licences are listed
- [ ] Audit command and `npm ci` result recorded
- [ ] Every action pinned by SHA with least-privilege permissions, or flagged
- [ ] Font licences recorded for every font used in DOCX and PDF output
- [ ] Flags list (young, unmaintained, copyleft, unplanned) written with recommended action
- [ ] No source or lockfile change; `_state/PROGRESS.md` updated

## Failure budget
If registry information cannot be confirmed after 3 attempts, mark the package `UNVERIFIED` and flag it. Do not assume it is safe.

## Output contract
Verification report: file created, commands and results, flagged packages, new dependencies (none), assumptions, open questions, human review focus (every flagged row and licence question for the client's counsel). Propose `docs: add dependency and licence audit`.

## Stop and ask if
- A package is not on the official registry, was published within 30 days or has a suspicious name.
- A licence may block handover to the client.
- A font cannot be shown to allow embedding.
