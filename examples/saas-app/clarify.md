# Clarify — InvoiceHub
_Date: 2026-02-20_

## Problem
Freelancers and small agencies waste hours creating invoices manually in spreadsheets or Word documents, then tracking payments via email. They need a simple way to create, send, and track invoices without the complexity of full accounting software.

## Out of Scope (v1)
- Multi-currency support
- Tax calculation engine
- Recurring invoices
- Integrations with accounting software (QuickBooks, Xero)
- Mobile app (responsive web only)
- Team/organization features — single user only

## Stack
- Frontend: React 19 + TypeScript + Tailwind CSS
- Backend: Node.js + Express + TypeScript
- Database: PostgreSQL
- Auth: Clerk
- Hosting: Vercel (frontend) + Railway (backend + DB)
- Email: Resend

## Constraints
- Solo developer, 4 hours/day available
- Must launch MVP in 30 days
- Budget: $0 for infrastructure (free tiers only)
- No existing codebase — greenfield project

## Success in 30 Days
A freelancer can sign up, create a branded invoice with their logo, send it via email to a client, and see whether the client has viewed it. Payment is marked manually (no payment gateway in v1).
