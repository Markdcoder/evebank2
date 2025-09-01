# EveBank UltraClean Starter

This repo is ready to deploy on Vercel with no extra config.

## What you get
- Next.js 14 (App Router)
- Pages: `/` and `/admin`
- API: `/api/ping`, `/api/health`, `/api/me`, `/api/bootstrap`, `/api/admin/accounts/create`, `/api/webhooks/flutterwave`
- Supabase SQL schema (`supabase/schema.sql`)

## Deploy (do these exactly)
1. Upload **all files at the repo root** (app/, lib/, supabase/, package.json, next.config.js, tsconfig.json, README.md).
2. In Vercel: Import the repo → Framework: Next.js → Build: `npm run build` → Install: `npm install` → Output: blank.
3. Add environment variables from `.env.local.example` (Production).
4. Deploy.

## Sanity checks
- Visit `/api/ping` and `/api/health` → should return JSON `{ "ok": true }`.
- Visit `/` → sign-in page.
- Visit `/admin` → admin form.
