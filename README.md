# Digital Heroes — Web-to-Print Platform

A Next.js full-stack starter implementation of the Digital Heroes Level 2 PRD. It includes a responsive storefront, six configurable product divisions, a live pricing API with volume discounts and VAT, a browser artwork preview, customer and admin demo workspaces, a six-stage production queue, proof approval gating, SVG print output, CSV variable-data merge, and an optional Stripe Checkout API.

> **Important status:** The included browser demo uses localStorage for demo orders and simulated role selection. It is useful for evaluating the UI and core flows locally, but it is not production authentication or a connected live order database until you configure Supabase and wire the documented schema to the UI. Demo checkout does not collect money. The print output is SVG artwork, not a certified press-ready PDF/PNG with bleed/profile validation. Do not represent those demo features as completed production integrations.

## Requirements
- Node.js 20.9+ (Node 22 LTS recommended)
- npm
- A NEW Supabase project for live auth/database/storage
- A NEW Vercel project/account for deployment

## Run locally
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000. You can explore the storefront without credentials. Click **Log in** then **Open admin demo** to inspect the admin queue; use **Sign in as customer** for the customer area. Demo orders persist in this browser via localStorage.

## Backend setup — new Supabase project
1. Create a new project in Supabase. Do not reuse an existing personal project for this assignment.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Project Settings → API, copy Project URL and anon/public key into `.env.local`.
4. Keep the service-role key server-side only. Never prefix it with `NEXT_PUBLIC_`, never commit it, and never expose it to browser code.
5. In Authentication → Providers, enable Email. Configure email confirmation and redirect URLs for localhost and the deployed domain.
6. Create private Storage buckets `customer-artwork` and `production-files`. Add storage policies that scope customer uploads to their own user ID and restrict production files to admins.
7. Sign up using the intended admin email, then run the documented admin-promotion SQL statement in the schema. Do not let users self-select their role.

`lib/supabase.ts` detects public Supabase environment variables. The schema provides the data model and RLS policies; connect UI actions to Supabase before production use. Current UI demo state is intentionally separate so the app can be reviewed without credentials.

## Vercel deployment — new project
1. Push this folder to a new Git repository.
2. Create a new Vercel account/project for the assignment (or use a new project under an account you are authorized to use).
3. Import the repository; framework preset should be Next.js.
4. Add environment variables from `.env.example` in Vercel Project Settings → Environment Variables. Set `NEXT_PUBLIC_SITE_URL` to the final HTTPS domain.
5. Add the deployed URL to Supabase Auth → URL Configuration → Site URL and Redirect URLs.
6. Deploy, then test customer and admin flows in separate browser sessions.

## Optional Stripe
Set `STRIPE_SECRET_KEY` and `NEXT_PUBLIC_SITE_URL` in the environment. The checkout API creates a one-time GBP Checkout Session. Configure a Stripe webhook and persist verified payment events to `payments` before accepting real orders. Never trust client-supplied totals in a live payment flow: recompute from server-side product/configuration data and verify payment webhooks.

## API routes
- `POST /api/pricing` — validates size and quantity; returns unit price, subtotal, discount, VAT and total.
- `POST /api/print-file` — generates a downloadable SVG layout.
- `POST /api/csv-merge` — generates one SVG per CSV row with a Number/Bib/Name column.
- `POST /api/checkout` — demo response without Stripe; Stripe Checkout Session when configured.

## Pricing assumptions to document
This sample uses GBP, 20% VAT, 50/100/500/1000 volume thresholds, illustrative base/unit prices, and a simple area/material multiplier. These are configurable demonstration assumptions, not values supplied by the PRD. Replace them with approved commercial pricing and tax rules before launch.

## Known production work still required
- Connect signup/login and role checks to Supabase Auth; enforce admin authorization server-side.
- Replace localStorage order state with Supabase queries/mutations and verify RLS using separate customer/admin accounts.
- Implement signed, private upload/download URLs and file lifecycle cleanup.
- Expand designer to drag/resize/rotate objects, image/logo upload, supported font/color controls, placeholder fitting rules and print-area clipping.
- Generate press-ready PDF and PNG server-side with product-specific bleed, resolution, colour profiles and safe font embedding; gate every file on proof approval.
- Parse quoted CSV correctly and generate per-record production PDFs/PNGs server-side; add row-level validation and job limits.
- Implement proof version history, change requests, approval identity/timestamp, email notifications, invoices/receipts, Xero export shape, audit trail, reports and archive.
- Add automated tests, accessibility checks, rate limiting, input sanitization, observability, backups and production security review.

## Suggested test checklist
1. Browse all six divisions and configure different materials/sizes.
2. Try quantity 49, 50, 100, 500 and 1000 to verify discounts.
3. Try invalid quantity, zero dimensions and dimensions above 500 cm.
4. Save a quote and verify it appears in the customer dashboard.
5. Approve a proof and verify the job moves to production.
6. Open admin demo, search/filter orders and advance all six pipeline stages.
7. Download SVG artwork and run CSV merge with valid and invalid headers.
8. Test responsive layout at mobile and desktop widths.
9. With Supabase configured, test two separate customers and one admin; confirm no cross-customer access.
10. With Stripe test keys, complete a test payment and verify webhook persistence before production launch.
