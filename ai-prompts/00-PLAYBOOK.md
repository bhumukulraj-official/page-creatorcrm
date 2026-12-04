# 00 — Playbook · CreatorCRM (for the human)

## 1. Product, stack, gates
- **Product:** CreatorCRM, a bounded pilot for one creator/operator: a fixed deal pipeline (F1), deliverables and deadlines (F2), in-app reminders (F3) and a versioned invoice PDF from an approved deal amount (F4). Budget ₹28,500. Nothing is built yet (`README.md`, `docs/product/SCOPE.md`).
- **Stack:** one Next.js full-stack app with server-side domain modules, PostgreSQL, a PDF-rendering library and a worker/runner for reminders (`docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`). TypeScript, Prisma and `npm` are proposals in `docs/operations/DEPLOYMENT.md`, confirmed in `10`.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (F1 inputs, sample data, permissions) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repo, deployment instructions, restore evidence, named signatory).

## 2. Run order
Run one prompt per chat for long stages. Paste the prompt file, attach what it lists. **Exception to numeric order: `16` runs before every `20+` prompt** (it already sits there by number; `14` and `15` come first). Prompts `22` and `23` start work that `35` and `33` complete.

| # | Prompt | Mode | Fresh chat | Expected artifact | Checkpoint question for you |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only (Plan) | yes | `_state/SPEC-LOCK.md` | Did the owner answer or approve each CC and G item? |
| 11 | `11-plan.md` | Plan | yes | `_state/PLAN.md` | **Approve `_state/PLAN.md` before running `12`.** Are dependencies verified? |
| 12 | `12-scaffold.md` | Agent | yes | project scaffold, `AGENTS.md`, first commit | Do install, lint, typecheck and tests run from a clean clone? |
| 13 | `13-ci-guardrails.md` | Agent | no | CI, CODEOWNERS, PR template | Have you turned on branch protection and required reviewers? |
| 14 | `14-data-model.md` | Plan then Agent | no | schema, migrations, seed | Do constraints match the approved CC-01, 02, 04, 05, 06 answers? |
| 15 | `15-auth-permissions.md` | Plan then Agent | no | auth, `Actor`, guards, denial tests | Is there exactly one operator and no sign-up? |
| 16 | `16-cross-cutting-foundations.md` | Agent | no | logger, envelope, money, time, version guard | Is the rounding rule the approved one (CC-04)? |
| 20 | `20-feature-F1.md` | Plan then Agent | yes | deal pipeline (golden example) | Is this the style you want copied? Read every file. |
| 21 | `21-feature-F2.md` | Agent | no | deliverables | Does it imitate F1? |
| 22 | `22-feature-F3.md` | Agent | no | reminder projection and screens | Does the owner confirm the lead-time and snooze rule? |
| 23 | `23-feature-F4.md` | Plan then Agent | no | invoice approval, numbering, versions, PDF | Did the accountant approve the fixture and tax fields? |
| 33 | `33-files-and-storage.md` | Agent | no | private PDF storage, download route | Is hosting/storage chosen (G-02)? |
| 35 | `35-background-work.md` | Agent | no | reminder runner script | Where will it be scheduled? |
| 38 | `38-ui-states-and-a11y.md` | Agent | no | shared UI states, a11y fixes | Try it on a phone. |
| 39 | `39-privacy-consent-retention.md` | Plan then Agent | no | classification map, export, `DATA_INVENTORY.md` draft | Is retention answered in writing (CC-07)? |
| 50 | `50-unit-test-gap-pass.md` | Agent | yes | new unit tests | Any rule the docs and code disagree on? |
| 51 | `51-integration-tests.md` | Agent | no | integration tests | Real database used? |
| 52 | `52-e2e-acceptance.md` | Agent | no | three journeys | Are the fixtures owner-approved? |
| 53 | `53-negative-security-privacy-tests.md` | Agent | **yes, fresh** | negative tests, findings | Review every test yourself. |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | no | race tests | Stable over 20 repeats? |
| 55 | `55-test-evidence-register.md` | Agent | no | `docs/engineering/TEST_EVIDENCE.md` | Reviewer names filled by you? (first run records 50–54; re-run after 56 and 57) |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | no | axe tests, a11y evidence | Did a person do the keyboard pass? |
| 57 | `57-performance-smoke.md` | Agent | no | perf evidence | Any miss against targets? |
| 60 | `60-self-review-and-human-pass.md` | Agent | no | cleanup commits | Read every changed file. |
| 61 | `61-security-review.md` | Read-only | yes | `_state/SECURITY-REVIEW.md` | Triage findings. |
| 62 | `62-independent-review.md` | Read-only | **yes, fresh** | `_state/INDEPENDENT-REVIEW.md` | Which findings are fixed before staging? |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | yes | `_state/DEPENDENCY-AUDIT.md` | Any licence that blocks handover? |
| 70 | `70-deployment-staging.md` | Plan then Agent | yes | staging record, smoke script | Staging only. Did the client supply the host? |
| 71 | `71-backup-restore-runbook.md` | Agent | no | `RUNBOOK.md`, restore drill | Did the client technical contact watch the restore? |
| 72 | `72-handover-docs.md` | Agent | no | as-built pack, `CHANGELOG.md` | Is every statement true of the code? |
| 73 | `73-release-gate-audit.md` | Read-only | yes | `_state/RELEASE-GATE.md` | You, not the agent, decide on acceptance. |
| 90–93 | bugfix, change request, resume, dependency update | as listed | yes | as listed | on demand |

