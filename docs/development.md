# Development

## Prerequisites

- Node.js 20 or newer (CI uses 22)
- npm
- PostgreSQL 16, or Docker

## Setup

### Automatic

```bash
npm run env:setup
```

This script is safe to rerun. It:

1. Checks Node and npm.
2. Creates `.env` from `.env.example` with a random `SESSION_SECRET`.
3. Starts PostgreSQL (system service, Homebrew, or a Docker container named `siu-seat-allocation-postgres`).
4. Creates the `siu_app` role and `siu_seat_allocation` database for a local install.
5. Runs `npm install`, which also runs `prisma generate`.
6. Applies migrations and seeds dev data. Pass `--no-seed` to skip seeding.

Then start the app:

```bash
npm run dev
```

### Manual

```bash
cp .env.example .env          # then set SESSION_SECRET
npm install
npx prisma migrate deploy
npm run db:seed
npm run dev
```

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | yes | PostgreSQL connection string |
| `SESSION_SECRET` | yes | Signs session JWTs. Use a long random value, for example `openssl rand -hex 32` |
| `GOOGLE_CLIENT_ID` | for Google sign-in | OAuth client id |
| `GOOGLE_CLIENT_SECRET` | for Google sign-in | OAuth client secret |

`.env` is gitignored. Do not commit real secrets.

### Google sign-in

In Google Cloud Console, go to APIs & Services → Credentials → Create OAuth client ID → Web application. Add the redirect URI `<origin>/login/google/callback`, for example `http://localhost:3000/login/google/callback`. Without these variables, password login still works and only the Google button errors.

## Seed data

`prisma/seed.ts` upserts two users, three programs, and five Year 1 students. Passwords are listed in the [README](../README.md#quick-start). Development only.

## Scripts

| Script | What it does |
| --- | --- |
| `scripts/env-setup.sh` | One-time local setup, described above |
| `scripts/dev.sh` | Ensures Postgres is up, then `next dev` |
| `scripts/build.sh` | `npm ci`, `prisma generate`, `next typegen`, `tsc --noEmit`, `eslint`, `next build`. Flags: `--skip-lint`, `--skip-typecheck`. Needs no live database |
| `scripts/start.sh` | `prisma migrate deploy`, then `next start` |
| `scripts/test.sh` | Ensures Postgres is up, then `npm test` |
| `scripts/db-reset.sh` | Drops data, migrates, reseeds. Asks you to type `reset`, or pass `--yes` |
| `scripts/create-admin.ts` | Creates a Google-only admin. See [deployment](deployment.md#first-admin) |

`scripts/lib.sh` holds shared helpers and is not run directly. Defaults can be overridden with `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_HOST`, `DB_PORT`.

## Testing

```bash
npm test
```

Tests run with Node's built-in runner and `tsx`, one file at a time (`--test-concurrency=1`). They use the real database from `.env`.

**Tests delete all data in the target database** through `resetDb()` in `tests/helpers.ts`. Never point `DATABASE_URL` at data you want to keep.

| File | Covers |
| --- | --- |
| `allocation.test.ts` | Uniqueness, empty roster, regeneration limits, admin reasons, race safety, seat count |
| `session-roster.test.ts` | Seeding, add, remove, candidates, archived students |
| `import.test.ts` | Student row validation and commit |
| `session-import.test.ts` | Timetable validation, formats, clashes, commit |
| `students.test.ts` | Create, delete, archive |
| `sessions.test.ts` | Delete exam, delete allocation |
| `users.test.ts` | User creation, duplicates, Google-only |
| `programs.test.ts` | Program creation and duplicates |
| `google-oauth.test.ts` | PKCE and authorization URL |

Run one file:

```bash
node --env-file=.env --import tsx --test tests/allocation.test.ts
```

## Quality checks

```bash
npm run lint
npx tsc --noEmit
npm run build:full   # everything CI runs, except tests
```

`tsc` needs route types from `next typegen`. `build:full` runs it for you.

## Conventions

- Put business rules in `lib/`. Keep pages and actions thin.
- Every Server Action and route handler must call `requireUser`. Do not rely on the proxy.
- Throw a specific error class per business-rule failure. Do not match on message text.
- Keep database invariants in the schema as unique constraints, not only in code.
- Add a migration with every schema change. Commit it.
- Add or update a test for each rule you change.
- Read the Next.js 16 docs in `node_modules/next/dist/docs/` before touching framework conventions. See [`AGENTS.md`](../AGENTS.md).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `SESSION_SECRET environment variable is not set` | Create `.env`, or run `npm run env:setup` |
| `Cannot find module '@/app/generated/prisma/...'` | Run `npx prisma generate` |
| Type errors about `PageProps` | Run `npx next typegen` |
| Cannot connect to Postgres | Check `DATABASE_URL`, and that the service or container is running |
| Google button errors | Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, and add the redirect URI |
| Migrations out of sync locally | `npm run db:reset` (destroys local data) |
