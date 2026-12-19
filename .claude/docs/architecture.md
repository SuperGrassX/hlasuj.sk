# Architecture

## DB schema

- **`polls`** — `id`, `question`, `active`, `collect_phone`, `starts_at`, `ends_at`, `phone_retention_days`, `created_at`
- **`poll_options`** — `id`, `poll_id`, `text`, `position`
- **`votes`** — `poll_id`, `option_id`, `timestamp`, `country`, `device_type`, `browser_lang`, `age_group`, `gender`, `phone`, `phone_consent_at`

## Admin auth

Hidden `⋯` menu in the voter header (`VoterPoll`, `src/app/page.tsx`) → `POST /api/admin/login` → sets `admin_token` httpOnly cookie (`sha256(ADMIN_PASSWORD)`, 24h, `sameSite: strict`, timing-safe compare via `checkAdminAuth()` in `src/lib/auth.ts`).

- Cookie = `sha256(ADMIN_PASSWORD)` — fine for a low-stakes single-operator panel, not for sensitive data.
- Whether the login should stay reachable from the public voter UI is open — issue #29.

## Cron

`GET /api/cron/cleanup-phones` — daily 02:00 UTC (`vercel.json`). Nulls `phone` on votes where `ends_at + phone_retention_days` (default 30) has passed. Requires `Authorization: Bearer <CRON_SECRET>`.
