# Quickstart: Validating Sales Visit Log

## Prerequisites
- Node.js 20, PostgreSQL 16 (local or container), an Entra ID app registration with app roles `Rep` and `Manager` (or the test auth stub).
- Env vars: `DATABASE_URL`, `AUTH_SECRET`, `AUTH_MICROSOFT_ENTRA_ID_ID`, `AUTH_MICROSOFT_ENTRA_ID_SECRET`, `AUTH_MICROSOFT_ENTRA_ID_ISSUER`.

## Setup
```bash
npm install
npm run db:migrate     # apply schema from data-model.md
npm run db:seed        # one manager and two reps on that manager's team
npm run dev
```

## Validation scenarios
1. **Log a visit (FR-001)**: sign in as Rep A on a mobile viewport, submit customer, date, outcome. Expect 201 per [contracts/openapi.yaml](./contracts/openapi.yaml) and the visit in Rep A's list; missing outcome or customer returns 400.
2. **Manager weekly list (FR-003, acceptance 1)**: sign in as the manager, open Team. Rep A's visit appears for the current week; filtering by another rep or another week hides it.
3. **Ownership (FR-002, acceptance 2)**: as Rep B, `PATCH`/`DELETE /api/visits/{id}` on Rep A's visit returns 403/404 and leaves it unchanged; Rep A can edit and delete it.
4. **Manager scope**: a rep calling `/api/team/visits` gets 403; a manager cannot edit visits.
5. **Auth**: unauthenticated requests return 401 and the UI redirects to Entra sign-in.

## Automated
```bash
npm run test          # Vitest unit, contract, integration
npm run test:e2e      # Playwright (mobile viewport)
```

## Deploy check
Deploy to Azure App Service (Node 20), set the env vars as App Settings, run migrations, then repeat scenarios 1–3 against the site URL.