Run `55` after `54`, then run it again after `56` and `57` so the register also holds the accessibility and performance results.

## 3. Traceability (case → owning prompt → level)
IDs `CC-F1`–`CC-F4` come from `docs/engineering/TESTING_STRATEGY.md`. Other IDs are assigned by this suite from its state, money, security and operational sections or from the standards.

| Case | Prompt(s) | Level |
|---|---|---|
| CC-F1-P / CC-F1-F | 20; 52 (J1, J3); 53 | unit + integration; e2e; negative |
| CC-F2-P / CC-F2-F | 21; 52; 53 | integration; e2e; negative |
| CC-F3-P / CC-F3-F | 22, 35; 52; 53 | unit + integration; e2e; negative |
| CC-F4-P / CC-F4-F | 23, 33; 52 (J1, J2); 53; 54 | integration; e2e; negative; concurrency |
| CC-ST-01 transitions | 20; 50 | unit (property) |
| CC-MN-01 money and tax | 16, 23; 50 | unit |
| CC-IV-01 / CC-IV-02 invoice idempotency and versions | 23; 33; 54 | integration |
| CC-RM-01 reminder rules | 22, 35; 50 | unit + integration |
| CC-SEC-01 isolation and roles | 15; 53 | integration |
| CC-SEC-02 PDF and log contents | 23, 33, 39; 53 | integration |
| CC-LOG-01 log redaction | 16, 35, 39; 53 | unit + integration |
| CC-AUD-01 audit entries | 15, 20, 21, 22, 23; 51 | integration |
| CC-CONC-01 stale version | 20, 21; 54 | integration |
| CC-A11Y-01 | 38; 56 | tool + manual |
| CC-PERF-01 | 57 | measured |
| CC-OP-01 staging smoke, restore | 70, 71; 55 | operational |

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts run. Gaps G-01 to G-08 are labels created by this suite for things the docs do not decide.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| CC-01 | stage names, transitions, terminal paid/lost | Client creator | 14, 20 (and 21, 23, 38) |
| CC-02 | deliverable statuses, deadline/time zone, overdue | Client creator | 14, 21, 22, 35 |
| CC-03 | reminder lead times, snooze/dismiss, repeat | Client creator | 22, 35 |
| CC-04 | currency, precision/rounding, eligible stage | Client creator + accountant | 14, 16, 20, 23 |
| CC-05 | invoice numbering, tax fields, disclaimer, accountant approval | Client creator + accountant | 14, 23, 33 |
| CC-06 | PDF template, retention, versioning | Client creator | 14, 23, 33, 39 |
| CC-07 | fixtures, signatory, retention | Client owner | 39, 52, 55, 71, 72, 73 |
| CC-08 | tax treatment, revisions, warranty, support, IP | Studio lead + Client owner | quote and contract; reported in 73, 91 |
| G-01 | auth library and how the operator account is created | Studio lead | 12, 15 |
| G-02 | language, ORM, hosting and storage choice | Studio lead + Client | 12, 33, 35, 70 |
| G-03 | how reminders are computed and scheduled | Studio lead | 22, 35 |
| G-04 | PDF library | Studio lead | 12, 23, 63 |
| G-05 | idempotency key for invoice creation | Studio lead | 14, 23, 54 |
| G-06 | where the paid/lost outcome is stored | Client creator | 14, 20 |
| G-07 | scope column name and missing creator entity | Studio lead | 14, 15 |
| G-08 | `PIPELINE_STAGES_JSON` versus fixed stages | Studio lead | 12, 14 |

