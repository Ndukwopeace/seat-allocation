# Architecture

QuickSeat is a single Next.js app with server-rendered pages, Server Actions for writes, and PostgreSQL behind Prisma. There is no separate API server.

## Layers

```
Browser
  │  pages (React Server Components) + small client components
  ▼
app/proxy.ts            fast redirect for visitors with no valid session
  ▼
Server Actions / route handlers   check the role again, validate input (zod)
  ▼
lib/*                   business logic and database access
  ▼
Prisma → PostgreSQL     constraints and transactions
```

Business rules live in `lib/`, not in pages. Those modules avoid Next-specific imports where possible, so tests and scripts can import them directly. Modules that need request context (`lib/auth.ts`) import `server-only`.

## Directory map

| Path | Role |
| --- | --- |
| `app/layout.tsx` | Root layout and fonts |
| `app/globals.css` | Tailwind and design tokens |
| `app/login/` | Password login action, Google start and callback routes |
| `app/proxy.ts` | Session gate for all non-public routes |
| `app/(app)/layout.tsx` | Signed-in shell: header, bottom nav |
| `app/(app)/page.tsx` | Dashboard: today's exams and counts |
| `app/(app)/sessions/` | Exam list, create, import, detail |
| `app/(app)/sessions/[id]/` | Allocation view, generate controls, roster, export route, audit, danger zone |
| `app/(app)/students/` | Registry, add, import |
| `app/(app)/search/` | Seat search |
| `app/(app)/admin/` | Programs and users |
| `lib/allocation.ts` | Generate, regenerate, history, delete |
| `lib/session-roster.ts` | Roster seeding and edits |
| `lib/import.ts`, `lib/session-import.ts` | Parse, validate, commit imports |
| `lib/export.ts` | PDF and Excel builders |
| `lib/auth.ts`, `lib/password.ts` | JWT session cookie, bcrypt |
| `lib/google-oauth.ts` | Google OIDC with PKCE |
| `lib/students.ts`, `lib/users.ts`, `lib/programs.ts`, `lib/sessions.ts` | CRUD with rules |
| `lib/format.ts` | Labels and date/time formatting |
| `lib/safe-redirect.ts` | Restricts post-login `next` redirects to local paths |
| `lib/prisma.ts` | Prisma client with the `pg` adapter |

## Authentication

1. Password login (`app/login/actions.ts`) checks the bcrypt hash. A Google-only user has a null hash and fails with the same message as a wrong password.
2. Google login (`lib/google-oauth.ts`) uses Authorization Code with PKCE. State and the verifier live in a short-lived cookie scoped to `/login/google`. The ID token is verified against Google's published keys, including issuer, audience, and expiry. The email must be verified and must already exist as a user.
3. Either path sets `siu_session`, an HS256 JWT signed with `SESSION_SECRET`. It is `httpOnly`, `sameSite=lax`, `secure` in production, and valid for 8 hours.
4. `app/proxy.ts` redirects unauthenticated visitors to `/login?next=...`, bounces signed-in users away from `/login`, and sends non-admins out of `/admin`.
5. The proxy is a convenience, not the security boundary. Every Server Action and route handler calls `requireUser()` or `requireUser("ADMIN")` itself (FR-AUTH-04).

## Writes

Writes go through Server Actions, which:

1. Call `requireUser` with the needed role.
2. Validate input with `zod`.
3. Call a `lib/` function.
4. Return an error state or redirect.

Server Action bodies are capped at 10 MB in `next.config.ts` to allow spreadsheet uploads.

## Key design decisions

| Decision | Reason |
| --- | --- |
| Active allocation = highest version | No `isActive` flag to drift out of sync |
| Unique `(session, version)` | The database decides who wins a race |
| Seat numbers drawn from `1..totalSeats` | Spreads students across a larger room |
| Rosters are rows, not derived from year | Per-exam edits without touching the registry |
| Archive instead of delete for seated students | Keeps history and exports accurate |
| Audit log separate from versions | History says *what*, audit says *who and why* |
| Hand-written Google OIDC client | Small, stable flow. Uses `jose`, already a dependency |
| Tests hit real Postgres | Transactions and unique-constraint races cannot be mocked faithfully |

## Import and export flow

Imports are two steps: **preview** parses and validates and returns row errors, then **confirm** re-validates against current data and writes. Validation functions (`validateRows`, `validateSessionRows`) are pure and unit-tested.

Export is a route handler at `/sessions/[id]/export?format=pdf|excel`. It reads the active allocation and returns a file named from the exam label and version.
