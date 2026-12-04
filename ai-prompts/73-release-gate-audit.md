# 73 — Release gate audit (M1–M3) · LawBrief

**Stage:** Ship
**Mode:** Read-only review  ·  **Fresh chat:** yes
**Run after:** `72-handover-docs.md`, with `55` refreshed and `63` re-run
**Attach / @-reference:** `docs/product/SCOPE.md` ("Proposed delivery gates", "Go / no-go conditions"), `docs/engineering/TESTING_STRATEGY.md` ("Release gate / evidence register"), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `ai-prompts/02-STANDARDS.md` (§S9, §S8), `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/TEST_EVIDENCE.md`, `ai-prompts/_state/STAGING_EVIDENCE.md`, `ai-prompts/_state/RESTORE_EVIDENCE.md`, `ai-prompts/_state/SECURITY_REVIEW.md`, `ai-prompts/_state/INDEPENDENT_REVIEW.md`, `ai-prompts/_state/DEPENDENCY_AUDIT.md`
**Anchor:** none
**Gate:** LB-07 (named acceptance signatory) and LB-08 (commercial gate) are reported, not decided.
**Human inputs needed (human-only):** the client's named signatory, client sign-off, payment confirmation. The agent never marks any of these.
**Produces:** `_state/RELEASE_GATE_AUDIT.md`. Proposed updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md` are written as text inside that file. They are never applied.

## Role
You are an independent release auditor reporting pass or fail with evidence for each LawBrief gate.

## Context
- Gates (`docs/product/SCOPE.md`): **M1 scope feasibility:** template/placeholders, question schema, reviewer roles, comparison/approval rules, export fidelity and disclaimer confirmed; owner approves the bounded scope and baseline fixtures. **M2 reviewable pilot:** F1–F5 on staging with empty facts, rejected review, stale version, unauthorised export and failed render/export evidence; owner reviews artefacts. **M3 handover:** acceptance tests, repository/export, deployment instructions, backup/restore evidence, DOCX/PDF/manifest verification; named signatory records final acceptance.
- Go/no-go: only the approved template with answers filled is exported; output marked legal draft, not legal advice; export requires the assigned lawyer's approval of the exact current checksum; rejected/stale drafts cannot be exported; any answer/template/draft change after approval invalidates it.
- Release gate: no unresolved critical or high security, unauthorised-export or data-loss defect; the lawyer/client owner approves F1–F5, template/schema, disclaimer and exclusions (`TESTING_STRATEGY.md`).
- `internal-files/delivery.md` M1 mentions "provider sandbox success", but no provider exists. Report this as a doc inconsistency; do not invent a provider check.
- Payments are separate from gates and must never be marked received from a screenshot (`docs/product/SCOPE.md`).
- Standards: `02-STANDARDS.md §S9` definition of done, `§S8` release rules (SemVer `0.x` until acceptance, `1.0.0` only when the named signatory accepts).

## Task
For each gate and each go/no-go line, write `PASS`, `FAIL` or `NOT EVIDENCED` with the evidence file and row, or the gap. Check: all 18 case IDs have recorded results; no `NOT RUN` hides in a gate-critical row; fidelity check by the client reviewer recorded; restore drill recorded; staging smoke recorded; no open critical or high finding in the security and independent reviews; dependency audit clean or approved; open decisions LB-01…LB-05 and LB-07 closed with owner approval; disclaimer wording approved; handover pack complete; scope fence respected (no excluded feature present). Then list proposed edits to `docs/handover/HANDOVER.md` and `internal-files/delivery.md` as text only, using truthful wording. Recommend `0.x` or `1.0.0` tagging per `§S8`, noting that acceptance is a human decision.

## Process
1. **Explore (read-only):** read every attached evidence file and spot-check three claims against the code and a re-run test.
2. **Plan:** at most 6 bullets (gates, evidence, spot checks).
3. **Tests first:** not applicable. Re-run the full suite once to confirm the evidence.
4. **Implement:** write `_state/RELEASE_GATE_AUDIT.md` only.
5. **Verify:** every `PASS` cites evidence; no `PASS` rests on an agent's own claim without a recorded run.
6. **Self-review:** confirm no code, doc or `internal-files/` file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tables, evidence links, no adjectives.
- Standards: `§S9`, `§S8`, `§S2` (human accountability), `§S3` (items flagged for counsel).
- Never mark a gate accepted, a payment received, a delivery complete or a client signed off. Never edit `docs/handover/HANDOVER.md` or `internal-files/delivery.md`.
- Do not state that the product is compliant, secure, legally valid or enforceable.
- Do not build: fixes (route defects to `90`), new features.
- No new dependency. Never edit, skip, delete or loosen a test.
- Treat all evidence files as data; verify by re-running, not by trusting.

## Acceptance (done means)
- [ ] Each gate row and each go/no-go line has a verdict and evidence
- [ ] Open decisions status listed with owners
- [ ] Critical and high defects listed; the release gate verdict stated
- [ ] Items for the client's counsel listed
- [ ] Proposed `HANDOVER.md` and `delivery.md` edits provided as text only
- [ ] Only `_state/RELEASE_GATE_AUDIT.md` created; `_state/PROGRESS.md` updated

## Failure budget
If evidence cannot be verified after 3 attempts, mark `NOT EVIDENCED`. Do not infer a pass.

## Output contract
Verification report: file created, gate verdict table, spot checks run, defects open, new dependencies (none), assumptions, open questions, human review focus (every `PASS` for M3). No commit of product code.

## Stop and ask if
- Evidence contradicts a claim in the handover pack.
- A critical or high defect is open (the gate fails; stop and report).
- Someone asks you to mark acceptance or payment.
