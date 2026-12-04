# 72 — Handover documentation · LawBrief

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `63`, `70`, `71` and the code is final for the release
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S13, §S8), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/DEPENDENCY_AUDIT.md`, `ai-prompts/_state/DATA_INVENTORY.md`, `ai-prompts/_state/TEST_EVIDENCE.md`, `ai-prompts/_state/RESTORE_EVIDENCE.md`
**Anchor:** none
**Gate:** none. Unknown facts are written as "not supplied", not guessed.
**Human inputs needed (human-only):** production URL, support contact, final retention decisions, signatory name. The agent leaves them blank.
**Produces:** new files in `docs/handover/` (for example `AS_BUILT.md`, `DATA_INVENTORY.md`, `SECRETS_AND_ROTATION.md`, `LIMITATIONS.md`), `CHANGELOG.md`, README corrections. Existing `docs/` files and `internal-files/` are not edited; proposed edits are written as text for the human.

## Role
You are a technical writer documenting what LawBrief actually is, from the final code, facts only.

## Context
- `docs/handover/HANDOVER.md` lists what must be delivered: source repository and licence/IP terms, F1–F5 workflow evidence, staging application, database schema and migrations with a tested isolated restore, private draft/export storage with access policy and retention, providers and credentials (client-owned hosting/storage billing, rotated secrets, no eSign or legal-research provider), operational transfer (commands, backup owner, monitoring, incident runbook), final acceptance (named signatory).
- Source and access transfer procedure: source, lockfile, `.env.example`, migrations, template/question/export versions, approved fonts, synthetic fixtures, DOCX/PDF/manifest samples, known limitations. Invite the client into its own hosting/storage; rotate temporary secrets; remove developer access only after the client verifies drafting, review, export and restore.
- Truthful wording: "proposed LawBrief controlled legal-draft pilot for one firm/template" until real evidence and acceptance exist. Do not call it built, legally approved or delivered.
- `02-STANDARDS.md §S13`: README with real commands; architecture as built; ADR for any approved deviation; handover pack with runbook, env and secrets with rotation, data inventory and processors, dependency and licence list, known limitations, open items.
- A public case study needs explicit consent, scrubbed facts and real links; the private handover bundle is not published.

## Task
Write from the code and evidence, not from the planning docs: (1) as-built architecture: modules, routes, tables, jobs, storage, env names; (2) data inventory and processors from `_state/DATA_INVENTORY.md`; (3) the final secrets list with rotation steps and who rotates; (4) dependency and licence list from `_state/DEPENDENCY_AUDIT.md`; (5) known limitations and open items, including every still-open LB-ID and every `NOT RUN` evidence row; (6) the list of ADRs for approved deviations (write each as Status, Context, Decision, Consequences); (7) `CHANGELOG.md` in Keep a Changelog 1.1.0 format with a `0.x` entry; (8) README corrections so every command works; (9) a sanitised evidence pack index pointing to the evidence files; (10) a proposed-edits text for `docs/handover/HANDOVER.md`, written as a patch for the human to apply.

## Process
1. **Explore (read-only):** read the code tree, routes, schema, scripts, evidence files and deploy steps.
2. **Plan:** at most 6 bullets (files, sources, blanks). Ask if a fact cannot be found.
3. **Tests first:** not applicable. Every command written in the docs is executed once; paste real output into the report.
4. **Implement:** write the files. Mark any item the code does not support as `NOT BUILT`.
5. **Verify:** README commands run; every route listed exists; every env name matches `.env.example`.
6. **Self-review:** remove marketing language, legal claims and any statement not backed by code or evidence.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short, factual, tables over prose.
- Standards: `§S13`, `§S3` (inventory, processors), `§S8` (SemVer `0.x` until the signatory accepts), `§S1 Secrets` (names only).
- Do not state that the product is compliant, secure, enforceable or legally approved. Do not mark delivery, payment or acceptance as done.
- Do not build: new features, new tests (report gaps instead).
- No new dependency. Never edit, skip, delete or loosen a test.
- No secrets, real client facts or real URLs unless the human supplied them for the file.
- Do not edit existing `docs/` files or `internal-files/`.

## Acceptance (done means)
- [ ] Each document statement is traceable to code, config or an evidence file
- [ ] All README and runbook commands were executed and work
- [ ] Open decisions and `NOT RUN` evidence listed under limitations
- [ ] Data inventory, processors, secrets, dependencies and licences present
- [ ] `CHANGELOG.md` created; ADRs recorded for deviations
- [ ] Proposed `HANDOVER.md` edits provided as text only
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a fact cannot be confirmed after 3 attempts, write "not supplied" and list it as an open item. Do not guess.

## Output contract
Verification report: files created, commands executed and output, case IDs referenced, new dependencies (none), assumptions, open questions, human review focus (limitations and secrets sections). Propose `docs: add as-built handover pack and changelog`.

## Stop and ask if
- The code differs from the approved docs in a way no ADR records.
- A required fact (support contact, production URL, signatory) is missing, leave it blank and list it.
- A statement would need a legal conclusion.
