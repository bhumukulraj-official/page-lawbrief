# Product requirements — LawBrief

Status: proposed for client confirmation. Budget envelope: ₹31,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Lawyers spend paid time assembling simple first drafts. The pilot must generate one controlled draft from one approved template, then prove lawyer review, version comparison and controlled export. It must not add clauses or imply legal advice.

## Users and intended result

- **Drafter/operator:** starts the interview, enters facts, generates draft versions and requests review; cannot approve/export.
- **Lawyer/reviewer:** compares the exact draft, requests changes or approves it, and exports DOCX/PDF after approval.
- **Worker/service:** renders DOCX/PDF/manifests; cannot approve or alter inputs.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Offer one client-approved agreement template version with placeholders mapped to the guided question schema.
2. **F2:** Collect required facts through guided questions with validation and an answer version.
3. **F3:** Fill the approved template into an immutable, checksummed draft version and warn on empty required fields; never add clauses.
4. **F4:** Let the lawyer compare draft versions, request changes or approve the exact current draft; any later change invalidates approval.
5. **F5:** Export editable DOCX and PDF only after approval, with an export manifest recording export ID, draft checksum, template/answer versions, reviewer and timestamp.

## Main user journey

The drafter answers the guided questions and generates a draft. The lawyer compares it with any prior version, requests changes or approves the exact checksum. Only the assigned lawyer can export the approved draft to DOCX/PDF, and the manifest proves what was exported. A failed render/export stays visible for retry. A rejected or stale draft cannot be exported, and any answer/template change after approval requires a new draft and re-review.

Domain lifecycle proposal: `started → facts_complete → draft_generated → counsel_reviewed → exported`.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove empty required facts, rejected review, stale version, unauthorized export, render failure and export failure before go-live.
- Prove DOCX/PDF match the approved draft and manifest, and that changing an answer after approval invalidates the approval.
- No unsupported claims of legal validity, enforceability, jurisdiction completeness, legal advice or time saved. Agree export fidelity and acceptance using client-approved synthetic matters before sign-off.

## Dependencies and launch constraints

- The client supplies template content/version owner, question schema/required behavior, reviewer roles, retention, export fidelity and jurisdiction/disclaimer wording (`PILOT_SPEC.md` §3).
- Only the approved template with answers filled is exported. No clauses are added. Output is clearly marked legal draft, not legal advice.
- All legal forms, jurisdiction-complete contracts, legal consultation, execution/eSign and autonomous legal drafting are excluded.

## Non-functional baseline

Use HTTPS, server-side secrets, secure sessions, firm-scoped authorization, private file storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable interview/review screens. Baseline workload is one firm and one template, not a multi-tenant legal platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. LB-01 through LB-05 and LB-07 are unresolved build/acceptance blockers; LB-08 is a commercial gate. LB-06 records the resolved decision to include lawyer review/approval and the export manifest at ₹31,000.
