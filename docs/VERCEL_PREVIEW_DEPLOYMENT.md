# Vercel Preview Deployment Notes

This project deploys from the repository root on Vercel.

Vercel project root:

```text
.
```

The root `package.json` starts the Express app through `src/server.js`. The React staff console lives under `client/` and is built into `public/app` with:

```powershell
npm run frontend:build
```

`vercel.json` sets the Vercel framework preset to Express and uses that existing frontend build command. It does not change the app architecture.

## Required Vercel Environment Variables

Preview and production deployments require:

```text
APP_SESSION_SECRET
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
```

`APP_SESSION_SECRET` must be at least 32 characters and must not use the public placeholder from `.env.example`.

The `DB_*` values must point to a MySQL-compatible database that is reachable from Vercel. The local `.env` defaults to `127.0.0.1`, which only works for the offline Windows deployment and cannot back a hosted Vercel deployment.

## Production Promotion Gate

Do not promote a Vercel preview deployment to production until:

1. A Vercel-reachable MySQL database has been explicitly approved and configured.
2. The schema and seed/migration process has been run against that database.
3. Health, main UI, login, and at least one authenticated core API route pass on the live deployment.
4. The project owner confirms that cloud hosting is acceptable for this deployment target.

The existing project documentation is written for an offline Windows barangay-office deployment, so Vercel should be treated as a preview-only target until those production conditions are met.

## Deployment Protection

If a preview URL redirects to `vercel.com/login`, the deployment exists but is protected by Vercel authentication. Public smoke tests will only reach the app after the project owner signs in, disables preview protection for the deployment, or configures an approved protection-bypass mechanism.
