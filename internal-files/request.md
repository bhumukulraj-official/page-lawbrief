# Request — LawBrief

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `page-lawbrief`
- Source pack: `nestlancer-documentation/projects/39-lawbrief`
- Request category: `webDevelopment`
- Intended buyer: Law Firm / LegalTech

## Title
LawBrief - Agreement Draft Desk

## What was asked
Lawyers charge ₹2000 for simple drafts. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
fill one approved agreement template through guided questions, generate checksummed draft versions, obtain lawyer approval, then export DOCX/PDF with a manifest. No added clauses.

## Requirements
- **F1:** One client-approved agreement template version with placeholders mapped to the question schema.
- **F2:** Guided fact collection with required/conditional validation and versioned answers.
- **F3:** Immutable, checksummed draft generation from the approved template, with empty-field warnings and no added clauses.
- **F4:** Lawyer review/comparison, change requests and approval bound to the exact draft checksum; later changes invalidate approval.
- **F5:** Lawyer-only DOCX/PDF export after approval, with a private export manifest recording export ID, draft checksum, template/answer versions, reviewer and timestamp.

## Budget the request would carry
- Proposed: ₹31,000
- Same amount in paise for `POST /requests`: 3100000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
