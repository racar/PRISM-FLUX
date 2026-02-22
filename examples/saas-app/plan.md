# Plan — InvoiceHub
_Date: 2026-02-20 | Constitution: approved_

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌────────────┐
│  React SPA  │────▶│  Express API │────▶│ PostgreSQL │
│  (Vercel)   │     │  (Railway)   │     │ (Railway)  │
└─────────────┘     └──────┬───────┘     └────────────┘
       │                   │
       │                   ▼
       │            ┌──────────────┐
       └───────────▶│    Clerk     │
                    │   (Auth)     │
                    └──────────────┘
                           │
                    ┌──────────────┐
                    │   Resend     │
                    │  (Email)     │
                    └──────────────┘
```

- React SPA handles all UI, authenticates via Clerk, calls Express API.
- Express API validates Clerk JWT on every request, queries PostgreSQL.
- Resend sends invoice emails triggered by the API.

## Stack
Frontend: React 19 + TypeScript + Tailwind CSS — mature ecosystem, Vercel-native deployment
Backend: Express + TypeScript — lightweight, fast to build REST APIs
Database: PostgreSQL via Prisma ORM — type-safe queries, auto-generated migrations
Auth: Clerk — zero-config auth with React SDK and Express middleware
Email: Resend — developer-friendly API, generous free tier (100 emails/day)
Hosting: Vercel (frontend) + Railway (backend + DB) — both have free tiers

## Decisions Made
**Prisma over raw SQL:** Type safety and migration management outweigh the abstraction cost for a CRUD app.
**No PDF generation in v1:** Invoice is viewed as a web page with a print-friendly CSS. Avoids server-side rendering complexity.
**Manual payment tracking:** User marks invoices as paid. No payment gateway reduces scope and compliance burden.
**Monorepo with shared types:** Single repo with `packages/shared` for TypeScript types used by both frontend and backend. Avoids type drift.
**Email-based invoice delivery:** Client receives a link to view the invoice. No attachment, no PDF. Enables view tracking.

## Development Phases
**Phase 1 — Foundation:** User can sign up, log in, and see an empty dashboard. API serves authenticated requests. Database schema is deployed.
**Phase 2 — Invoice CRUD:** User can create, edit, list, and delete invoices. Invoices have line items, client info, and totals.
**Phase 3 — Send & Track:** User can send an invoice via email. Client can view invoice via public link. User sees if client opened the email/link.

## Risks
**Clerk free tier limits:** 10,000 MAU is enough for MVP. Mitigation: monitor usage, switch to Auth.js if needed before hitting limits.
**Railway free tier instability:** Railway occasionally changes free tier terms. Mitigation: the app is stateless except PostgreSQL — portable to any host.
**Email deliverability:** Resend emails might land in spam. Mitigation: use custom domain verification from day one.
**Solo developer burnout:** 4 hours/day for 30 days is tight. Mitigation: ruthlessly cut scope — no polish, no edge cases, ship core flow only.
