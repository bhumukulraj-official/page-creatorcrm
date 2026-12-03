# Architecture — CreatorCRM

Status: proposed minimal design for the ₹28,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a PDF-rendering library.** Modules: creator identity → fixed deal pipeline/stage history → deliverables/deadlines → in-app reminder projection → invoice approval/version/PDF → audit. Every mutation passes server-side validation and creator-scope authorization. No payment collection, calendar, eSign, social analytics or external messaging module exists.

Data flow: deal/stage action → deliverable/deadline → in-app reminder → approved invoice data → PDF/record. Reminders are computed from saved deadlines; no external send occurs. Invoice generation is idempotent and versioned.

## Conceptual data model and access

- `Deal(id,businessId,brandName,amountMinor,currency,stage,lostReason,version)` — Creator read/write; Worker read.
- `StageEvent(id,dealId,fromStage,toStage,reason,actor,createdAt)` — Creator read; service append.
- `Deliverable(id,dealId,title,dueAt,timeZone,status,notes,version)` — Creator read/write; Worker read.
- `Reminder(id,deliverableId,leadTimeRule,status,snoozedUntil,computedAt)` — Creator read/dismiss/snooze; Worker create/update. Unique deliverable + lead-time rule.
- `Invoice(id,dealId,invoiceNumber,status,approvedBy,currentVersion)` — Creator read/write/approve; Worker read/render. Unique creator + invoice number.
- `InvoiceVersion(id,invoiceId,version,templateVersion,amountMinor,currency,taxFields,pdfKey,createdAt)` — Creator read; Worker create. Unique invoice + version.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Creator read; service append.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. Stage and invoice history are append-only/versioned. Exact constraints/retention are implemented after CC-01 to CC-07 close.

## State flow and invariants

`lead → negotiating → agreed → delivering → invoiced → paid_or_lost`

- Deal creation starts `lead`; only approved forward/backward transitions are allowed with reason.
- `agreed` requires approved amount/currency; entering `delivering` enables deliverables/deadlines.
- Invoice generation is allowed only from the approved eligible stage and moves `delivering → invoiced` after a successful PDF/record; failure leaves the prior stage.
- Manual payment: `invoiced → paid_or_lost` with `paid`; lost: allowed non-terminal stage → `paid_or_lost` with `lost` and reason. No payment collection occurs.
- Reminder state is separate from deal/deliverable state. Completing/dismissing/snoozing does not change deal stage.
- Re-generating the same invoice version is idempotent; edits create a new version and preserve prior PDF evidence.

Reject invalid transitions and stale versions. A failed save/render leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-creator scope. Every deal, deliverable, reminder and invoice query checks creator ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may compute reminders/render PDFs but cannot approve amounts, change stages or mark paid.
- Validate amounts/currency, dates/time zones, stage transitions, invoice fields and template versions; parameterize database access.
- Store invoice PDFs privately and serve authorized downloads. Record audit for stage, deliverable, reminder, invoice and denied attempts.
- Use synthetic deals until production approval. Agree invoice retention/backup and accountant-approved fields before live invoices.

## Product-specific safety / design decisions

- No automatic payment collection, eSign, calendar sync or external reminder send.
- Invoice PDFs use approved amount/tax/disclaimer fields; no statutory tax-compliance claim is made without accountant approval.
- Money uses integer minor units and approved rounding.
- Invoice generation is idempotent and versioned; prior evidence is not silently overwritten.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
