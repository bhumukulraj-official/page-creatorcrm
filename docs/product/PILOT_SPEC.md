# Pilot specification — CreatorCRM

Status: **Proposed for client confirmation**. Price: **₹28,500**. Buyer: individual content creator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Independent creators track brand deals, deliverables and invoices across chats and spreadsheets. The buyer is one creator/operator; the buyer pays the studio **₹28,500** and pays hosting directly. Today the creator copies deal amounts into a spreadsheet, tracks due dates manually and creates invoices in a document editor. The job is to keep a fixed deal pipeline, record deliverables/deadlines, show in-app reminders and generate a basic invoice PDF from an approved deal amount. The buyer can show a deal's stage, outstanding work, reminders and invoice without an agency system. Success means F1–F4 pass, stage/deliverable history is consistent, invoice totals/rounding match approved inputs and no automatic payment collection or tax-compliance claim is made.

Current cost baseline to confirm before M1: active deals per month, admin/invoice minutes, late follow-ups and current document/accounting-tool spend. No numeric time saving or revenue uplift is claimed.

### Constraints and assumptions

One creator, one fixed pipeline, one currency, one invoice template and one production environment. No talent-agency tenancy, social analytics, eSign, automatic payment collection, calendar sync or email/WhatsApp reminders. The client supplies stage transitions, invoice numbering/tax fields/accountant approval, PDF template, reminder timing, currency/rounding and lost-deal behavior.

## 2. FRD-level behavior

### Roles and permissions

- **Creator/operator:** the only human role. Manages deals, stages, deliverables, reminders, invoice data and PDF export.
- **Worker/service:** computes due reminders and renders the approved PDF; cannot approve deal amounts, mark paid or change stages without an operator action.
- **Anonymous/public:** no access to deals, deliverables, reminders or invoices.

### F1 — Track deals on a fixed pipeline

- **Actor:** Creator/operator.
- **Input:** brand/deal name, approved amount/currency, contact note and stage action.
- **Output:** `Deal` in one of `lead`, `negotiating`, `agreed`, `delivering`, `invoiced`, `paid_or_lost` with history.
- **Validation:** required fields, amount/currency precision and only allowed transitions; terminal paid/lost states are explicit.
- **Empty state:** no deals shows an empty pipeline and a create-deal action.
- **Error state:** invalid amount or transition leaves the prior deal/stage unchanged and shows a field/state error.
- **Permission failure:** worker/anonymous cannot edit deals or read another creator's pipeline.

### F2 — Record deliverables and deadlines

- **Actor:** Creator/operator.
- **Input:** deal, deliverable title, due date/time zone, status and optional notes.
- **Output:** `Deliverable` linked to the deal with due/status history.
- **Validation:** required title, valid due date, bounded notes and allowed status; deadlines belong to the same creator/deal.
- **Empty state:** no deliverables shows an empty deal checklist and an add action.
- **Error state:** invalid date/status or stale deal leaves the prior checklist unchanged and shows a retryable error.
- **Permission failure:** worker/anonymous cannot edit deliverables or access another creator's deal.

### F3 — Show reminders for upcoming commitments

- **Actor:** Worker computes; creator views/dismisses/snoozes under the approved rule.
- **Input:** deliverable due date, reminder lead time, time zone and current time.
- **Output:** in-app `Reminder` in `due`, `dismissed` or `snoozed`, linked to the deliverable.
- **Validation:** only upcoming/overdue incomplete deliverables are eligible; one reminder per deliverable/lead-time rule; no external send.
- **Empty state:** no upcoming commitments shows a true empty reminder list.
- **Error state:** invalid schedule/time zone leaves the reminder uncomputed and visible for correction; no email/WhatsApp is implied.
- **Permission failure:** worker cannot complete/dismiss for the creator unless allowed; anonymous/cross-creator access is denied.

### F4 — Generate basic invoice PDF

- **Actor:** Creator approves; worker renders.
- **Input:** deal in an invoice-eligible stage, approved amount/currency, invoice number, client-approved tax/fields and template version.
- **Output:** `Invoice` and PDF with deal/invoice references, amount/tax breakdown, date and approved disclaimer.
- **Validation:** invoice number uniqueness, amount/currency/rounding, required fields and accountant-approved tax treatment; generation is idempotent by invoice ID/version.
- **Empty state:** no invoice-eligible deal shows no generate action.
- **Error state:** missing approval/fields or render failure leaves the deal unchanged and shows a retryable invoice error; no invoice is marked sent/paid.
- **Permission failure:** worker cannot approve amount/tax or mark paid; anonymous/cross-creator invoice access is denied.

### State and action rules

`lead → negotiating → agreed → delivering → invoiced → paid_or_lost`

- Deal creation starts `lead`; operator actions move through the approved forward transitions and any explicitly allowed backward transition with reason.
- `agreed` requires the approved amount/currency; entering `delivering` enables deliverables/deadlines.
- Invoice generation is allowed only from the approved eligible stage and moves `delivering → invoiced` after a successful PDF/record; failed generation leaves the prior stage.
- Operator records payment manually: `invoiced → paid_or_lost` with `paid`; lost: an allowed non-terminal stage → `paid_or_lost` with `lost` and reason. No payment collection occurs.
- Reminder state is separate from deal/deliverable state. Completing/dismissing/snoozing a reminder does not change the deal stage.
- Re-generating the same invoice version is idempotent; edits create a new version and preserve prior PDF evidence.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| CC-01 | Fixed stage names, allowed forward/backward transitions and terminal paid/lost rules | Client creator | **Open — blocker** | M1; blocks F1 |
| CC-02 | Deliverable statuses, deadline/time zone and overdue behavior | Client creator | **Open — blocker** | M1; blocks F2/F3 |
| CC-03 | In-app reminder lead times, snooze/dismiss and overdue repeat rule | Client creator | **Open — blocker** | M1; blocks F3 |
| CC-04 | Currency, amount precision/rounding and invoice-eligible stage | Client creator + accountant | **Open — blocker** | M1; blocks F1/F4 |
| CC-05 | Invoice numbering, tax fields, disclaimer and accountant approval | Client creator + accountant | **Open — blocker** | M2; blocks F4 |
| CC-06 | PDF template, download/retention and invoice versioning | Client creator | **Open — blocker** | M2; blocks F4 |
| CC-07 | Representative deals/deliverables, acceptance signatory and retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| CC-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved stages, reminders, currency, invoice, PDF and acceptance-owner items must be closed before a development prompt is treated as build-ready.
