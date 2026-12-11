# Research: Sales Visit Log

No NEEDS CLARIFICATION items remain; stack is given by the user. Spec gaps are resolved as assumptions below.

## Framework
- **Decision**: Next.js App Router with TypeScript, route handlers as API, server components for lists.
- **Rationale**: Required stack; one deployable unit keeps it simple.
- **Alternatives**: Separate SPA + API (more moving parts, rejected).

## Authentication
- **Decision**: Auth.js with Microsoft Entra ID provider (single tenant); roles from Entra app roles claim.
- **Rationale**: Spec requires Entra ID; app roles avoid duplicating role management.
- **Alternatives**: MSAL directly (more boilerplate); App Service Easy Auth (less portable locally, harder to test).

## Team membership
- **Decision**: `users.manager_id` in the database, keyed by Entra object ID.
- **Rationale**: Spec says "my team" but not how defined; a DB column is simplest. Entra group sync is out of scope.
- **Alternatives**: Entra directory `manager` attribute via Graph (extra permissions/consent).

## Database access
- **Decision**: PostgreSQL 16 with Drizzle ORM and SQL migrations; `pg` pool.
- **Rationale**: Type-safe, light, migrations in repo.
- **Alternatives**: Prisma (heavier engine binary on App Service).

## Authorization
- **Decision**: Enforce in service layer: edit/delete use `WHERE id = $1 AND rep_id = $session_user`; non-owner gets 404/403. Team list restricted to reps where `manager_id = session_user`.
- **Rationale**: Satisfies FR-002/FR-003 and the "cannot edit another rep's visit" criterion regardless of UI.

## Week handling
- **Decision**: Week = Monday–Sunday; API takes `weekStart` (ISO date, Monday); default is current week. `visit_date` is a DATE.
- **Rationale**: Avoids time-zone ambiguity.

## Mobile UX
- **Decision**: Mobile-first Tailwind forms with native date input and select for outcome; defaults date to today to meet the under-one-minute goal.

## Hosting
- **Decision**: Azure App Service (Linux, Node 20) with Azure Database for PostgreSQL Flexible Server; secrets in App Settings / Key Vault references; TLS enforced; Managed Identity optional for DB later. CI deploy via GitHub Actions `azure/webapps-deploy`; run migrations as a pre-deploy step.
- **Alternatives**: Container Apps (not requested).

## Testing
- **Decision**: Vitest for validation and service logic, contract tests against the OpenAPI file, Playwright with a mobile viewport for the two acceptance criteria, auth stubbed in tests.
