# Aesthetic-Blog-Translate

A work-in-progress full-stack blog application for publishing translated research from Russia's Laboratory of Alternative History (lah.ru), covering ancient civilizations, megalithic structures, lost technologies, and pre-historic mysteries. Built as a Replit-style pnpm monorepo.

## What's inside

- `artifacts/blog/` — React + Vite frontend with home, post, archive, category, and search pages
- `artifacts/api-server/` — Express 5 API (health route plus a `/api/posts` route; most endpoints still stubbed)
- `lib/db/` — PostgreSQL schema via Drizzle ORM; `lib/api-spec`, `lib/api-zod`, `lib/api-client-react` — shared OpenAPI/Zod/React client libraries
- `scripts/`, `replit.md` — repo notes and workspace tooling

## Run

Requires pnpm (enforced in `preinstall`) and a `DATABASE_URL` Postgres connection string.

```bash
pnpm --filter @workspace/api-server run dev   # API server on port 5000
pnpm run typecheck                             # full typecheck
```

**Status:** WIP — the front-end pages and data plumbing are scaffolded, but the API beyond `/api/posts` is not implemented.
