# ADR-003 — Single-creator authorization

- **Status:** Accepted
- **Context:** The pilot serves one creator/operator and has no brand portal, agency tenancy or public invoice sharing.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and creator-scoped authorization. Worker may compute reminders/render PDFs but cannot approve amounts, change stages or mark paid. Every deal, deliverable, reminder and invoice query checks creator ownership; anonymous access is denied.
- **Consequences:** No public links or multi-user roles are built. The client must own offboarding and invoice retention. Agency/multi-creator access needs a new ADR and price.
