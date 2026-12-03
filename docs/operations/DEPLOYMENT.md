# Deployment, integrations and operations — CreatorCRM

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database or production URL exists yet. Runtime: one Next.js full-stack application with server-side pipeline/reminder/invoice modules, a PDF-rendering library and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private invoice PDF storage.
- Client creator/accountant supplies fixed stage names/transitions (CC-01), deliverable statuses/deadlines/time zone (CC-02), in-app reminder lead/snooze/repeat rules (CC-03), currency/precision/invoice-eligible stage (CC-04), invoice numbering/tax fields/accountant approval (CC-05), PDF template/version/retention (CC-06), representative deals and acceptance signatory.
- No payment collection, calendar, eSign, social analytics or external messaging account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify stage guards, deliverable/reminder dates, invoice numbering/tax configuration and PDF output with synthetic deals. Confirm reminders are in-app only and PDF generation failure does not alter the approved invoice. Any future payment, calendar, eSign or social integration needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production creators, databases and invoice sequences. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and creator session.
- `PIPELINE_STAGES_JSON`, `DELIVERABLE_TIME_ZONE`, `OVERDUE_RULE` — approved pipeline/deadline behavior.
- `REMINDER_LEAD_TIMES`, `REMINDER_REPEAT_RULE` — in-app reminder projection.
- `INVOICE_CURRENCY`, `INVOICE_NUMBER_PREFIX`, `INVOICE_TAX_CONFIG_VERSION`, `INVOICE_ELIGIBLE_STAGE` — approved invoice configuration.
- `PDF_STORAGE_DIR` or `PDF_BUCKET`, `PDF_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private PDF/retention and sanitized logging.

Never commit real client/deal financial data, invoice PDFs, credentials or session secrets. Use synthetic deals until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, the PDF library and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private PDF storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: invalid stage transition, overdue deliverable, reminder timing, unauthorized invoice and PDF failure.
4. Verify hand-checked currency/tax/rounding, invoice number uniqueness/versioning, PDF content against the approved snapshot, and in-app reminder lead/snooze/repeat behavior. Confirm no payment collection, calendar call or external message occurs.
5. Deploy production only after client approval. Record version, migration, invoice/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client creator/accountant owns invoice retention and the client technical contact owns database/PDF backups. Proposed baseline until CC-07 closes: daily encrypted PostgreSQL and private-PDF backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Deal/deliverable/invoice retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe stage/reminder errors, PDF failures, invoice numbering conflicts, storage growth, database health and backup age. Alert through one client-approved channel without deal/client financial payloads or secrets. No external per-invoice provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect invoice/tax/PDF:** stop invoice issue/download, preserve invoice/template versions, obtain accountant correction and identify affected invoices; never silently overwrite an issued invoice.
- **Client/deal data exposure:** revoke affected sessions/storage access, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Database/storage outage:** keep invoices unissued/unrendered, preserve retryable state and reconcile invoice/PDF versions after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
