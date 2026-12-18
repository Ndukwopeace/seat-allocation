# Deployment

Production runs on Vercel with a managed PostgreSQL database. GitHub Actions builds, tests, migrates, and deploys.

## Pipeline

```
push to main ──► CI ──► CD (only if CI succeeded)
                 │        ├─ npm ci
                 │        ├─ prisma migrate deploy   (production DB)
                 │        ├─ vercel pull / build --prod
                 │        └─ vercel deploy --prebuilt --prod
                 └─ lint, typecheck, build, tests on Postgres 16
```

| Workflow | File | Trigger |
| --- | --- | --- |
| CI | `.github/workflows/ci.yml` | Push to `main`/`master`, pull requests, manual |
| CD | `.github/workflows/cd.yml` | CI completes successfully on `main`/`master`, or manual |
| Create admin | `.github/workflows/create-admin.yml` | Manual only |

Migrations run **before** the new code goes live, so the code never meets a schema it does not expect. CD runs in the `production` GitHub environment and never runs two deploys at once.

## One-time setup

### GitHub secrets

Settings → Secrets and variables → Actions. The CD and Create admin jobs use the `production` environment, so add them there or at repository level.

| Secret | Value |
| --- | --- |
| `VERCEL_TOKEN` | Token from vercel.com/account/tokens |
| `VERCEL_ORG_ID` | `orgId` from `.vercel/project.json` after `vercel link` |
| `VERCEL_PROJECT_ID` | `projectId` from the same file |
| `PRODUCTION_DATABASE_URL` | Production Postgres connection string. If your provider offers pooled and direct URLs, use the **direct** one here, because migrations run poorly through a transaction-mode pooler |

### Vercel environment variables

Settings → Environment Variables, Production scope.

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | Runtime connection string. Use the **pooled** URL if offered. Serverless functions open a new connection per invocation, and a pooler keeps Postgres from running out |
| `SESSION_SECRET` | New random value, for example `openssl rand -hex 32`. Never reuse the dev value |
| `GOOGLE_CLIENT_ID` | Optional, for Google sign-in |
| `GOOGLE_CLIENT_SECRET` | Optional, for Google sign-in |

For Google sign-in, add `https://<your-domain>/login/google/callback` as an authorized redirect URI in Google Cloud Console.

`vercel.json` sets the framework to Next.js, the install command to `npm ci`, and the build command to `next build`.

## First admin

The in-app user page needs an admin to exist already. Bootstrap the first one with the **Create admin** workflow:

1. Open the repository's Actions tab.
2. Choose **Create admin**, then **Run workflow**.
3. Enter the email, and optionally a display name.
4. Run it.

It applies pending migrations and creates a Google-only admin. Sign in with Google using that email. From then on, add users in the app.

To run it from your own machine instead:

```bash
DATABASE_URL=<production-url> node --import tsx scripts/create-admin.ts admin@example.com "Admin Name"
```

The script fails if the email already exists.

## Self-hosting without Vercel

```bash
npm run build:full     # installs, generates, checks, builds
npm run start:prod     # migrates, then starts on port 3000
```

Set `DATABASE_URL` and `SESSION_SECRET` in `.env` or the environment first. Put a TLS-terminating reverse proxy in front. The session cookie is `secure` in production and is not sent over plain HTTP.

## Production checklist

- [ ] `SESSION_SECRET` is unique and random
- [ ] Dev seed accounts (`admin@siu.test`, `invigilator@siu.test`) do **not** exist in production. Do not run `npm run db:seed` there
- [ ] `PRODUCTION_DATABASE_URL` is the direct connection, `DATABASE_URL` the pooled one
- [ ] Database backups are enabled with your provider
- [ ] Google redirect URI matches the production domain
- [ ] First admin created
