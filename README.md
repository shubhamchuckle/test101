# PackOps — Packaging & Inventory Management System

A production-ready internal operations console for a D2C food brand. Tracks packaging inventory across warehouses, manufacturers, and printers; manages purchase orders, production consumption, forecasting, reconciliation, and inventory valuation; sends automated daily reorder alerts.

## Tech Stack

- **Next.js 15** (App Router) + **TypeScript**
- **Tailwind CSS** + **shadcn/ui** primitives
- **Supabase Postgres** + **Supabase Auth** (email + password)
- **Prisma** ORM
- **React Hook Form** + **Zod** validation
- **TanStack Table** + **Recharts**
- **Resend** for transactional emails
- Deployed on **Vercel** with a daily cron job

## Quick start

```bash
# 1. Install
npm install

# 2. Configure env
cp .env.example .env
# fill in DATABASE_URL, DIRECT_URL, NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY,
# RESEND_API_KEY, ALERT_FROM_EMAIL, ALERT_TO_EMAILS, CRON_SECRET

# 3. Push schema + seed
npm run db:push
npm run db:seed

# 4. Run
npm run dev
```

Open <http://localhost:3000>. Create an account at `/signup`, then in Supabase SQL editor promote yourself to admin:

```sql
update public.users set role = 'ADMIN' where email = 'you@example.com';
```

## Supabase setup

1. Create a project at <https://supabase.com>.
2. Settings → API: copy **Project URL** → `NEXT_PUBLIC_SUPABASE_URL` and **anon key** → `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Settings → Database → Connection String → **Transaction** pooler URI → `DATABASE_URL` (append `?pgbouncer=true&connection_limit=1`). Use the **Session** pooler (port 5432) for `DIRECT_URL`.
4. Authentication → Providers: enable **Email**. Optionally disable "Confirm email" for fast onboarding.
5. Authentication → URL Configuration: add `http://localhost:3000` and your Vercel URL to redirect allow-list.
6. Run `npm run db:push` to apply the Prisma schema, then `npm run db:seed` for sample data.

## Vercel deployment

1. Push the repo to GitHub.
2. Import the repo at <https://vercel.com/new>.
3. Add all env vars from `.env.example` in Project Settings → Environment Variables.
4. Deploy. The cron in `vercel.json` runs `/api/cron/reorder-alerts` daily at 08:00 UTC, protected by `CRON_SECRET`.

## Resend setup

1. Create an account at <https://resend.com>, verify your sending domain, copy the API key into `RESEND_API_KEY`.
2. Set `ALERT_FROM_EMAIL` to an address on that domain.
3. Set `ALERT_TO_EMAILS` to comma-separated recipients.

## Roles

| Role        | Permissions                                                           |
| ----------- | --------------------------------------------------------------------- |
| ADMIN       | Full access — edit items, vendors, locations, reconciliations, all writes |
| OPERATIONS  | Create movements, POs, batches, vendors, locations                    |
| VIEWER      | Read-only across the entire app                                       |

New signups default to VIEWER. Promote in Supabase SQL or build a small admin UI.

## Architecture

- **Inventory is never manually edited.** Stock is always computed as the signed sum of `inventory_movements` (`RECEIVED`/`ADJUSTMENT` = +qty, `CONSUMED`/`DAMAGED` = -qty, `TRANSFER` = net zero). See `src/lib/inventory.ts`.
- Receiving a PO and recording a production batch each automatically create the corresponding inventory movements in a single Prisma transaction.
- Forecasting uses 30-day rolling average daily consumption: `recommended_order = max(0, forecast_30d + safety_stock - current)`. See `src/lib/forecast.ts`.
- Cron route `/api/cron/reorder-alerts` walks every active item, gathers those at/below reorder point, and emails a consolidated HTML table via Resend.

## File map

```
prisma/
  schema.prisma       Full data model
  seed.ts             Vendors, locations, items, opening stock, sample PO + batch
src/
  app/                Next.js App Router routes
    (auth)/login      Sign-in page
    (auth)/signup     Sign-up page
    (dashboard)/...   All operational modules
    api/auth/callback Supabase auth callback
    api/cron/...      Daily reorder cron route
  components/         UI, charts, tables, forms, layout
  lib/                prisma, supabase clients, auth helpers, inventory math, forecasting, resend
  server/actions/     Server actions (mutations) with role checks
  middleware.ts       Supabase session middleware + route gating
```

## License

Internal use. Modify freely.
