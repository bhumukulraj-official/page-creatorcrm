# ADR-001 — Next.js full-stack application with PDF rendering

- **Status:** Accepted
- **Context:** CreatorCRM needs one creator UI for pipeline, deliverables, reminders and invoice PDFs. No payment, calendar, eSign or messaging provider is in F1–F4.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained PDF-rendering library. Compute reminders in-app from saved deadlines. Do not add external payment collection, calendar sync or message sending.
- **Consequences:** One deployment fits ₹28,500. The client must approve hosting and invoice template. External reminders, payments or agency multi-tenancy require a new ADR and scope/price review.
