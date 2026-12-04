# 01 — Agent rules · CreatorCRM

Save this file into the built repo as `AGENTS.md` (and mirror to `.cursor/rules/` if Cursor is used) when `12-scaffold.md` runs. Paths starting `_state/` mean `ai-prompts/_state/`. Long-form standards: `02-STANDARDS.md`.

## Product and stack
- **Product:** CreatorCRM, a bounded pilot for one creator/operator: fixed deal pipeline (F1), deliverables and deadlines (F2), in-app reminders (F3), versioned invoice PDF from an approved deal amount (F4). Fixed price ₹28,500.
- **Stack:** one Next.js full-stack app, server-side domain modules, PostgreSQL, a PDF-rendering library, a reminder runner script. Language, ORM and libraries are set in `_state/PLAN.md`. Never hard-code versions; look up the current stable or LTS at scaffold time and pin in the lockfile.
- **Roles:** operator (the creator; all pilot actions on own records); worker (computes reminders, renders PDFs; cannot approve amounts, change stages, mark paid, dismiss or snooze); anonymous (no access).

## Doc map
| Need | Read |
|---|---|
| Behaviour, states, open decisions | `docs/product/PILOT_SPEC.md` |
| Features and journey | `docs/product/PRD.md` |
| What is in or out | `docs/product/SCOPE.md` |
| Modules, data model, invariants | `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/` |
| Acceptance cases | `docs/engineering/TESTING_STRATEGY.md` |
| Config names, deploy, backups, incidents | `docs/operations/DEPLOYMENT.md` |
| Handover duties | `docs/handover/HANDOVER.md` |
| Decisions and assumptions in force | `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md` |

## Commands
`[FILL AFTER 12-scaffold]` install · build · format · lint · typecheck · unit tests · integration tests · e2e · audit · migrate · seed · reminder runner. Use only commands that exist in the repo's README or package scripts. Never invent one.

## Do not build
Talent-agency or multi-creator tenancy, social analytics, eSign, automatic payment collection, calendar sync, email/WhatsApp/SMS or any external reminder, native apps, data migration, public invoice links or brand portal, extra currencies or invoice templates, user sign-up, 24/7 support tooling. Anything else not in the docs needs `91-change-request.md`.

## Non-negotiables
- Every query and mutation is checked on the server for authentication and creator ownership. Deny by default. Return 404 for another creator's record.
- Stage rules live in one pure transition table. The operator never sets `invoiced`; only successful invoice generation does. Nothing leaves `paid_or_lost`.
- Money is integer minor units plus currency, with the approved rounding. No floats.
- Invoice versions and stage events are append-only. A prior PDF is never overwritten.
- Invoice generation is idempotent by invoice ID and version. A failed render leaves the deal stage unchanged and the invoice number reused on retry.
- Reminders are in-app only, computed from saved deadlines, unique per deliverable and lead-time rule.
- No secrets, brand names, contact notes, amounts, tax fields, session IDs, PDF keys or invoice contents in logs, errors, audits or fixtures. Synthetic data only.
- Never state that the product is secure, tax-compliant or legally compliant. Flag items for the accountant or counsel.
- Open decisions (`CC-01`…`CC-08`, `G-01`…`G-08`) are gates. Stop and ask, or use an assumption that `_state/SPEC-LOCK.md` records as approved.

## Code quality (what a careful senior engineer commits)
**Style and voice**
- Mirror the nearest existing code: same file, same module, the F1 golden example (`src/domain/deals` and its tests), then the language conventions. Local examples beat generic habits.
- Use domain words: `deal`, `stage`, `deliverable`, `reminder`, `invoice`, `version`, `creator`, `worker`. Avoid `data`, `item`, `manager`, `helper`, `utils`. Short names are fine in small scopes.
- Small functions that do one thing. Plain functions and plain data over class hierarchies, factories or DI frameworks.
- No abstraction for one use. Tolerate duplication until the third copy. No interface with one implementation. No option nobody asked for.
- Handle errors where something can fail and you can do something useful. No blanket try/catch, no catch-and-ignore, no checks for states the types rule out. Messages are short and match existing wording.
- Use the type system. Avoid `any`, casts and non-null assertions unless commented with the reason.

**Comments and docs**
- Comment only the non-obvious why: a business rule, a workaround, a doc reference such as `// CC-F4: number reused on retry`. Never narrate the code.
- No docstring on every function, banner comments, commented-out code, TODOs without an issue ID or owner, emojis, or mentions of AI in code or comments. Match neighbouring comment density.

**Change discipline**
- Small, focused diffs. One concern per commit. No drive-by refactors, renames or reformatting.
- No new dependency unless `_state/PLAN.md` names it; verify it first (`02-STANDARDS.md §S2`). Read the installed version's types and docs; never invent an API.
- Conventional Commits 1.0.0 (`02-STANDARDS.md §S8`): short imperative subject, optional body explaining why.
- Protected files change only when the current prompt's *Produces* line says so: `AGENTS.md`, `.cursor/rules/`, CI workflows, `Dockerfile`/compose, package scripts (`postinstall`, `prepare`, `prebuild`), lockfiles outside an approved dependency change, lint/format/TS config, `.env*`, applied migrations, existing tests (add only).

**Tests**
- Names state behaviour and embed the case ID (`CC-F4-F: retry does not duplicate the invoice number`).
- Arrange, act, assert; one idea per test; small builders. Real database; fake only the clock, ID source, injected storage failure.
- Never change a test to make it pass. Never add `skip`, `only` or `xfail`. If a test is wrong, stop and explain.

**Verification and escalation**
- Run the repo's own format, lint, typecheck, tests and audit and report the real output. "Should work" is not a result. Done means `02-STANDARDS.md §S9`.
- Stop and ask on: ambiguity, an unclosed decision, a doc contradiction, a missing credential, any need to leave scope, any step touching production or real data.

## Verification report (end of every stage)
1. Files changed. 2. Exact commands run and results. 3. Case IDs now covered. 4. New dependencies (should be none). 5. Assumptions. 6. Open questions. 7. Human review focus: security-critical files, tests added or changed, protected files touched. Then one Conventional Commit message and a PR description (summary, case IDs, test plan, security and privacy impact, AI-assistance record, protected files changed yes/no).
