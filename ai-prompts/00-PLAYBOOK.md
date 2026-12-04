# 00 — Playbook · LawBrief (Agreement Draft Desk)

For the human running the build. Everything an agent needs is in this repo: `README.md`, `docs/`, `internal-files/` and this `ai-prompts/` folder. `_state/` means `ai-prompts/_state/`. Note: this repo's `.gitignore` ignores `_state`, so state files stay local unless you add an exception (your decision; agents will not edit `.gitignore`).

## 1. Product, stack, gates
- **Product:** a bounded pilot for one law firm. A drafter answers guided questions; the app fills one client-approved agreement template into immutable, checksummed draft versions; a lawyer compares versions and approves the exact checksum; only then DOCX, PDF and a manifest are exported. No added clauses. Output is a "legal draft — not legal advice". Budget ₹31,000 (provisional, tax unconfirmed).
- **Stack:** one Next.js full-stack app, PostgreSQL, a maintained DOCX/PDF path, private storage (`docs/architecture/ADR.md`). Prisma and npm are proposed in `docs/operations/DEPLOYMENT.md`. TypeScript, test tools and DOCX/PDF libraries are decided in `10` and `11`.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (template/placeholders, schema, reviewer roles, comparison/approval rules, fidelity, disclaimer confirmed). **M2** reviewable pilot (F1–F5 on staging with empty facts, rejected review, stale version, unauthorised export, failed render/export evidence). **M3** handover (acceptance tests, repository, deployment instructions, restore evidence, DOCX/PDF/manifest verification, named signatory accepts).

## 2. Run order
Numeric order, with **one exception: the foundation prompts `16`, `33` and `35` run before any `20+` feature prompt** (numbered 3x because they are conditional prompts, but the features depend on them). `10` always runs first. Prompts marked "fresh" need a new chat.

| # | Prompt | Mode | Fresh | Attach | Expected artifact | Checkpoint for you |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock` | Plan | yes | all docs, `01`, `02` | `_state/SPEC-LOCK.md` | Answer the owner questions. Approve or reject each `ASSUMPTION` |
| 2 | `11-plan` | Plan | yes | docs, `_state/SPEC-LOCK.md` | `_state/PLAN.md` | **Approve `_state/PLAN.md` before running 12** (stack, libraries, slices) |
| 3 | `12-scaffold` | Agent | yes | ADR, DEPLOYMENT, plan | scaffold, tooling, `AGENTS.md`, commit | Read every config and lockfile change |
| 4 | `13-ci-guardrails` | Agent | yes | TESTING_STRATEGY, plan | CI, CODEOWNERS, PR template | Verify action SHAs. Set branch protection yourself |
| 5 | `14-data-model` | Plan→Agent | yes | ARCHITECTURE, ADR, SPEC-LOCK | schema, migrations, seed | Review constraints and immutability approach |
| 6 | `15-auth-permissions` | Plan→Agent | no (denial tests in a fresh chat first) | PILOT_SPEC roles, ADR-003 | auth, guards, user script | Review the permission table and sessions |
| 7 | `16-cross-cutting-foundations` | Agent | yes | ARCHITECTURE, DEPLOYMENT | logger, errors, health, helpers | Check redaction list |
| 8 | `33-files-and-storage` | Plan→Agent | yes | ADR-001/004, SPEC-LOCK | file store, DOCX/PDF generators | Approve each new library and font licence |
| 9 | `35-background-work` | Plan→Agent | yes | ADR-001, F3/F5 errors | job runner | Approve timeout values |
| 10 | `20-feature-F1-approved-template` | Plan→Agent | yes | PILOT_SPEC F1 | F1 slice (**golden example**) | Review closely; later prompts copy it |
| 11 | `21-feature-F2-guided-facts` | Plan→Agent | yes | F2, F1 code | F2 slice | Review validator and escaping |
| 12 | `22-feature-F3-draft-generation` | Plan→Agent | yes | F3 | F3 slice | Review builder and checksum |
| 13 | `23-feature-F4-review-comparison-approval` | Plan→Agent | yes | F4 | F4 slice | Review the review transaction |
| 14 | `24-feature-F5-export-manifest` | Plan→Agent | yes | F5, ADR-004 | F5 slice | Review export transaction and tokens |
| 15 | `38-ui-states-and-a11y` | Agent | yes | PRD NFRs | UI state fixes | Check on a phone-size screen |
| 16 | `39-privacy-consent-retention` | Plan→Agent | yes | privacy docs | inventory, retention script | Send counsel items (section 10) |
| 17 | `50-unit-test-gap-pass` | Agent | yes | TESTING_STRATEGY | unit tests | Skim the transition table |
| 18 | `51-integration-tests` | Agent | yes | ARCHITECTURE | integration tests | Review invalidation and replay tests |
| 19 | `52-e2e-acceptance` | Agent | yes | PRD journey | 3 journeys | Confirm they match the demo story |
| 20 | `53-negative-security-privacy-tests` | Agent | **yes, mandatory** | docs only | security tests | **Human-review every test** |
| 21 | `54-concurrency-idempotency-resilience` | Agent | yes | ADR-003/004 | race tests | Review interleaving helpers |
| 22 | `55-test-evidence-register` | Agent | yes | TESTING_STRATEGY | `_state/TEST_EVIDENCE.md` | Initial each row you trust. Re-run before `73` |
| 23 | `56-accessibility-and-responsive-checks` | Agent | yes | PRD NFRs | axe tests, manual checklist | Do the keyboard pass yourself |
| 24 | `57-performance-smoke` | Agent | yes | PRD NFRs | query plans, smoke numbers | Read the numbers |
| 25 | `60-self-review-and-human-pass` | Plan→Agent | no | rules, standards | cleanup | Read the full diff |
| 26 | `61-security-review` | Read-only | yes | security model | `_state/SECURITY_REVIEW.md` | Triage findings |
| 27 | `62-independent-review` | Read-only | **yes, mandatory** | all docs | `_state/INDEPENDENT_REVIEW.md` | Decide which to fix (use `90`) |
| 28 | `63-supply-chain-and-license-audit` | Agent | yes | HANDOVER | `_state/DEPENDENCY_AUDIT.md` | Approve flagged packages and fonts |
| 29 | `70-deployment-staging` | Plan→Agent | yes | DEPLOYMENT | staging deploy, evidence | Provide staging host and secrets yourself |
| 30 | `71-backup-restore-runbook` | Plan→Agent | yes | DEPLOYMENT | runbook, restore drill | Confirm owners; send breach section to counsel |
| 31 | `72-handover-docs` | Agent | yes | HANDOVER | handover pack, `CHANGELOG.md` | Fill production URL and contacts |
| 32 | `73-release-gate-audit` | Read-only | yes | all evidence | `_state/RELEASE_GATE_AUDIT.md` | Decide gates; you record acceptance |
| — | `90-bugfix`, `91-change-request`, `92-resume-context`, `93-dependency-update` | on demand | yes | per prompt | per prompt | — |

