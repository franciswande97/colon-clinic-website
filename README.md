<div align="center">

# 🌿 The Colon Clinic — Booking & Payments

**Customers book and pay online. The owner manages everything from a live dashboard.**

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![PayFast](https://img.shields.io/badge/PayFast-payments-0B3D91)

</div>

> **Status:** built and tested end to end in the PayFast **sandbox**. Not yet live; no real payments processed.

<!-- Add screenshots to docs/screenshots/ and uncomment:
![Booking flow](docs/screenshots/booking.png)
![Admin dashboard](docs/screenshots/dashboard.png)
-->

## What it does

A wellness clinic was taking bookings on WhatsApp and chasing deposits by hand. This replaces that:

- **Customers** pick a service, date and time, then pay a 50% deposit or the full amount, 24/7.
- **The owner** signs in to a dashboard that updates live, marks sessions complete, and blocks dates.
- **PayFast** handles card details, so they never touch this code.

## How a visitor becomes a paid customer

```mermaid
flowchart TD
  A["Visitor picks service, date and time"] --> B["Details validated in the browser"]
  B --> C["Booking saved as pending<br/>(the database sets the real price)"]
  C --> D["Edge Function signs the payment"]
  D --> E["PayFast hosted payment page"]
  E --> F["PayFast notifies our server"]
  F --> G["Server verifies, then confirms the booking"]
  G --> H["Dashboard updates live"]
```

| Step | Frontend | Backend |
|---|---|---|
| Choose and enter details | React form, Zod validation, past slots hidden | |
| Save booking | Insert with the public key | Triggers set the price, force `pending`, rate-limit |
| Pay | Posts a signed form to PayFast | Edge Function signs it; secrets stay server-side |
| Confirm | Success page, Google Calendar link | Webhook checks signature, amount and PayFast, then confirms |
| Manage | Admin dashboard (Supabase Auth) | Row Level Security, realtime updates |

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS 4, shadcn/ui, React Router, React Hook Form, Zod |
| Backend | Supabase: PostgreSQL, Auth, Realtime, Edge Functions (Deno) |
| Payments | PayFast |
| Design | Figma Make |

## Security in brief

- **The browser never sets the price.** A database trigger does, so a customer cannot pay less.
- **A booking is confirmed only when** the signature, merchant, PayFast's own check and the amount all pass.
- **Least privilege.** Customers can only create pending bookings; only the signed-in admin can read or manage them.
- **Secrets stay on the server**, never in the frontend or this repository.

## Problems solved

- **MD5 in Deno.** PayFast needs MD5 signatures, which Deno does not support, so I wrote one in TypeScript.
- **Signature mismatch.** Paid bookings stayed `pending`. The logs showed that field order had changed; preserving PayFast's order fixed it.
- **Price tampering.** The first design trusted the amount sent by the browser; pricing now lives in the database.

## Roadmap

- One client per treatment time slot
- Admin-editable prices and specials
- Automated confirmation, follow-up and review emails
- Anonymous, verified client testimonials
- SEO setup and production deployment

## How this was built

Built with AI pair-programming (Claude). I made the product decisions, designed the interface, tested every flow in the sandbox, debugged from server logs, and reviewed the code for security issues. I own the result.

**Author:** Francis, BSc IT student, Johannesburg · [@franciswande97](https://github.com/franciswande97)
