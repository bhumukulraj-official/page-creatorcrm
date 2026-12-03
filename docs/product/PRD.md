# Product requirements — CreatorCRM

Status: proposed for client confirmation. Budget envelope: ₹28,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Independent creators track brand deals, deliverables and invoices across chats and spreadsheets. The buyer is one creator/operator; the buyer pays the studio **₹28,500** and pays hosting directly. Today the creator copies deal amounts into a spreadsheet, tracks due dates manually and creates invoices in a document editor. The job is to keep a fixed deal pipeline, record deliverables/deadlines, show in-app reminders and generate a basic invoice PDF from an approved deal amount. The buyer can show a deal's stage, outstanding work, reminders and invoice without an agency system.

## Users and intended result

- **Creator/operator:** the only human role. Manages deals, stages, deliverables, reminders, invoice data and PDF export.
- **Worker/service:** computes due reminders and renders approved PDFs; cannot approve deal amounts, mark paid or change stages.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Track one creator's brand deals on a fixed, auditable pipeline.
2. **F2:** Record deliverables, deadlines, statuses and notes.
3. **F3:** Show in-app reminders for upcoming/overdue commitments under the approved lead-time/time-zone rule.
4. **F4:** Generate a basic, versioned invoice PDF from an approved deal amount and accountant-approved fields.

## Main user journey

The creator creates a deal, moves it through approved stages and adds deliverables. In-app reminders surface due work. At the invoice-eligible stage, the creator approves amount/tax/template fields and generates a PDF. Retries do not duplicate invoice numbers. Payment is recorded manually and no external collection or message send occurs.

Domain lifecycle proposal: `lead → negotiating → agreed → delivering → invoiced → paid_or_lost`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid stage transitions, reminder timing/time zones, amount precision/rounding, invoice numbering, tax/disclaimer approval and idempotent PDF retries.
- Prove worker/anonymous cannot approve amounts, stages or payments and one creator cannot access another's records.
- No automatic payment collection, eSign, social analytics or statutory tax-compliance claim. Agree numeric targets using representative deals before acceptance.

## Dependencies and launch constraints

- The client supplies stage transitions, invoice numbering/tax fields/accountant approval, PDF template, reminder timing, currency/rounding and lost-deal behavior (`PILOT_SPEC.md` §3).
- One creator, one fixed pipeline, one currency, one invoice template and one production environment.
- No talent-agency tenancy, social analytics, eSign, automatic payment collection, calendar sync or external reminders.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged creator access, integer minor-unit money, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable pipeline/reminder screens. Baseline workload is one creator, not an agency platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. CC-01 through CC-07 are unresolved build/acceptance blockers; CC-08 is a commercial gate.
