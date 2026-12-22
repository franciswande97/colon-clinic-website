<div align="center">

# 🌿 The Colon Clinic — Booking & Payments Platform

**A full-stack appointment system where a visitor becomes a paid, confirmed customer in under two minutes — with server-verified payments and a live admin dashboard.**

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_6-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PayFast](https://img.shields.io/badge/PayFast-Payments-0B3D91)
![Status](https://img.shields.io/badge/status-tested_in_sandbox-orange)

</div>

---

## Table of contents

1. [Overview](#overview)
2. [Highlights](#highlights)
3. [Architecture](#architecture)
4. [From visitor to paid customer](#from-visitor-to-paid-customer)
5. [The stack, backend to frontend](#the-stack-backend-to-frontend)
6. [Security design](#security-design)
7. [Engineering challenges solved](#engineering-challenges-solved)
8. [Data model](#data-model)
9. [Project structure](#project-structure)
10. [Getting started](#getting-started)
11. [Roadmap](#roadmap)
12. [How this was built](#how-this-was-built)

---

## Overview

A wellness clinic was taking bookings by WhatsApp and phone, chasing deposits by hand and losing slots to no-shows. This project replaces that with a single system:

- **Customers** book a service, pick a date and time, and pay a 50% deposit or the full amount online, 24/7.
- **The clinic owner** gets a protected dashboard that updates live as bookings and payments arrive.
- **The money** is handled by PayFast. Card details never touch this codebase.

> **Status:** built and tested end to end in the PayFast **sandbox**. It has not been deployed to production yet, and no real payments have been processed.

<!--
SCREENSHOTS — add images to docs/screenshots/ and uncomment:

| Booking flow | Admin dashboard |
|---|---|
| ![Booking](docs/screenshots/booking.png) | ![Dashboard](docs/screenshots/dashboard.png) |
-->

## Highlights

| | |
|---|---|
| 🧾 **Three-step booking flow** | Service → date & time → details → payment, validated at every step with Zod |
| 💳 **Deposit or full payment** | Customer chooses 50% now or 100% now; the balance due on arrival is tracked |
| 🔐 **Server-verified payments** | A booking is only confirmed after signature, merchant, PayFast-server and amount checks all pass |
| 🛡️ **Database-enforced pricing** | The browser cannot choose what it pays; a Postgres trigger sets the price |
| 📊 **Live admin dashboard** | Supabase Auth login, realtime booking feed, status management, revenue stats |
| 🗓️ **Availability control** | Daily booking cap, blocked dates, past time slots hidden |
| 🔁 **Idempotent webhooks** | PayFast retries can never double-confirm a booking |
| 📅 **Convenience touches** | "Add to Google Calendar" on the success page, WhatsApp chat button |

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    A["React + TypeScript app"]
  end
  subgraph Supabase
    B[("Postgres<br/>RLS + triggers")]
    C["Auth"]
    D["Realtime"]
    E["Edge Function<br/>generate-payfast-signature"]
    F["Edge Function<br/>payfast-itn"]
  end
  G["PayFast"]

  A -- "1 insert booking" --> B
  A -- "2 invoke with bookingId" --> E
  E -- "read trusted booking" --> B
  E -- "3 signed payment fields" --> A
  A -- "4 POST hidden form" --> G
  G -- "5 ITN webhook" --> F
  F -- "validate notification" --> G
  F -- "6 confirm booking" --> B
  B --> D
  D -- "live updates" --> A
  A -- "admin login" --> C
```

## From visitor to paid customer

The whole journey, one hop at a time.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant UI as React app
    participant DB as Supabase Postgres
    participant SIG as Edge Function<br/>generate-payfast-signature
    participant PF as PayFast
    participant ITN as Edge Function<br/>payfast-itn
    actor A as Clinic owner

    V->>UI: Choose service, date and time
    UI->>UI: Validate (Zod), hide past slots
    V->>UI: Enter details, pick deposit or full
    UI->>DB: INSERT booking
    DB->>DB: Triggers fix price, force pending, rate limit, availability
    UI->>SIG: invoke(bookingId)
    SIG->>DB: Read booking (service role)
    SIG-->>UI: Signed payment fields
    UI->>PF: POST hidden form
    V->>PF: Pays on PayFast's hosted page
    PF->>ITN: Payment notification (ITN)
    ITN->>ITN: Verify signature and merchant
    ITN->>PF: Ask PayFast to validate
    ITN->>DB: Check amount, set status confirmed
    PF-->>V: Redirect to success page
    DB-->>A: Realtime update on dashboard
```

### Stage by stage

**1. Browse and choose** — *Frontend*
The visitor picks a service, a date and a time. Past dates are blocked, and on the current day any time slot that has already passed (plus a 30-minute buffer) is hidden. Blocked and fully booked dates are shown as unavailable.

**2. Enter details** — *Frontend*
React Hook Form and Zod validate names, email format and South African phone numbers before the visitor can continue.

**3. Create the booking** — *Frontend → Database*
The app inserts a `pending` booking using only the public (anon) key. Row Level Security allows exactly one thing for anonymous users: inserting a pending booking. They cannot read or change anything.

**4. The database takes control** — *Backend*
A `BEFORE INSERT` trigger overwrites the service name, price, amount to pay and balance from the `services` table, forces `status = 'pending'`, and rejects unknown services. Two more triggers enforce the per-email rate limit and the daily booking cap.

**5. Sign the payment** — *Edge Function*
The browser sends only the booking ID. The function reads the booking with the service role key, checks it is still `pending`, builds PayFast's payment fields, and signs them (MD5, implemented in TypeScript because Deno's Web Crypto does not provide it). The merchant key and passphrase never reach the browser.

**6. Hand off to PayFast** — *Frontend*
The app builds a hidden form from the signed fields and POSTs it to PayFast's hosted payment page. The customer pays there, so card data never touches this system.

**7. Verify the payment** — *Edge Function (webhook)*
PayFast calls the ITN endpoint. A booking is confirmed only if all of these pass: status is `COMPLETE`, the signature matches, the merchant ID is ours, PayFast's own validation endpoint confirms the notification, the amount paid equals the stored amount, and the booking is still pending.

**8. Confirm** — *Database → Frontend*
The booking becomes `confirmed`. The customer lands on the success page with an "Add to Google Calendar" link, and the owner sees the booking appear on the dashboard in real time.

**9. Manage** — *Frontend (admin)*
The owner signs in, sees confirmed, pending and completed bookings with revenue totals, marks sessions complete or cancelled, and sets a daily booking limit and blocked dates.

## The stack, backend to frontend

| Layer | Technology | Responsibility |
|---|---|---|
| **Data** | PostgreSQL (Supabase) | Bookings, services and settings; constraints and triggers |
| **Access control** | Row Level Security | Customers can only create pending bookings; only the signed-in admin can read or manage them |
| **Business rules** | Postgres triggers | Server-side pricing, status control, rate limiting, daily cap |
| **Server logic** | Supabase Edge Functions (Deno) | Payment signing and payment verification |
| **Payments** | PayFast | Hosted card payment page and payment notifications |
| **Identity** | Supabase Auth | Admin login and protected routes |
| **Live updates** | Supabase Realtime | Dashboard refreshes without a page reload |
| **Client logic** | React 18, TypeScript, React Router 7 | Routing, booking flow, dashboard |
| **Forms** | React Hook Form + Zod | Per-step validation |
| **UI** | Tailwind CSS 4, shadcn/ui (Radix) | Responsive interface designed in Figma Make |
| **Tooling** | Vite 6, Git | Build and development |

## Security design

Payments are where mistakes cost real money, so the trust model is explicit:

- **Never trust the browser.** The amount, service name and booking status are set by the database, not by the client.
- **Least privilege.** Anonymous users have a single permission: insert a pending booking. Everything else needs the admin session.
- **Secrets stay server-side.** The PayFast merchant key, passphrase and service role key live in Supabase secrets, never in the frontend bundle or the repository.
- **Defence in depth on payments.** Signature, merchant ID, PayFast server validation, amount match and status check must all pass before a booking is confirmed.
- **Idempotent webhooks.** A repeated notification for an already confirmed booking is acknowledged and ignored.
- **No sensitive logging.** The webhook never logs the string it hashes, because it contains the passphrase.
- **Abuse limits.** Three bookings per email per hour and a daily cap are enforced in the database.

## Engineering challenges solved

<details>
<summary><b>MD5 signatures in a runtime that does not support MD5</b></summary>

PayFast requires MD5 signatures. Deno's Web Crypto API rejects MD5, so the Edge Function crashed with `Unrecognized algorithm name`. The fix was a pure TypeScript MD5 implementation, verified against Node's `crypto` on test strings.
</details>

<details>
<summary><b>"Signature mismatch" on payment notifications</b></summary>

Paid bookings stayed `pending`. The function logs showed a signature mismatch: converting the notification into a plain object before hashing changed the field order. Iterating `URLSearchParams` directly preserves PayFast's order, and the hashes then matched.
</details>

<details>
<summary><b>A price-tampering vulnerability</b></summary>

The first design trusted the amount sent by the browser, so a caller could pay R1 for a R750 session and still get a confirmed booking. The redesign moved pricing into the database (trigger on insert) and added an amount check in the webhook.
</details>

<details>
<summary><b>Row Level Security that silently did nothing</b></summary>

The rate-limit and daily-cap triggers ran as the customer, who cannot read the bookings table, so they always counted zero rows and never fired. Marking them `SECURITY DEFINER` fixed it. A related policy only applied to the anonymous role, which left the signed-in admin unable to read settings.
</details>

<details>
<summary><b>Past time slots on the same day</b></summary>

Found while testing as a real customer: at 9 PM a visitor could still pick a 4 PM slot for today. Slots are now filtered against the current time with a buffer.
</details>

## Data model

| Table | Purpose | Key points |
|---|---|---|
| `bookings` | One row per appointment | `status`: pending → confirmed → completed or cancelled; stores amount paid, balance due and the PayFast payment ID |
| `services` | Single source of truth for prices | Editable by the admin only; read by the booking flow and by the pricing trigger |
| `clinic_settings` | Owner-controlled rules | Daily booking limit, blocked dates, deposit percentage |

## Project structure

```
.
├── src/
│   ├── app/
│   │   ├── App.tsx                    # Routes and landing page sections
│   │   └── components/
│   │       ├── BookingForm.tsx        # 3-step booking and payment hand-off
│   │       └── ui/                    # shadcn/ui component library
│   ├── components/admin/
│   │   └── ProtectedRoute.tsx         # Blocks the dashboard without a session
│   ├── lib/
│   │   ├── supabase.ts                # Supabase client
│   │   ├── booking.ts                 # Create booking, availability queries
│   │   ├── validation.ts              # Zod schemas (SA phone, email, names)
│   │   └── auth.tsx                   # Auth context
│   ├── pages/
│   │   ├── AdminLogin.tsx
│   │   ├── AdminDashboard.tsx
│   │   ├── BookingSuccess.tsx
│   │   └── BookingCancelled.tsx
│   └── styles/
└── supabase/
    ├── functions/
    │   ├── generate-payfast-signature/index.ts
    │   ├── payfast-itn/index.ts
    │   └── _shared/cors.ts
    └── migrations/
        ├── 000_baseline.sql           # Tables, RLS, helper trigger
        └── 001_payment_security.sql   # Pricing, integrity and security rules
```

## Getting started

**Prerequisites:** Node.js 20+, a Supabase project, the Supabase CLI, and a [PayFast sandbox](https://sandbox.payfast.co.za) merchant account.

**1. Install**

```bash
git clone https://github.com/franciswande97/colon-clinic-website.git
cd colon-clinic-website
npm install
```

**2. Create the database** — in the Supabase SQL Editor, run `supabase/migrations/000_baseline.sql`, then `001_payment_security.sql`. Then create an admin user under Authentication → Users and enable Realtime on the `bookings` table.

**3. Configure the frontend** — create `.env` (it is git-ignored):

```bash
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_PAYFAST_URL=https://sandbox.payfast.co.za/eng/process
```

**4. Configure and deploy the Edge Functions**

```bash
supabase link --project-ref YOUR-PROJECT-REF

supabase secrets set PAYFAST_MERCHANT_ID=your-sandbox-merchant-id
supabase secrets set PAYFAST_MERCHANT_KEY=your-sandbox-merchant-key
supabase secrets set PAYFAST_PASSPHRASE=your-passphrase
supabase secrets set SITE_URL=http://localhost:5173

supabase functions deploy generate-payfast-signature --no-verify-jwt
supabase functions deploy payfast-itn --no-verify-jwt
```

`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are provided to Edge Functions automatically. The webhook defaults to PayFast's sandbox; set `PAYFAST_SANDBOX=false` when going live.

**5. Run**

```bash
npm run dev
```

### Testing a payment in the sandbox

1. Open the site in a private window and book with an email that is **not** your PayFast merchant email. PayFast rejects a merchant paying themselves.
2. On PayFast's page, sign in with the sandbox buyer account from PayFast's developer documentation.
3. Check that the booking shows as `confirmed` in the dashboard and that the `payfast-itn` function logs say "Booking confirmed".

## Roadmap

- [ ] Time-slot model: one client per treatment slot, with slot blocking from the dashboard
- [ ] Admin-editable prices and seasonal specials, with the site reading prices from the database
- [ ] Automated emails: booking confirmation, follow-up and review request
- [ ] Verified, anonymous client testimonials
- [ ] SEO: indexing fix, structured data, sitemap
- [ ] Production deployment, restricted CORS, admin MFA
- [ ] Automated tests for the database security rules

## How this was built

This project was built with AI pair-programming (Claude). My part was the product and architecture decisions, designing the interface in Figma Make, testing every flow end to end in the sandbox, debugging from server logs, and reviewing the code for security problems. I can explain every design choice above, and I own the result. The challenges section lists the real bugs found along the way.

## Author

**Francis** — BSc Information Technology student, Johannesburg.
GitHub: [@franciswande97](https://github.com/franciswande97)

---

<sub>Client project, shared as a portfolio piece. Payment credentials and client data are not included.</sub>
