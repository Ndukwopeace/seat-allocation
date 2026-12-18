# QuickSeat

Exam seat allocation for universities. An admin sets up exam sessions and a student registry. The app then gives every student a random, unique seat number for each sitting. Staff can look up a seat and print the list. Admins can see who changed what.

The code and database still use the original project name, *SIU Exam Seat Allocation System*. The UI calls it QuickSeat.

## What it does

- **Random seating.** Seat numbers come from a cryptographically secure shuffle. Programs are mixed into one pool, so a student's program never predicts their seat.
- **One seat per student, one student per seat.** The database enforces both rules.
- **Controlled regeneration.** An invigilator can redo an allocation once per session. An admin can redo it any time, but must give a reason.
- **Full history.** Every version of an allocation is kept. An audit log records who generated it, when, and why.
- **Room size.** Set a seat count larger than the class and students spread across the whole room.
- **Bulk import.** Load students or exam timetables from CSV or XLSX, with a row-by-row preview before anything is saved.
- **Export.** Download the active allocation as PDF or Excel.
- **Seat search.** Find any student's seat by name or matric number.
- **Sign-in.** Email and password, or Google. No self-signup.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 16 (App Router, Server Actions), React 19 |
| Language | TypeScript |
| Database | PostgreSQL 16, Prisma 7 with the `pg` adapter |
| Styling | Tailwind CSS 4 |
| Auth | Signed JWT in an HTTP-only cookie (`jose`), `bcryptjs`, Google OIDC with PKCE |
| Files | `exceljs` (import and Excel export), `pdfkit` (PDF export) |
| Validation | `zod` |
| Tests | Node's built-in test runner with `tsx`, against a real Postgres |
| Hosting | Vercel, deployed from GitHub Actions |

> **Next.js 16 note.** This version differs from older Next.js releases. For example, `app/proxy.ts` replaces `middleware.ts`. See [`AGENTS.md`](AGENTS.md) and read `node_modules/next/dist/docs/` before changing framework-level code.

## Quick start

You need Node.js 20 or newer, npm, and either PostgreSQL 16 or Docker.

```bash
git clone https://github.com/Ndukwopeace/seat-allocation.git
cd seat-allocation
npm run env:setup   # creates .env, starts Postgres, migrates, seeds
npm run dev
```

Open <http://localhost:3000>. Sign in with a seeded account:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@siu.test` | `AdminPass123!` |
| Invigilator | `invigilator@siu.test` | `InvigilatorPass123!` |

These accounts exist for local development only. Never seed them into production.

Full setup details, manual steps, and troubleshooting are in [docs/development.md](docs/development.md).

## Roles

| Capability | Admin | Invigilator |
| --- | :---: | :---: |
| View exams and allocations | yes | yes |
| View the audit log | yes | no |
| Search a student's seat | yes | yes |
| Export PDF / Excel | yes | yes |
| Generate an allocation | yes | yes |
| Regenerate | yes, with a reason, no limit | once per session |
| Create exams, edit rosters | yes | no |
| Manage students, programs, users | yes | no |
| Delete an allocation or an exam | yes | no |

## Documentation

| Document | Contents |
| --- | --- |
| [User guide](docs/user-guide.md) | Day-to-day use, screen by screen |
| [Allocation rules](docs/allocation-rules.md) | How seats are assigned, versioning, regeneration limits |
| [Architecture](docs/architecture.md) | Code layout, request flow, auth, design decisions |
| [Data model](docs/data-model.md) | Tables, relations, constraints |
| [Import formats](docs/import-formats.md) | CSV/XLSX columns and validation rules |
| [Development](docs/development.md) | Setup, scripts, testing, conventions |
| [Deployment](docs/deployment.md) | CI/CD, Vercel, production database, first admin |

## Project layout

```
app/            Next.js routes, pages, server actions
  (app)/        Signed-in area: dashboard, exams, students, search, admin
  login/        Email/password and Google sign-in
  proxy.ts      Redirects visitors without a session to /login
lib/            Business logic (allocation, import, export, auth, roster)
prisma/         Schema, migrations, seed script
scripts/        Setup, build, test, DB reset, create-admin
tests/          Business-rule tests
public/         Import templates (CSV)
.github/        CI, CD, and create-admin workflows
docs/           Project documentation
```

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run build:full` | Install, generate, typecheck, lint, build |
| `npm run start:prod` | Migrate, then start the built app |
| `npm run lint` | ESLint |
| `npm test` | Run the test suite (needs a database) |
| `npm run db:seed` | Seed dev data |
| `npm run db:reset` | Drop, migrate, reseed. Destroys data |
| `npm run env:setup` | One-time local environment setup |

## Contributing

1. Branch from `main`.
2. Run `npm run lint` and `npm test` before you push.
3. Open a pull request. CI runs lint, typecheck, build, and tests against Postgres 16.

Merging to `main` deploys to production once CI passes. See [docs/deployment.md](docs/deployment.md).
