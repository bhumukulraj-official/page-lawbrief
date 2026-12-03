# Pilot specification — LawBrief

Status: **Proposed for client confirmation**. Price: **₹31,000**. Buyer: Law Firm / LegalTech. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Lawyers spend paid time assembling simple first drafts. The buyer is a law firm or LegalTech operator. The buyer pays the studio **₹31,000**; tax treatment is unconfirmed. The client pays hosting and other provider fees directly.

### Current workflow and cost baseline

Today lawyers copy an earlier agreement, replace party/commercial facts and circulate drafts for review, with version history spread across email and file names. Cost sits in paid drafting/review time, repeated corrections and version risk. Before M1, confirm drafts per month, assembly/review minutes, review rounds and the approved template owner; no legal-time saving or outcome is claimed.

### Jobs to be done

1. Offer one client-approved agreement template and collect required facts through guided questions.
2. Generate a versioned draft from the approved template with no added clauses.
3. Let a lawyer compare draft versions, request changes or approve the exact draft.
4. Export editable DOCX and PDF only after approval, with a manifest recording template version, answers, reviewer and timestamp.

### Client-showable outcome

The client can show a controlled legal-draft workflow: the generated document uses only the approved template, a rejected/stale draft cannot be exported, and every exported file has a manifest tying it to the exact answer set, template version, reviewer and timestamp. The output remains a legal draft, not legal advice.

### Constraints and assumptions

- One firm, one approved agreement template, one guided interview, one draft/matter at a time and one production environment. No all-forms library, jurisdiction-complete contracts, legal consultation, execution/eSign or autonomous legal advice.
- The software fills the approved template and does not add clauses. Empty required facts block generation or are explicitly marked per the approved rule.
- The client supplies template content/version owner, question schema/required behavior, lawyer reviewer, retention, export fidelity requirements and jurisdiction/disclaimer wording.
- Success means F1–F5 pass, rejected/stale drafts cannot be exported, DOCX/PDF match the approved draft and manifest, and the named lawyer/client signatory accepts the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Drafter/operator:** starts an interview, enters facts, generates drafts, views comparison and requests/records changes; cannot approve or export a draft for legal use.
- **Lawyer/reviewer:** reviews the exact draft version, requests changes or approves it, and exports DOCX/PDF after approval.
- **Worker/service:** renders DOCX/PDF and manifests from approved inputs; cannot approve a draft or alter answers/template.
- **Anonymous/public:** no access and no public signup.

### F1 — Offer one approved agreement template

- **Actor:** Drafter reads; lawyer/client template owner approves the source template outside the app or through an approved admin path.
- **Input:** template ID/version, jurisdiction/label and approved content with placeholders.
- **Output:** the single approved template shown for the interview.
- **Validation:** only the client-approved version is active; placeholders must map to the question schema; template content is versioned and immutable once used.
- **Empty state:** no approved template means the interview cannot start and shows a configuration blocker, not a sample legal clause.
- **Error state:** missing placeholder mapping or unapproved template version blocks generation with a visible error.
- **Permission failure:** drafter/worker cannot edit or activate the approved template; anonymous access is denied.

### F2 — Collect required facts through guided questions

- **Actor:** Drafter/operator.
- **Input:** answers to the approved question schema, including parties, dates, amounts and other template fields.
- **Output:** saved `Interview` with answer versions and completion status.
- **Validation:** required fields, types, length limits, date/amount formats and conditional questions; answers are escaped before rendering.
- **Empty state:** a new interview shows no answers and cannot generate a complete draft.
- **Error state:** invalid/missing required answers preserve entered values and identify the exact fields; no silent placeholder is invented.
- **Permission failure:** only the assigned drafter/lawyer can read/edit the interview; cross-firm access is denied.

### F3 — Generate a versioned draft and warn on empty fields

- **Actor:** Drafter requests; worker renders.
- **Input:** interview answers and the active approved template version.
- **Output:** immutable `Draft` version with rendered text/object key, answer snapshot, template version and warning list.
- **Validation:** required-answer check; placeholder allowlist; no added clauses; output is labelled “legal draft — not legal advice”.
- **Empty state:** no answers or no template produces no draft and a clear blocker.
- **Error state:** render failure leaves the interview intact and the draft `failed`/retryable; no partial file is presented as a valid draft.
- **Permission failure:** worker cannot change answers/template; anonymous/cross-firm generation is denied.

### F4 — Lawyer review, comparison and approval

- **Actor:** Lawyer/reviewer.
- **Input:** exact draft version, optional comparison against a prior version, approve or request changes with comments.
- **Output:** `Review` record and draft status `counsel_reviewed` only on approval; change request returns the draft to the drafter.
- **Validation:** the reviewed version must be current and unapproved; comparison shows answer/template changes; approval is bound to a checksum of the rendered draft.
- **Empty state:** no draft awaiting review shows an empty queue.
- **Error state:** stale draft, changed answers or changed template invalidates the review and requires regeneration/re-review.
- **Permission failure:** drafter/worker cannot approve; a lawyer cannot review another firm's draft.

### F5 — Export DOCX/PDF with manifest

- **Actor:** Lawyer/reviewer.
- **Input:** approved draft version and export action.
- **Output:** editable DOCX, PDF and `ExportManifest` with draft checksum, template version, answer snapshot/version, reviewer, timestamp and export ID.
- **Validation:** approval and checksum must match the current draft; DOCX/PDF rendering must complete; files are private and authorized.
- **Empty state:** no approved draft means export is unavailable.
- **Error state:** render/storage failure leaves the draft approved but export `failed` and retryable; retrying the same export ID does not create a different manifest.
- **Permission failure:** drafter/worker/anonymous and cross-firm export are denied; an unapproved or stale draft cannot be exported.

### State and action rules

`started → facts_complete → draft_generated → counsel_reviewed → exported`

- Required answers complete: `started → facts_complete`; edits to answers return the interview to `started` for affected drafts.
- Successful generation: `facts_complete → draft_generated`; failed generation leaves no valid draft and is retryable.
- Lawyer approval: `draft_generated → counsel_reviewed`; change request returns to the drafter and requires a new draft version.
- Successful DOCX/PDF/manifest export: `counsel_reviewed → exported`; failed export leaves `counsel_reviewed` and a retryable export record.
- Any answer/template/draft change after approval invalidates the approval and returns the matter to `started` or `draft_generated` after regeneration; old exports remain immutable evidence.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| LB-01 | Approved template content, placeholders, jurisdiction and version owner | Client lawyer/template owner | **Open — blocker** | Blocks F1/F3/F5 and M1 |
| LB-02 | Question schema, required/conditional fields, date/amount formats and empty-field behavior | Client lawyer + Studio lead | **Open — blocker** | Blocks F2/F3 |
| LB-03 | Drafter versus lawyer/reviewer permissions and named reviewer | Client owner | **Open — blocker** | Blocks F4/F5 |
| LB-04 | Draft comparison display, change-request semantics and approval invalidation | Client lawyer + Studio lead | **Open — blocker** | Blocks F4 |
| LB-05 | DOCX/PDF fidelity, fonts, file naming, manifest fields and private retention | Client lawyer + Studio lead | **Open — blocker** | Blocks F5 |
| LB-06 | Lawyer review/approval and export manifest are included at ₹31,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; more templates/eSign remain excluded |
| LB-07 | Jurisdiction/disclaimer wording and named acceptance signatory | Client lawyer/owner | **Open — blocker** | Blocks M2/M3 |
| LB-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved template, schema, reviewer, fidelity, disclaimer and acceptance-owner items must be closed before a development prompt is treated as build-ready.
