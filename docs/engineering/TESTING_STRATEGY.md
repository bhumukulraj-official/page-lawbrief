# Testing and acceptance — LawBrief

Status: **cases defined; execution not yet recorded**. Use client-approved synthetic facts and the approved template. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| LB-F1-P / LB-F1-F | Offer approved template | **Pass:** the interview uses the single approved template version and every placeholder maps to the question schema. | **Fail:** no approved template, unapproved version or unmapped placeholder blocks the interview/generation with a clear error; drafter/worker cannot activate a template; anonymous access is denied. |
| LB-F2-P / LB-F2-F | Collect required facts | **Pass:** valid required/conditional answers save with an answer version and complete the interview. | **Fail:** missing required facts, invalid date/amount, overlong text or script content is rejected with field-level errors and preserved input; cross-firm read/edit is denied. |
| LB-F3-P / LB-F3-F | Generate versioned draft | **Pass:** the draft contains only approved template text plus escaped answers, with template/answer versions, checksum and legal-draft disclaimer. | **Fail:** empty required facts or render failure leaves no valid draft; no clause is added; worker cannot alter answers/template; partial files are not shown as valid. |
| LB-F4-P / LB-F4-F | Lawyer review/comparison/approval | **Pass:** the lawyer compares versions, requests changes or approves the exact current checksum; approval and reviewer are recorded. | **Fail:** drafter/worker approval, stale draft, changed answers/template or concurrent review is rejected and requires re-review; a rejected draft cannot be exported. |
| LB-F5-P / LB-F5-F | Export DOCX/PDF + manifest | **Pass:** the assigned lawyer exports editable DOCX and PDF plus a manifest tying export ID, draft checksum, template/answer versions, reviewer and timestamp; files are private. | **Fail:** unapproved/stale/cross-firm export is denied; render/storage failure leaves a retryable failed export and no false file; retrying the same export ID cannot substitute different content. |

## State, version and export checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including change request, answer edit after approval, failed render and failed export.
- Generate two drafts with a controlled answer change and confirm the comparison identifies it and the first approval is invalidated.
- Compare DOCX and PDF text against the approved draft and verify fonts/layout against the client-approved fidelity fixture.
- Retry the same export ID and confirm one logical manifest/content; verify old exports remain immutable after a new draft.

## Security and operational checks

- Drafter cannot approve/export; worker cannot approve; anonymous and user A cannot read firm B interviews/drafts/files.
- Private file URLs expire and cannot be guessed; logs/manifests exclude secrets and unnecessary answer content.
- Input limits cover long answers, malformed dates/amounts, HTML/script and placeholder injection; generated files contain no unapproved clauses.
- Staging smoke, backup restore and one representative interview/draft/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, unauthorized-export or data-loss defect is accepted. The lawyer/client owner approves F1–F5, template/schema, disclaimer and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Review evidence | Draft checksum, template/answer versions, comparison result, reviewer decision/reason |
| Export evidence | Export ID, manifest, DOCX/PDF checksum and sanitized fidelity result |
| Handover | Accepted limitations, retention owner, disclaimer and client signatory |
