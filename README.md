# Operations Portal

Internal ops surface (reference UI) — single sign-on entry point to data
health, the data explorer, dashboards, reports, and DARA (the chat
analyst). Multi-tenant-ready architecture so customer access can be
layered on later without a re-platform.

**Status:** Foundation phase. See `project_portal.md` in memory for the
full plan and current phasing. Say "portal plan" to resume.

## Stack

- **Next.js 16** (App Router, Turbopack, React 19) — see `AGENTS.md` for the breaking-changes note
- **Supabase** — Postgres + Auth (Google OAuth) + RLS
  (project ref set via `.env.local`)
- **TypeScript** end-to-end
- **Tailwind 4** + custom design tokens
- **Lucide** icons + **framer-motion** for transitions

## Quick start

```bash
npm install
cp .env.local.example .env.local       # fill in SUPABASE keys
npm run dev                            # http://localhost:3000
```

First-time setup: reuse the Google + Supabase OAuth wiring from DARA's
`docs/oauth-setup.md`.

## Layout

```
src/
  app/                     Next.js App Router pages
  components/              Shared UI components
  lib/                     Supabase clients, helpers
public/                    static assets
```

## Convention notes

- **Schema allowlist** — read from `analytics.*`, `data_staging.*`,
  `reference.*`. Never `public.*`, `data_raw.*`, `pipeline.*`, or
  Supabase system schemas.
- **All timestamps shown in ET** — `AT TIME ZONE 'America/New_York'`
  in every query that surfaces user-facing time. Prefer `*_et` columns
  on analytics views.
- **RLS at the DB is the trust boundary** — JWT-bound Supabase client
  for any read serving a user request. Service-role client is for
  admin/cron only.

## Useful commands

| Command | What it does |
|---|---|
| `npm run dev` | Next dev server on `:3000` (Turbopack) |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm start` | Production server (after `build`) |

## Related work

- `data-analyst-reporting-agent/` — DARA, embedded in the portal as the chat surface
- `local-pipeline/` — upstream ETL feeding the `analytics` / `data_staging` schemas
- `report-automation/` — scheduled report generators surfaced through the portal's reports tab
