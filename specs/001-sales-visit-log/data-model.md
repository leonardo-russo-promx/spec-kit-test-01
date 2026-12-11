# Data Model: Sales Visit Log

## User
| Field | Type | Notes |
|---|---|---|
| id | uuid PK | |
| entra_oid | text, unique, not null | Entra object ID from token |
| display_name | text, not null | |
| email | text, not null | |
| role | enum(`rep`,`manager`) | from Entra app role |
| manager_id | uuid FK → User.id, nullable | set for reps; defines "team" |

Upserted on sign-in (role/name refreshed from token); `manager_id` managed outside this feature.

## Visit
| Field | Type | Validation |
|---|---|---|
| id | uuid PK | |
| rep_id | uuid FK → User.id, not null | set from session, never from client input |
| customer_name | text, not null | trimmed, 1–200 chars |
| visit_date | date, not null | valid date, not in the future |
| outcome | enum(`interested`,`not_interested`,`follow_up`) | required (FR-001) |
| notes | text, nullable | max 2000 chars |
| created_at / updated_at | timestamptz | |

Indexes: `(rep_id, visit_date)`, `(visit_date)`.

## Relationships
- User (manager) 1—N User (rep) via `manager_id`.
- User (rep) 1—N Visit.

## Rules
- Only `rep_id = current user` may update/delete a Visit (FR-002).
- Managers read visits where `Visit.rep_id` is in their team, filtered by week (Mon–Sun on `visit_date`) and optional rep (FR-003). Managers cannot modify visits.
- Delete is a hard delete.
