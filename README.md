 # PraxiDesk

**Management platform for medical clinics, with an AI assistant for surgical authorization requests.**

PraxiDesk is a multi-clinic web app for small medical practices in Brazil. It brings patient intake, billing, cash flow, taxes and insurer paperwork into one place. It is built end to end with AI coding agents, under human product and security direction.

> **Status:** production-ready. The first clinic pilot starts in February 2027.
> The source code is private (health-data product). Happy to walk through it live.

---

## Why

Small clinics run on spreadsheets, WhatsApp and paper. In one clinic, several doctors share rooms and staff, but each doctor bills separately through different insurers. As a result:

- **Money is hard to see.** Card fees, installments, insurer payments arriving 30–60 days late and taxes rarely add up to a reliable cash flow.
- **Paperwork eats doctor time.** A surgical authorization needs a clinical justification and the right procedure codes, out of ~6,000 in Brazil's TUSS table.
- **Patient data is sensitive.** Brazil's data protection law (LGPD) treats health data as a special category.

## Features

| Area | What it does |
| --- | --- |
| **Patients** | Intake by staff or a public self-registration form, full record, consent tracking, audited access to sensitive fields |
| **Quotes & authorizations** | Quotes with line items, linked to insurer authorization forms, with status and cancellation rules |
| **Billing** | Cash, Pix and card, with fees by card terminal, installments and early-payment discounts |
| **Cash flow & P&L** | Bills with due dates and payment status, recurring expenses, opening balance, insurer receivables by payment term, monthly P&L by accrual month |
| **Taxes** | The accountant's amounts recorded by tax type and month, with due-date reminders. Tax types are configurable per clinic |
| **Marketing** | Leads and conversions by channel, customer acquisition cost, no-show rate |
| **Team & rooms** | Staff, contracts, room rentals between doctors |
| **Onboarding** | Invitation flow, role-based menus served from the database |

## AI features

- **Surgical request by conversation.** The doctor types or dictates the case. The LLM extracts the structured fields, asks what is missing and suggests procedure codes. It never overwrites a field the doctor edited.
- **Server-side code validation.** Every suggested code is checked against the full TUSS catalog (5,964 codes). Codes the model invents are rejected.
- **Privacy lock.** Names, initials, ID numbers, phone numbers and birth dates are blocked before any text is sent to the model.
- **Guardrails.** A minimum clinical description and a similarity warning stop empty or copy-pasted requests.
- **Cost control.** Each clinic has a monthly AI usage limit, with a warning at 80%.

## Security & privacy

- **Multi-tenant isolation in the database.** Row-level security on every table, proven both ways with test clinics, including file storage.
- **Two-key access model.** A user reaches a doctor's data only when the user's role opens that area *and* the doctor has granted access.
- **Sensitive columns closed by default.** They are read only through audited functions that log every access.
- **Audit trail.** Patient edits, cancellations and status changes record who did what and when. Financial entries are cancelled, never deleted.
- **LGPD groundwork.** Privacy policy, data protection officer role and impact assessment drafted for legal review.

## Engineering practices

- **144 numbered SQL migrations.** Each one verifies its own result inside the transaction and rolls back if the check fails.
- **Migrations proven locally first** on an in-browser Postgres (PGlite) before running in production.
- **Change classes.** Additive changes may ship directly. Changes that delete data, rewrite logic or narrow access need explicit human approval.
- **Automated tests against a real database**, using dedicated test accounts, plus an end-to-end UI flow: register a patient → quote → bill in cash, Pix and card → expenses → P&L.
- **Deploy check.** A version endpoint confirms which commit is live.

## Tech stack

| Layer | Technology |
| --- | --- |
| Front end | React + Vite |
| Database & auth | Supabase (Postgres, row-level security, storage) |
| Hosting & serverless | Vercel |
| AI | Anthropic Claude API (Claude Sonnet 5.5) |
| Development | Claude Code (AI coding agent), GitHub |
| Testing | Node test scripts, Playwright-style UI flows, PGlite |

## Project structure (high level)

```
src/            React app (screens, shared UI, domain logic in src/lib)
api/            Serverless functions (AI generation, invitations, documents, version)
supabase/       Numbered SQL migrations and a structure snapshot
testes/         Automated tests (pure logic, database, UI flows, migration proofs)
docs/           Product, design and LGPD documentation
```

## Team

- **Tiago Setti Fontana**: founder, product and technical lead. He directed the AI agents, made the architecture and security decisions, and reviewed every change.
- **Physician co-founder (neurosurgeon)**: domain expert, requirements and clinical validation.

---

*PraxiDesk is a private product. This README describes the system for portfolio purposes; no patient data or credentials are included in this repository.*