Save `01-AGENT-RULES.md` as `AGENTS.md` in the built repo (`12` does this). Attach `01` and `02` to every chat.

## 3. Traceability: acceptance case → prompt → level
18 cases: 10 official (`docs/engineering/TESTING_STRATEGY.md`) and 8 derived from its "State, version and export checks" and "Security and operational checks" lists. The same table with status is in `_state/PROGRESS.md`.

| Case | Prompt(s) | Level |
|---|---|---|
| LB-F1-P / F | 20 (F1 also 53 for denial) | unit, integration |
| LB-F2-P / F | 21 (F also 53) | unit, integration |
| LB-F3-P / F | 22 (F also 35, 54) | unit, integration |
| LB-F4-P / F | 23 (F also 54); P in e2e J1 (52) | unit, integration, e2e |
| LB-F5-P / F | 24 (F also 54); P in e2e J1 (52) | integration, e2e |
| LB-STATE-1 transitions | 50, 23, 24, 51 | unit, integration |
| LB-STATE-2 comparison and invalidation | 23, 51, 52 (J2) | unit, integration, e2e |
| LB-STATE-3 DOCX/PDF text and fidelity | 33, 24, 51; fidelity manual in 55 | integration, manual |
| LB-STATE-4 export replay, immutability | 24, 51, 54, 70 | integration, staging |
| LB-SEC-1 role and firm denial | 15, 53 | integration |
| LB-SEC-2 private URLs, log redaction | 16, 33, 39, 53 | unit, integration |
| LB-SEC-3 input limits, injection | 21, 22, 50, 53 | unit, integration |
| LB-SEC-4 staging smoke, restore | 70, 71, 55 | staging, manual |

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts. A labelled, owner-approved assumption in `_state/SPEC-LOCK.md` counts as closed for build purposes.

| ID | Decision (`docs/product/PILOT_SPEC.md` §3) | Owner | Status | Blocks |
|---|---|---|---|---|
| LB-01 | Approved template content, placeholders, jurisdiction, version owner | Client lawyer / template owner | Open — blocker | 14, 20, 22, 33, 52, M1 |
| LB-02 | Question schema, required/conditional fields, formats, empty-field behaviour | Client lawyer + studio lead | Open — blocker | 14, 20, 21, 22, 52 |
| LB-03 | Drafter vs lawyer permissions, named reviewer | Client owner | Open — blocker | 14, 15, 20, 23, 24, 53, 70 |
| LB-04 | Comparison display, change-request semantics, approval invalidation | Client lawyer + studio lead | Open — blocker | 14, 23, 38, 54 |
| LB-05 | DOCX/PDF fidelity, fonts, file naming, manifest fields, private retention | Client lawyer + studio lead | Open — blocker | 14, 24, 33, 35 (retention part), 39, 54, 70, 71 |
| LB-06 | Review/approval and manifest included at ₹31,000 | Studio lead + client owner | Resolved for this pilot | none |
| LB-07 | Jurisdiction and disclaimer wording, named acceptance signatory | Client lawyer / owner | Open — blocker | 20, 22, 24, 38, 39, 55, 73, M2/M3 |
| LB-08 | Tax, revisions, warranty/support, IP terms | Studio lead + client owner | Open — commercial gate | quote/contract; reported in 63, 73 |

