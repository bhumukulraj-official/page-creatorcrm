# Handover — CreatorCRM

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹28,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for pipeline, deliverables, reminders and invoice PDF |
| Live/staging application | Not deployed | HTTPS URL, creator access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private invoice storage | Not configured | PDF access policy, retention and creator-only download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no payment/calendar provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named creator/accountant signatory and approval date |

## Product-specific artifacts to verify

- Fixed deal pipeline with allowed forward/backward transitions and terminal paid/lost rules.
- Deliverables/deadlines with time-zone/overdue behavior and in-app reminder lead/snooze/repeat evidence.
- Approved currency/precision/rounding, invoice-eligible stage, numbering, tax fields and accountant approval.
- Invoice PDF matching the issued snapshot, with version/retention and failed-render retry evidence.
- Permission evidence: no payment collection, calendar sync, eSign or external message is claimed.

## Open integration/compliance gates

- CC-01: fixed stage names, transitions and terminal paid/lost rules — Client creator — **Open — blocker**.
- CC-02: deliverable statuses, deadline/time zone and overdue behavior — Client creator — **Open — blocker**.
- CC-03: in-app reminder lead times, snooze/dismiss and overdue repeat rule — Client creator — **Open — blocker**.
- CC-04: currency, precision/rounding and invoice-eligible stage — Client creator + accountant — **Open — blocker**.
- CC-05: invoice numbering, tax fields, disclaimer and accountant approval — Client creator + accountant — **Open — blocker**.
- CC-06: PDF template, download/retention and invoice versioning — Client creator — **Open — blocker**.
- CC-07: representative deals/deliverables, acceptance signatory and retention — Client owner — **Open — blocker**.
- CC-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, pipeline/invoice/template versions, synthetic fixtures, PDF samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies pipeline, reminders, invoice PDF and restore. Confirm deal/deliverable/invoice export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, pipeline/invoice/template versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed CreatorCRM pilot for one creator/operator**. Do not call it built, tax-certified or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed deal/client data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm pipeline/deadline/reminder rules, currency/tax/invoice/PDF behavior, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
