# Cost — CreatorCRM

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹28,500
- Total in paise for payment APIs: 2850000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,700 | 570000 |
| Implement the approved pilot workflow | ₹15,675 | 1567500 |
| Acceptance tests and defect corrections | ₹4,275 | 427500 |
| Deployment instructions and handover | ₹2,850 | 285000 |
| **Total** | **₹28,500** | **2850000** |

## Payment schedule
- Advance, on accepted quote: ₹14,250 (1425000 paise)
- Final, on the agreed review gate: ₹14,250 (1425000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Talent-agency tenancy, social analytics, eSign, automatic payment collection. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| CC-01 stage names/transitions/terminal paid-lost rules | Client creator | Open — blocker | M1; blocks pipeline |
| CC-02 deliverable statuses/deadlines/time zone/overdue | Client creator | Open — blocker | M1; blocks deliverables/reminders |
| CC-03 in-app reminder lead/snooze/repeat rules | Client creator | Open — blocker | M1; blocks reminders |
| CC-04 currency/precision/rounding/invoice-eligible stage | Client creator + accountant | Open — blocker | M1; blocks invoices |
| CC-05 invoice numbering/tax fields/accountant approval | Client creator + accountant | Open — blocker | M2; blocks invoice |
| CC-06 PDF template/download/retention/versioning | Client creator | Open — blocker | M2; blocks PDF |
| CC-07 deal/deliverable fixtures, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| CC-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
