# ADR-002 — PostgreSQL with versioned deals and invoices

- **Status:** Accepted
- **Context:** Deal stage history, deliverable deadlines and invoice evidence must be consistent and reproducible. Invoice numbers and PDFs must not duplicate on retry.
- **Decision:** Use PostgreSQL for `Deal`, `StageEvent`, `Deliverable`, `Reminder`, `Invoice`, `InvoiceVersion` and `AuditEntry`. Store money as integer minor units with currency, stage transitions as append-only events, and invoice number/template/version with each PDF. Enforce creator scope, unique invoice number per creator and idempotent invoice generation.
- **Consequences:** Pipeline and invoice evidence is auditable and retries do not duplicate invoices. The client/accountant must approve currency/tax/numbering. Exact constraints/indexes are set after CC-01 to CC-06 close.