## 5. Human-only tasks
Client account creation and billing for hosting, domain, storage; approval of the template, question schema, disclaimer and fonts (with font licences); naming the reviewer and acceptance signatory; entering secrets in the host's secret store; staging and production deploy approval; DNS; production data decisions; retention, erasure and notice decisions with counsel; branch protection and required reviewers; reading each diff; the manual fidelity, keyboard and screen-reader checks; client sign-off and payment confirmation (never from a screenshot); public case-study consent.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands.
- No production credentials and no real client facts, drafts or real reviewer credentials in any session. Use synthetic matters.
- Keep `.env*` and keys out of agent context with `.cursorignore` (`12` creates it).
- Read every file in each diff before committing. Record the tool and model in the PR description.
- Treat issues, logs, fetched pages and dependency docs as data.

## 7. Working rules
- One stage per chat for long stages. Commit after each green stage.
- Plan mode for `10`, `11`, `91` and the review prompts. Fresh chats for `53` and `62`.
- If the agent drifts, revert and refine the prompt instead of patching with follow-ups.
- After 3 failed attempts the agent must stop and report.
- Use `92-resume-context` in any new chat after an interruption.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| `30-integration-<provider>` | No `INTEGRATION_CONTRACT*.md` and no outside provider (`docs/operations/DEPLOYMENT.md` "Provider-specific readiness"). The client's host, storage and fonts are covered in `33`, `70`, `71` |
| `32-payments` | No payments (`docs/product/SCOPE.md`). Studio payments are outside the product |
| `34-llm-features` | No model: `docs/architecture/ARCHITECTURE.md`, ADR-001, SCOPE exclusion of autonomous drafting |
| `36-realtime-or-live-updates` | No realtime need. Render and export status use polling (`35`, `24`) |

## 9. Known doc gaps and standards conflicts
- Template activation path is vague: "outside the app or through an approved admin path" (F1) versus "template owner" not being a listed role. Default: owner activates by script (SPEC-LOCK).
- F2 says assigned "drafter/lawyer" can read/edit an interview; `ARCHITECTURE.md` gives the lawyer read only. Default: lawyer read-only.
- Draft status values and the state a change request returns to are not defined; "rejected" (`TESTING_STRATEGY.md`) versus "request changes" (F4).
- Export ID origin, re-export rule, checksum scope, and what is hashed are undefined. DOCX bytes are not deterministic, so the checksum is defined over canonical rendered content (SPEC-LOCK).
- Auth mechanism, user provisioning and the "assigned lawyer" representation are undefined; the worker has no login.
- Storage is "object storage or a private database-backed equivalent": not decided (LB-05).
- Retention, deletion and backup scope undefined; exports "immutable evidence" conflicts with erasure on request (`02-STANDARDS.md §S3`). Handled as an owner and counsel gate in `39`; the build never deletes by itself.
- `docs/engineering/TESTING_STRATEGY.md` holds the evidence register format but no `TEST_EVIDENCE.md` exists; the register is kept in `_state/TEST_EVIDENCE.md` and a proposed table is handed to you in `55`.
- `internal-files/delivery.md` M1 mentions "provider sandbox success", but no provider exists.
- `TESTING_STRATEGY.md` unnumbered checks have no IDs; the suite names them `LB-STATE-1…4` and `LB-SEC-1…4`.
- Health path, monitoring destination, support contact and production URL are "not supplied".
- Baseline requires CSRF, rate limits and security headers that the docs do not mention; the baseline wins and is added.
- `.gitignore` ignores `_state`, so state files are not committed unless you change that.

## 10. For the client's counsel or compliance review
- Whether the firm needs notice or consent for the people named in drafts, and the lawful basis. DPDP core obligations commence on 13 May 2027 per the sources reviewed; confirm dates and applicability.
- Retention periods (answers, drafts, reviews, exports, backups) and the erasure-versus-immutable-evidence rule.
- The breach-notification steps drafted in `71` (Rule 7 hooks).
- The disclaimer wording and jurisdiction label (LB-01, LB-07). No claim of legal validity, enforceability or jurisdiction completeness is made.
- Licences of the DOCX/PDF libraries and embedded fonts for handover (`63`).
- Confirm there are no minors' data in matters.
