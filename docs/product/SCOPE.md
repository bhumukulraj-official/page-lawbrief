# Scope and commercial plan — LawBrief

**Proposed bounded pilot, pending client acceptance.** Price: **₹31,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One client-approved agreement template version with placeholders mapped to the question schema.
2. **F2:** Guided fact collection with required/conditional validation and versioned answers.
3. **F3:** Immutable, checksummed draft generation from the approved template, with empty-field warnings and no added clauses.
4. **F4:** Lawyer review/comparison, change requests and approval bound to the exact draft checksum; later changes invalidate approval.
5. **F5:** Lawyer-only DOCX/PDF export after approval, with a private export manifest recording export ID, draft checksum, template/answer versions, reviewer and timestamp.

One firm, one approved template, one guided interview, drafter/lawyer roles and one production environment. Output is a legal draft for lawyer review, not legal advice.

## Explicitly excluded / later phase

All legal forms, jurisdiction-complete contracts, legal consultation, execution/eSign, autonomous legal drafting and added clause libraries. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹6,200 |
| Implement the approved pilot workflow | ₹17,050 |
| Acceptance tests and defect corrections | ₹4,650 |
| Deployment instructions and handover | ₹3,100 |
| **Total** | **₹31,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Template/placeholders, question schema, reviewer roles, comparison/approval rules, export fidelity and disclaimer confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with empty facts, rejected review, stale version, unauthorized export and failed render/export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and DOCX/PDF/manifest verification | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹15,500 on accepted quote/agreement; 50% ₹15,500 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms template, schema and reviewer access. Estimate duration after M1. Extra templates/jurisdictions, clause libraries, client collaboration, eSign or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Only the approved template with answers filled is exported. No clauses are added.
- Output is clearly marked legal draft, not legal advice; no enforceability or jurisdiction-complete claim is made.
- Export requires the assigned lawyer's approval of the exact current draft checksum. Rejected/stale drafts cannot be exported.
- Any answer/template/draft change after approval invalidates the approval and requires re-review.
