**hlasuj.sk** — anonymous Slovak polling app, live at [hlasuj-sk.vercel.app](https://hlasuj-sk.vercel.app). No accounts, cookies or IP tracking — privacy is a core feature. Always work from `C:\Users\Admin\hlasuj-sk`.

## Next.js 16 — not the version you know

Read the relevant guide in `node_modules/next/dist/docs/` before writing Next code; heed deprecation notices.

- `cookies()`, `headers()`, `params`, `searchParams` must be awaited
- `middleware.ts` → `proxy.ts`; export must be named `proxy`
- `next build` no longer runs ESLint — use `npm run lint`

## Reference (read when relevant)

- [Dev setup](.claude/docs/dev-setup.md) — `.env.local`, why `vercel env pull` fails, Husky pre-commit
- [Architecture](.claude/docs/architecture.md) — DB schema, admin auth, cron job
- [TASKS.md](TASKS.md) — backlog + known issues, cross-referenced to GitHub issues

## Workflow

- **UX/feature work**: options + tradeoffs + a recommendation before implementing. Skip for trivial fixes (typos, null guards).
- Test locally (`npm run dev`) before pushing — push-to-Vercel-to-test cycles burn commits.
- **Commits**: a fix and its TASKS.md/issue-close update go in one commit unless real time passed. Create GitHub issues before referencing their number.
- **close-issue runs proactively**: when an issue is done, close it + update TASKS.md without asking — unless the user said they want to test that issue first.

## After every task

Give a code change summary: what changed + where, the key snippet, why this approach, what it fixes, any migrations/env vars/manual steps. Goal: the user understands the code, not just that it was done.
