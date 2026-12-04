# 55 — Test evidence register · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`, `51`, `52`, `53`, `54`. `56` and `57` then fill their own rows in the register the same way (re-run this prompt once more before `73` to refresh every row)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` ("Feature acceptance cases", "State, version and export checks", "Security and operational checks", "Release gate / evidence register"), `docs/handover/HANDOVER.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S9), `ai-prompts/_state/PROGRESS.md`, `ai-prompts/_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** LB-05 (fidelity fixture) and LB-07 (disclaimer, signatory) for the fidelity and handover rows.
**Human inputs needed:** a named reviewer to initial each row; the client lawyer to review the fidelity fixture output. The agent never records a manual result it did not witness.
**Produces:** `_state/TEST_EVIDENCE.md`. The docs' evidence section in `docs/engineering/TESTING_STRATEGY.md` is protected: propose the final table to the human, do not edit it.

## Role
You are a QA lead recording what was actually run for LawBrief, never what was expected.

## Context
- `docs/engineering/TESTING_STRATEGY.md` states every case is currently **NOT RUN** and needs fixture, environment, result, timestamp, reviewer and sanitised evidence.
- Required records: test execution (test ID, fixture ID, environment, result, timestamp, reviewer); review evidence (draft checksum, template/answer versions, comparison result, reviewer decision/reason); export evidence (export ID, manifest, DOCX/PDF checksum, sanitised fidelity result); handover (accepted limitations, retention owner, disclaimer, client signatory).
- Cases: LB-F1-P/F, LB-F2-P/F, LB-F3-P/F, LB-F4-P/F, LB-F5-P/F; derived `LB-STATE-1…4`, `LB-SEC-1…4` as listed in `_state/PROGRESS.md`.
- Release gate: no unresolved critical or high security, unauthorised-export or data-loss defect is accepted; the lawyer/client owner approves F1–F5, template/schema, disclaimer and exclusions.
- Evidence must be sanitised: synthetic fixtures only, no answer text, no tokens.
- `LB-SEC-4` (staging smoke, restore, representative verification) is completed in `70` and `71` and recorded here.

## Task
Run the whole suite (unit, integration, e2e, security, concurrency) and the audit. For each case ID write a row: test names or files, level, fixture ID, environment (local disposable / staging), provider mode (`none — no provider exists`), result (`PASS`, `FAIL`, `NOT RUN`), ISO timestamp, command, and reviewer (blank until a human initials it). Add review-evidence and export-evidence rows from one synthetic matter run: draft checksum, template and answer versions, comparison result, reviewer decision, export ID, manifest, DOCX and PDF checksums, fidelity result (`NOT RUN` until the client reviewer checks it). Add accessibility and performance rows as `NOT RUN` for `56` and `57` to fill, or link their output if they already ran. Add a defects table (ID, severity, case, status). Add the handover row stubs. State for each M-gate whether evidence exists.

## Process
1. **Explore (read-only):** read `_state/PROGRESS.md` and the test names to map cases to tests.
2. **Plan:** at most 6 bullets (commands, environments, fixtures, missing runs).
3. **Tests first:** not applicable (no new product tests). If a case has no test, mark it `NO TEST` and report it for the owning prompt.
4. **Implement:** run each command and paste real result summaries, not fabricated ones. If a run fails, record `FAIL` and the defect.
5. **Verify:** every row has a command and timestamp from a real run; every unrun item says `NOT RUN`.
6. **Self-review:** check no row contains answer text, tokens or real names.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no adjectives.
- Standards: `§S7` (naming and evidence), `§S9` (definition of done), `§S3` (no personal data in evidence).
- Never claim a pass without a recorded run. Never mark a manual check you did not perform. Never mark acceptance, payment or a gate as passed here.
- Do not build: new tests, product fixes, evidence from production or real matters.
- No new dependency. Stop and ask if one seems needed.
- Never edit, skip, delete or loosen an existing test.
- Do not edit `docs/engineering/TESTING_STRATEGY.md`.

## Acceptance (done means)
- [ ] All 18 case IDs have a row with real result or `NOT RUN` / `NO TEST`
- [ ] Review-evidence and export-evidence rows filled from one real synthetic run
- [ ] Defects table lists every failure with severity
- [ ] Fidelity, keyboard, restore and staging rows show `NOT RUN` where not done
- [ ] Reviewer column left for a human; no row contains personal data
- [ ] `_state/PROGRESS.md` statuses match the register

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop or edit a result to make it look better.

## Output contract
Verification report: file created, commands run with results, case counts by result, defects, new dependencies (none), assumptions, open questions, human review focus (every `PASS` row and every `NOT RUN`). Propose `docs: record test evidence register` and a PR description. Propose, as text only, the table the human may paste into `docs/engineering/TESTING_STRATEGY.md`.

## Stop and ask if
- A test cannot run in the environment.
- A case has no owning test.
- A critical or high defect is open (the release gate fails).
