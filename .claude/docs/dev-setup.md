# Dev Setup

## Env vars

`.env.local` is set up and working — `npm run dev` / `npm run build` / `npm test` all run locally against real Supabase data.

Vars: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `ADMIN_PASSWORD`, `CRON_SECRET`.

They're marked **Sensitive** in Vercel, so `vercel env pull` won't fetch them (Vercel blocks sensitive vars from syncing to Development). If `.env.local` is lost, re-enter values manually.

## Pre-commit (Husky)

`lint-staged` (ESLint --fix) → Prettier → `npm test`. Blocks the commit on failure.
