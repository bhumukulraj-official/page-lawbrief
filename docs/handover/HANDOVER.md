# Handover — LawBrief

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹31,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for template, facts, versioned draft, lawyer review and DOCX/PDF/manifest |
| Live/staging application | Not deployed | HTTPS URL, drafter/lawyer access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private draft/export storage | Not configured | Access policy, retention and lawyer/drafter-scoped download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no eSign/legal-research provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named lawyer/owner signatory and approval date |

## Product-specific artifacts to verify

- One client-approved agreement template version with placeholders mapped to the question schema; no added clauses.
- Guided required/conditional facts and immutable draft generation with answer/template versions and empty-field warnings.
- Lawyer comparison, change request and approval bound to the exact draft checksum; later changes invalidate approval.
- Lawyer-only DOCX/PDF export after approval, with private manifest recording export ID, checksum, template/answer versions, reviewer and timestamp.
- Permission evidence: drafter/worker/anonymous/cross-firm users cannot approve or export; rejected/stale drafts are blocked.

## Open integration/compliance gates

- LB-01: approved template content, placeholders, jurisdiction and version owner — Client lawyer/template owner — **Open — blocker**.
- LB-02: question schema, required/conditional fields, formats and empty-field behavior — Client lawyer + Studio lead — **Open — blocker**.
- LB-03: drafter versus lawyer/reviewer permissions and named reviewer — Client owner — **Open — blocker**.
- LB-04: comparison display, change-request semantics and approval invalidation — Client lawyer + Studio lead — **Open — blocker**.
- LB-05: DOCX/PDF fidelity, fonts, file naming, manifest fields and private retention — Client lawyer + Studio lead — **Open — blocker**.
- LB-06: lawyer review/approval and export manifest included — Studio lead + Client owner — **Resolved for this pilot**.
- LB-07: jurisdiction/disclaimer wording and named acceptance signatory — Client lawyer/owner — **Open — blocker**.
- LB-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, template/question/export versions, approved fonts, synthetic fixtures, DOCX/PDF/manifest samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies drafting, review, export and restore. Confirm template/answer/draft/review/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, fixture IDs, template/answer/draft/export versions, checksum/fidelity results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed LawBrief controlled legal-draft pilot for one firm/template**. Do not call it built, legally approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed client facts/drafts, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm template/question/reviewer/comparison/export/disclaimer rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
