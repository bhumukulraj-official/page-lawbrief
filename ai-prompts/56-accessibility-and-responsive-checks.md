# 56 — Accessibility and responsive checks · LawBrief

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S4, §S12), `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/TEST_EVIDENCE.md` (if present)
**Anchor:** the e2e harness from `12` and `52`.
**Gate:** none
**Human inputs needed:** a human performs and signs the manual keyboard-only pass and the 200% zoom check; the agent does not claim these.
**Produces:** automated axe tests, a recorded manual-pass checklist in `_state/A11Y_EVIDENCE.md`. Minimal fixes go to a follow-up `90` run unless trivial and listed.

## Role
You are an accessibility engineer verifying LawBrief's authenticated screens against WCAG 2.2 AA.

## Context
- Key screens: sign-in, template view/blocker (F1), interview form with field errors (F2), draft detail with warnings and failed state (F3), review queue, comparison and decision forms (F4), export status/failed/ready with downloads (F5).
- Rules (`02-STANDARDS.md §S4`): keyboard-only operation, visible focus, contrast 4.5:1 and 3:1, labelled fields, error text with suggestion, announced status messages, 24×24 px targets, reflow at 320 px and 200% zoom, no colour-only cues (the draft comparison uses text markers), reduced motion, paste allowed at sign-in.
- Low-end Android on slow networks is the buyer baseline: record bundle size and layout shift.
- No public pages exist; all checks run behind login with synthetic users.
- Evidence format: command, screen, state, result, timestamp, reviewer (`02-STANDARDS.md §S7`).

## Task
Add an automated axe-core run over each key screen in each state it has (empty, loading, error, populated, not-allowed) and over the comparison screen with a real difference. Add assertions for: every input has an accessible name; error summary links to fields; live-region text on render, approval and export state changes; focus after form error and after navigation; no horizontal scroll at 320 px; target sizes. Write a manual checklist file with steps for keyboard-only pass, 200% zoom, 320 px layout, screen-reader spot check of the review screen and a reduced-motion check, each marked `NOT RUN` until a human performs it. Record bundle size and CLS from a throttled mobile profile for the interview and review screens.

## Process
1. **Explore (read-only):** list screens and states from `38`.
2. **Plan:** at most 6 bullets (tool, screens, states, thresholds).
3. **Tests first:** write the axe and assertion tests, run them, record failures as findings.
4. **Implement:** tests and the checklist file only. Fixes for findings: stop and route to `90`, unless a one-line label fix is trivial and listed in the report.
5. **Verify:** format, lint, typecheck, run the a11y suite, audit.
6. **Self-review:** list any non-test file touched.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: query by role and label, test names with the screen and state.
- Standards: `§S4` (all items above), `§S12` (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 defaults), `§S2 Test integrity`.
- **Anti-cheating:** no disabling axe rules to get green without a written reason approved by a human, no `skip`/`only`, no mocking the page under test, no deleted tests. Record violations honestly.
- Do not build: a redesign, a new design system, dark mode, localisation.
- No new dependency unless the plan names it. Stop and ask with name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Do not claim WCAG conformance. Record what was checked and the result.

## Acceptance (done means)
- [ ] axe run passes (or violations are recorded) on every key screen and state
- [ ] Focus, label, live-region and 320 px assertions pass
- [ ] Manual checklist file created, every unperformed step `NOT RUN`
- [ ] Bundle size and CLS recorded with the command and profile
- [ ] Format, lint, typecheck, tests and audit pass; no existing test changed
- [ ] `_state/PROGRESS.md` and `_state/TEST_EVIDENCE.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop or disable rules.

## Output contract
Verification report: files changed, commands and results, violations by screen, new dependencies, assumptions, open questions, human review focus (the manual checklist and any disabled rule). Propose `test(a11y): add axe checks and manual checklist` and a PR description.

## Stop and ask if
- Violations need a design change the owner has not approved.
- A screen cannot be reached by test without a product change.
- A rule is proposed to be disabled.
