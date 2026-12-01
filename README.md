# PathTwoFI

A personal finance tracker and blog for a couple working toward financial independence (FIRE).
One app holds the public writing and the private numbers behind it.

## Features

- **Wealthboard**: net worth over time, asset breakdown, cash flow and progress toward a
  FIRE target
- **Goals**: set financial goals and track progress against them
- **Imports**: bring in balances from a balance-sheet file through a mapping wizard, or connect
  bank accounts through Teller
- **Privacy controls**: choose which figures, if any, appear publicly
- **Blog**: rich-text editor (TipTap) with images, tables and task lists, SEO fields and a
  public feed
- **Accounts**: email sign-up, password reset and a profile page via Supabase Auth

## Stack

Next.js (App Router) · React · TypeScript · Tailwind CSS · shadcn/ui (Radix) · TipTap ·
Supabase (Postgres, Auth, Storage) · Teller

## Project layout

```
app/wealthboard/          public wealth view
app/dashboard/            private dashboard: metrics, blogs, wealthboard, settings
app/blog/                 public blog
app/api/webhooks/         bank connection webhooks
components/wealthboard/   charts, import wizard, goals, bank connection UI
supabase/migrations/      schema, RLS policies and functions
docs/prd.md               product requirements
```

## Running locally

```bash
pnpm install
touch .env.local   # add the variables below
pnpm dev
```

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only key |
| `NEXT_PUBLIC_TELLER_APP_ID`, `NEXT_PUBLIC_TELLER_ENVIRONMENT` | Teller Connect (optional) |
| `TELLER_API_BASE_URL`, `TELLER_SIGNING_SECRET` | Teller API and webhook verification (optional) |

Apply the migrations in `supabase/migrations/` before first run.
