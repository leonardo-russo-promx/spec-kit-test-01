# Implementation Plan: Sales Visit Log

**Branch**: `001-sales-visit-log` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-sales-visit-log/spec.md`

## Summary

Mobile-friendly web app where sales reps log customer visits (customer, date, outcome, notes) and managers view their team's visits by week and rep. Built as a single Next.js (App Router, TypeScript) app with route handlers as the API, PostgreSQL for storage, Microsoft Entra ID sign-in (Auth.js), deployed to Azure App Service.

## Technical Context

**Language/Version**: TypeScript 5.x, Node.js 20 LTS, Next.js 14+ (App Router)

**Primary Dependencies**: Auth.js (next-auth v5) with Microsoft Entra ID provider, Drizzle ORM + `pg`, Zod, Tailwind CSS

**Storage**: Azure Database for PostgreSQL Flexible Server (PostgreSQL 16)

**Testing**: Vitest (unit/contract), Playwright (end-to-end, mobile viewport), local Postgres or Testcontainers for integration

**Target Platform**: Azure App Service (Linux, Node 20); mobile and desktop browsers

**Project Type**: web-application (single Next.js project, full-stack)

**Performance Goals**: Visit logged in under 1 minute by the user; p95 API < 300 ms; weekly list loads < 2 s on mobile 4G

**Constraints**: Mobile-first responsive UI; Entra ID sign-in only; authorization enforced server-side; no CRM integration or exports

**Scale/Scope**: Assumed tens of reps, a few managers, thousands of visits per year; ~4 screens

**Assumptions** (spec is silent; recorded here):
- Roles come from Entra app roles (`Rep`, `Manager`) in the ID token; team membership (rep → manager) is stored in the app database and managed outside this feature.
- Single Entra tenant.
- Weeks run Monday–Sunday on the visit date (date only, no time zones).
- Visit date may not be in the future; managers have read-only access to visits.
- Deleting a visit is a hard delete.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is still the unfilled template (no ratified principles), so there are no enforceable gates. Self-imposed defaults applied: simplicity (one project, no extra services), tests for the acceptance criteria, server-side authorization. **Result: PASS (no violations).** Re-check after Phase 1: PASS.

## Project Structure

### Documentation (this feature)

```text
specs/001-sales-visit-log/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── openapi.yaml
└── tasks.md             # Created by /speckit-tasks, not by this command
```

### Source Code (repository root)

```text
src/
├── app/
│   ├── (auth)/signin/
│   ├── visits/              # rep: list, new, edit
│   ├── team/                # manager: weekly team list
│   └── api/
│       ├── auth/[...nextauth]/
│       ├── visits/          # GET, POST; [id] PATCH, DELETE
│       └── team/visits/     # GET
├── components/
└── lib/
    ├── auth/                # session + role helpers
    ├── db/                  # schema, migrations, client
    ├── validation/          # Zod schemas
    └── services/            # visit service (authorization + queries)
tests/
├── unit/
├── contract/
├── integration/
└── e2e/
```

**Structure Decision**: Single full-stack Next.js project; route handlers form the API documented in `contracts/openapi.yaml`, and a service layer centralizes ownership/team authorization.

## Complexity Tracking

No constitution violations; none to justify.
