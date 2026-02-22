# Constitution — InvoiceHub
_Date: 2026-02-20 | Based on: clarify.md_

## Technical Principles
**API-first design:** Every UI action goes through a documented REST endpoint so we can add a mobile client later without rewriting logic.
**Convention over configuration:** Use established patterns (REST naming, standard HTTP codes, Clerk's defaults) to minimize decisions and speed up development.
**Minimal viable UI:** Ship functional over beautiful — Tailwind defaults with no custom design system. Polish comes after validation.
**Single-tenant simplicity:** No multi-tenancy abstractions. One user owns their data directly. Keeps the data model and auth simple.
**Zero infrastructure cost:** Every service choice must have a free tier that covers MVP usage. No paid services until revenue exists.

## Out of Scope
- Multi-currency conversion or display
- Automated tax calculation for any jurisdiction
- Recurring or scheduled invoices
- Third-party accounting integrations (QuickBooks, Xero, FreshBooks)
- Native mobile applications (iOS/Android)
- Team accounts, roles, or permissions
- Payment gateway integration (Stripe, PayPal)
- PDF export with custom templates

## Non-Negotiable Constraints
- TypeScript on both frontend and backend — no JavaScript files
- PostgreSQL as the only data store — no Redis, no S3 in v1
- Clerk for authentication — no custom auth
- All endpoints must be behind authentication
- Must deploy on free tiers (Vercel, Railway)

## Definition of Done
- [ ] All API endpoints have request/response TypeScript types
- [ ] Every endpoint returns appropriate HTTP status codes (200, 201, 400, 404, 500)
- [ ] Database migrations run cleanly on a fresh database
- [ ] The feature works on the latest Chrome and Firefox
- [ ] No TypeScript errors (`tsc --noEmit` passes)
