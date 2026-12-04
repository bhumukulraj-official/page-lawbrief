# PROGRESS — LawBrief

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `BLOCKED (<LB-ID>)`, `DONE`. Case results: `NOT RUN`, `PASS`, `FAIL`, `NO TEST`. A case is `PASS` only when a recorded run exists in `_state/TEST_EVIDENCE.md`. `_state/` paths are inside `ai-prompts/`.

## Prompts
| Prompt | Stage | Status | Last updated | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | runs before 33, 35 and every 20+ prompt |
| 33-files-and-storage | Build (foundation) | NOT STARTED | | runs before 20 |
| 35-background-work | Build (foundation) | NOT STARTED | | runs before 20 |
| 20-feature-F1-approved-template | Build | NOT STARTED | | golden example |
| 21-feature-F2-guided-facts | Build | NOT STARTED | | |
| 22-feature-F3-draft-generation | Build | NOT STARTED | | |
| 23-feature-F4-review-comparison-approval | Build | NOT STARTED | | |
| 24-feature-F5-export-manifest | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | re-run before 73 |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |
| 90-bugfix | Utility | NOT STARTED | | on demand |
| 91-change-request | Utility | NOT STARTED | | on demand |
| 92-resume-context | Utility | NOT STARTED | | on demand |
| 93-dependency-update | Utility | NOT STARTED | | on demand |

## Acceptance cases
Official IDs come from `docs/engineering/TESTING_STRATEGY.md`. The derived IDs below name the unnumbered checks in that file's "State, version and export checks" and "Security and operational checks" lists.

| Case | What it proves | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| LB-F1-P | One approved template version used; placeholders map to schema | 20 | unit, integration | NOT RUN |
| LB-F1-F | No/unapproved template or unmapped placeholder blocks; drafter/worker cannot activate; anonymous denied | 20, 53 | unit, integration | NOT RUN |
| LB-F2-P | Valid answers save with answer version; interview completes | 21 | unit, integration | NOT RUN |
| LB-F2-F | Missing/invalid/overlong/script answers rejected with field errors and preserved input; cross-firm denied | 21, 53 | unit, integration | NOT RUN |
| LB-F3-P | Draft = approved template text + escaped answers; versions, checksum, disclaimer | 22 | unit, integration | NOT RUN |
| LB-F3-F | Empty facts or render failure leaves no valid draft; no added clause; worker cannot alter inputs | 22, 35, 54 | unit, integration | NOT RUN |
| LB-F4-P | Lawyer compares, requests changes or approves exact checksum; reviewer recorded | 23 | unit, integration, e2e | NOT RUN |
| LB-F4-F | Drafter/worker approval, stale/changed inputs, concurrent review rejected; rejected draft not exportable | 23, 54 | integration | NOT RUN |
| LB-F5-P | Assigned lawyer exports DOCX, PDF and manifest; files private | 24 | integration, e2e | NOT RUN |
| LB-F5-F | Unapproved/stale/cross-firm export denied; failure leaves retryable export; same export ID cannot substitute content | 24, 54 | integration | NOT RUN |
| LB-STATE-1 | Every transition in PILOT_SPEC "State and action rules", incl. change request, edit after approval, failed render, failed export | 50, 23, 24, 51 | unit, integration | NOT RUN |
| LB-STATE-2 | Two drafts with a controlled answer change: comparison identifies it, first approval invalidated | 23, 51, 52 | unit, integration, e2e | NOT RUN |
| LB-STATE-3 | DOCX and PDF text equal the approved draft; fonts/layout match the client fidelity fixture | 33, 24, 51, 55 | integration, manual | NOT RUN |
| LB-STATE-4 | Retrying the same export ID gives one manifest and content; old exports immutable after a new draft | 24, 51, 54, 70 | integration | NOT RUN |
| LB-SEC-1 | Drafter cannot approve/export; worker cannot approve; anonymous and user A cannot read firm B | 15, 53 | integration | NOT RUN |
| LB-SEC-2 | Private file URLs expire and cannot be guessed; logs and manifests exclude secrets and unneeded answer content | 16, 33, 39, 53 | unit, integration | NOT RUN |
| LB-SEC-3 | Input limits (long answers, bad dates/amounts, HTML/script, placeholder injection); no unapproved clauses in files | 21, 22, 50, 53 | unit, integration | NOT RUN |
| LB-SEC-4 | Staging smoke, backup restore and one representative interview/draft/export verification recorded before M3 | 70, 71, 55 | staging, manual | NOT RUN |

## Decisions and deviations
(empty; build agents append: date, prompt, decision or deviation, approver, ADR link if any)
