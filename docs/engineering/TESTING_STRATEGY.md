# Testing and acceptance — CreatorCRM

Status: **cases defined; execution not yet recorded**. Use synthetic brands, deals, deliverables and accountant-approved invoice fixtures. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| CC-F1-P / CC-F1-F | Fixed pipeline | **Pass:** the creator creates a deal and moves it through approved stages with amount/currency and history. | **Fail:** invalid amount or transition leaves the prior stage unchanged; terminal paid/lost behavior is enforced; worker/anonymous cannot edit or read another creator's pipeline. |
| CC-F2-P / CC-F2-F | Deliverables/deadlines | **Pass:** the creator adds valid deliverables/due dates/statuses to the correct deal and sees them in the checklist. | **Fail:** invalid date/status or stale deal leaves the prior checklist unchanged; worker/anonymous cannot edit; cross-creator access is denied. |
| CC-F3-P / CC-F3-F | In-app reminders | **Pass:** an eligible upcoming/overdue deliverable creates one in-app reminder under the lead-time/time-zone rule; dismiss/snooze works as approved. | **Fail:** completed/ineligible items do not remind; invalid schedule is visible for correction; no email/WhatsApp is sent; duplicate computation does not duplicate reminders; anonymous is denied. |
| CC-F4-P / CC-F4-F | Invoice PDF | **Pass:** an eligible approved deal generates the expected PDF/record with unique number, amount/tax fields, template/version and disclaimer. | **Fail:** missing approval/fields or render failure leaves the deal unchanged and retryable; retry does not duplicate invoice/number; worker cannot approve/mark paid; anonymous/cross-creator access is denied. |

## State, money and version checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including allowed backward moves, lost deals and manual paid marking.
- Hand-check amount precision, currency rounding and tax/disclaimer fields against the accountant-approved fixture.
- Generate the same invoice version twice and confirm one invoice/number/PDF; an edit creates a new version and preserves prior evidence.
- Verify reminder lead time, time zone, snooze/dismiss and overdue repeat behavior independently of deal state.

## Security and operational checks

- Anonymous/cross-creator users cannot read deals, deliverables, reminders or invoices; worker cannot approve amounts/stages/payments.
- Invoice PDFs and logs contain only approved fields; retention and numbering are verified.
- Staging smoke, backup restore and one representative deal/deliverable/reminder/invoice verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-creator access, invoice-integrity or data-loss defect is accepted. The creator/accountant approves F1–F4, stage/currency/tax/PDF rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Pipeline/reminder evidence | Stage/transition, deliverable/due rule and reminder result |
| Invoice evidence | Invoice number/version, amount/tax/rounding, PDF result and retry evidence |
| Handover | Accepted limitations, retention owner and client signatory |