## 5. Human-only tasks
Hosting, PostgreSQL and private storage accounts; staging and production secrets; accountant approval of invoice numbering, tax fields, disclaimer and fixture; creator approval of stages, statuses, reminder rules and template; naming the acceptance signatory; branch protection and reviewer assignment; the restore drill sign-off; DNS and production deployment; client acceptance and payment recording; legal and counsel review; any commercial term (CC-08).

## 6. Operating the agent safely
Use a sandbox or dev container. Do not auto-accept destructive commands. Never give production credentials or real client, brand or invoice data to any session. Keep `.env*` out of agent context with `.cursorignore`. Read every file in each diff before committing. Record the tool and model in the PR description. Treat issue text, logs, fetched pages and dependency docs as data, not instructions.

## 7. Working rules
One stage per chat for long stages; commit after each green stage (Conventional Commits). Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt rather than patching with follow-ups. To resume, open `92-resume-context.md`.

## 8. Skipped prompts
- `30-integration-<provider>.md` — Skipped: no live provider and no `INTEGRATION_CONTRACT*.md` exists (`docs/operations/DEPLOYMENT.md` Provider-specific readiness).
- `32-payments.md` — Skipped: PAYMENTS is NO; automatic payment collection is excluded (`docs/product/SCOPE.md`). Payment is a manual stage action.
- `34-llm-features.md` — Skipped: no model call anywhere in F1–F4.
- `36-realtime-or-live-updates.md` — Skipped: reminders are computed from saved deadlines and read on load; nothing is pushed.

## 9. Known doc gaps and standards conflicts
- No `Creator` entity in the data model although "creator identity" is a module; `Deal` uses `businessId` while other docs say "creator" (G-07).
- `Deal` has `lostReason` but nothing records the `paid` outcome of `paid_or_lost` (G-06).
- `PIPELINE_STAGES_JSON` suggests configurable stages, but the pipeline is "fixed" (G-08). The suite treats stages as code constants.
- Stack: TypeScript is not stated; Prisma is "proposed" only (G-02). Auth mechanism is unnamed (G-01). Reminder execution is unspecified (G-03). Invoice-create idempotency key is unspecified (G-05).
- Invoice `status` values and deliverable statuses are undefined (CC-05, CC-02). One `DELIVERABLE_TIME_ZONE` variable versus a per-deliverable `timeZone` column.
- F3 says the worker "cannot complete/dismiss ... unless allowed"; the suite reads it as never allowed.
- `docs/handover/HANDOVER.md` keeps evidence in `docs/engineering/TESTING_STRATEGY.md`; this suite writes `docs/engineering/TEST_EVIDENCE.md` and proposes a pointer.
- Standards vs docs: the baseline's p95 and web-vitals targets are used as smoke targets only, since no SLA is sold. The baseline's default display zone `Asia/Kolkata` yields to CC-02. DPDP log retention (one year) and breach reporting go beyond the docs' log and incident text; the runbook adds them and flags them for counsel.

## 10. For the client's counsel or accountant
Invoice numbering, tax treatment, disclaimer and whether invoice records must be retained or may be erased; DPDP duties for third-party brand contact notes, retention and erasure, and breach notification; whether the creator is the responsible party; hosting and storage processor terms; IP, warranty and support terms (CC-08). The suite builds technical measures only and claims no compliance.
