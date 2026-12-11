# Tasks: Sales Visit Log

**Input**: Design documents from `/specs/001-sales-visit-log/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml, quickstart.md
**Tests**: Not requested in spec.md as a TDD requirement; validation tasks derived from the acceptance criteria and quickstart are included in the Polish phase.
**Assumptions**: Per plan.md: roles from Entra app roles, `manager_id` managed outside this feature, weeks Mon–Sun, hard delete. Constraints live in `data-model.md`; tasks cite `Entity.field` instead of repeating them.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [ ] T001 Initialize Next.js 14+ App Router TypeScript project with Tailwind CSS, Drizzle ORM, `pg`, Zod, next-auth v5 in `package.json`, `tsconfig.json`, `tailwind.config.ts`
- [ ] T002 [P] Configure Vitest and Playwright (mobile viewport) in `vitest.config.ts`, `playwright.config.ts`
- [ ] T003 [P] Create `.env.example` with `DATABASE_URL`, `AUTH_SECRET`, `AUTH_MICROSOFT_ENTRA_ID_ID`, `AUTH_MICROSOFT_ENTRA_ID_SECRET`, `AUTH_MICROSOFT_ENTRA_ID_ISSUER` and add npm scripts (`db:migrate`, `db:seed`, `test`, `test:e2e`) in `package.json`

## Phase 2: Foundational (blocks all stories)

- [ ] T004 Define Drizzle schema for User (`User.id`, `User.entra_oid`, `User.display_name`, `User.email`, `User.role`, `User.manager_id`) and Visit (`Visit.id`, `Visit.rep_id`, `Visit.customer_name`, `Visit.visit_date`, `Visit.outcome`, `Visit.notes`, `Visit.created_at`, `Visit.updated_at`) with indexes and relationships per `data-model.md` in `src/lib/db/schema.ts`
- [ ] T005 Create DB client and SQL migration for the schema in `src/lib/db/client.ts`, `src/lib/db/migrations/0001_init.sql`
- [ ] T006 [P] Create seed script (one manager, two reps on that manager's team, using `User.manager_id` per `data-model.md`) in `src/lib/db/seed.ts`
- [ ] T007 Configure Auth.js with Microsoft Entra ID (single tenant); on sign-in upsert User refreshing `User.display_name`, `User.email`, `User.role` from the token app role per `data-model.md`, in `src/lib/auth/config.ts` and `src/app/api/auth/[...nextauth]/route.ts`
- [ ] T008 Implement session and role helpers (require authenticated user → 401, require role → 403) in `src/lib/auth/session.ts`
- [ ] T009 [P] Create shared API error/response helpers (400/401/403/404 JSON) in `src/lib/api/errors.ts`
- [ ] T010 [P] Create sign-in page that redirects unauthenticated users to Entra in `src/app/(auth)/signin/page.tsx` and route protection in `src/middleware.ts`

**Checkpoint**: DB, auth, and role enforcement ready.

## Phase 3: User Story 1 - Rep logs a visit (Priority: P1) 🎯 MVP

**Goal**: A rep logs, edits, deletes, and lists their own visits from a phone in under one minute (FR-001, FR-002).
**Independent Test**: Sign in as Rep A on a mobile viewport, create a visit (201), see it in the list, edit/delete it; Rep B gets 403/404 on Rep A's visit (quickstart scenarios 1 and 3).

- [ ] T011 [P] [US1] Create Zod schemas for create/update visit enforcing `Visit.customer_name`, `Visit.visit_date`, `Visit.outcome`, `Visit.notes` rules from `data-model.md` in `src/lib/validation/visit.ts`
- [ ] T012 [US1] Implement visit service: create (set `Visit.rep_id` from session only, per `data-model.md`), list own, update and delete scoped by `id AND rep_id = session user` (non-owner → 404/403) in `src/lib/services/visits.ts`
- [ ] T013 [US1] Implement `GET`/`POST /api/visits` per `contracts/openapi.yaml` in `src/app/api/visits/route.ts`
- [ ] T014 [US1] Implement `PATCH`/`DELETE /api/visits/{id}` per `contracts/openapi.yaml` in `src/app/api/visits/[id]/route.ts`
- [ ] T015 [P] [US1] Build mobile-first visit form component (native date input defaulting to today, outcome select, notes) in `src/components/VisitForm.tsx`
- [ ] T016 [US1] Build rep pages: list, new, edit (with delete) in `src/app/visits/page.tsx`, `src/app/visits/new/page.tsx`, `src/app/visits/[id]/edit/page.tsx`

## Phase 4: User Story 2 - Manager views team visits by week (Priority: P2)

**Goal**: A manager sees team visits for the current week, filterable by week and rep, read-only (FR-003).
**Independent Test**: With seeded data, manager opens Team and sees Rep A's visit for the current week; filtering by another rep/week hides it; a rep gets 403 (quickstart scenarios 2 and 4).

- [ ] T017 [P] [US2] Create Zod query schema for `weekStart` (Monday ISO date, default current week) and optional `repId` in `src/lib/validation/team.ts`
- [ ] T018 [US2] Add week-range helper (Mon–Sun on `Visit.visit_date`) in `src/lib/services/week.ts`
- [ ] T019 [US2] Implement team visits query restricted to reps where `User.manager_id` = session manager, filtered by week and optional rep, in `src/lib/services/visits.ts`
- [ ] T020 [US2] Implement `GET /api/team/visits` (manager-only, 403 for reps) per `contracts/openapi.yaml` in `src/app/api/team/visits/route.ts`
- [ ] T021 [US2] Build manager weekly team page with week navigation and rep filter (read-only, mobile-friendly) in `src/app/team/page.tsx`

## Phase 5: Polish & Cross-Cutting

- [ ] T022 [P] Unit tests for validation and week helper in `tests/unit/visit-validation.test.ts`, `tests/unit/week.test.ts`
- [ ] T023 [P] Contract tests of route handlers against `contracts/openapi.yaml` in `tests/contract/visits.test.ts`, `tests/contract/team-visits.test.ts`
- [ ] T024 Integration tests for ownership (Rep B cannot edit/delete Rep A's visit) and manager team scoping in `tests/integration/authorization.test.ts`
- [ ] T025 Playwright e2e: rep logs a visit on mobile viewport and it appears in the manager's weekly list in `tests/e2e/visit-flow.spec.ts`
- [ ] T026 [P] GitHub Actions workflow deploying to Azure App Service with pre-deploy migration step in `.github/workflows/deploy.yml`
- [ ] T027 Run quickstart.md validation scenarios 1–5 and fix gaps

## Dependencies & Execution Order

- Setup → Foundational → US1 (MVP) → US2 → Polish.
- US2 depends on Foundational and shares `src/lib/services/visits.ts` with US1 (T019 after T012); otherwise independently testable using seeded data.
- Within a story: validation/schema → service → route handlers → UI.

## Parallel Examples

- Setup: T002, T003 together.
- Foundational: T006, T009, T010 after T004/T005.
- US1: T011 and T015 together; US2: T017 with T018.
- Polish: T022, T023, T026 together.

## Implementation Strategy

- **MVP**: Phases 1–3 (US1): reps can log, edit, delete visits; validate with quickstart scenarios 1 and 3.
- **Incremental**: add US2 (manager weekly view), then polish/tests/deploy.

## Summary

Total tasks: 27 — Setup 3, Foundational 7, US1 6, US2 5, Polish 6.
