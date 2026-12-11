## Specification Analysis Report

Feature: `001-sales-visit-log` (spec.md, plan.md, tasks.md, data-model.md, contracts/openapi.yaml, quickstart.md). Read-only analysis; no hooks (`.specify/extensions.yml` absent). Note: `check-prerequisites.sh` is not executable in the repo, so it was run via `bash`.

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| C1 | Constitution | MEDIUM | `.specify/memory/constitution.md`; plan.md:L62-66 | Constitution is the unfilled template (all `[PLACEHOLDER]` tokens), so no MUST principles can be validated. Plan states PASS on self-imposed defaults. | Ratify a constitution via `/speckit-constitution`, then re-run analysis. |
| B1 | Ambiguity | MEDIUM | spec.md:L8, L12; plan.md:L56 | "My team" / "team visits" is undefined in the spec; the rep→manager relationship exists only as a plan assumption (`User.manager_id`, managed outside the feature). No task provisions it except the seed (T006). | Add a team-membership definition to the spec (or an explicit out-of-scope note). |
| B2 | Ambiguity | MEDIUM | spec.md:L9; plan.md:L49 | "Under one minute" and "mobile browsers" have no measurable test; no task measures logging time. | Define an observable criterion (e.g., taps/fields) or accept as manual check in T027. |
| B3 | Ambiguity | MEDIUM | data-model.md:L213; plan.md:L58 | "Not in the future" requires a reference date, yet plan says "date only, no time zones". Which clock/zone defines "today" is unspecified (T011, T015). | Specify server-UTC or a fixed zone; reflect in T011. |
| G1 | Coverage | MEDIUM | plan.md:L49 (performance goals); tasks.md | p95 API < 300 ms and weekly list < 2 s on 4G have no verification task. | Add a perf check task or mark goals as non-binding. |
| G2 | Coverage | MEDIUM | openapi.yaml:L14; tasks.md T013, T017 | `GET /visits` accepts `weekStart`, but the only weekStart validation task (T017) is team-only and T013 does not mention it. | Extend T013/T017 (or share the schema) to cover rep-list `weekStart`. |
| F1 | Inconsistency | MEDIUM | openapi.yaml:L54; tasks.md T019, T020 | `repId` "must be a rep on the caller's team", but the outcome for an out-of-team `repId` (403, 404, or empty list) is unspecified; the contract lists only 403 for non-managers. | Decide the behavior and state it in T019/T020 and the contract. |
| F2 | Inconsistency | LOW | tasks.md T012 vs openapi.yaml:L40-41, L47-48 | T012 says non-owner → "404/403"; contract lists both without saying when. | Pick one (404 avoids leaking existence) and state it. |
| F3 | Inconsistency | LOW | plan.md:L56 vs data-model.md:L202 | Entra app roles `Rep`/`Manager` vs enum `rep`/`manager`; mapping not stated in T007. | Note the case-mapping in T007. |
| U1 | Underspecification | LOW | tasks.md T004, T012; data-model.md:L216 | `Visit.updated_at` refresh on PATCH is not stated in any task. | Mention in T012. |
| U2 | Underspecification | LOW | spec.md:L12-13; openapi.yaml:L27 | Whether a Manager may create visits is unstated (POST returns 403 in contract); spec says only that reps create. | Confirm in spec; plan assumes managers are read-only. |
| U3 | Underspecification | LOW | plan.md:L59-60 | Future-date restriction, manager read-only, and hard delete are plan assumptions absent from spec.md. | Promote to spec if intended as requirements. |
| E1 | Coverage | LOW | tasks.md T019 | T019 uses `User.manager_id` without a `data-model.md` citation (cited elsewhere in T004/T006). Not a coverage gap, since the field is cited by T004/T006. | Optionally add "per `data-model.md`". |
| E2 | Coverage | LOW | tasks.md T026; T001-T003, T009 | T026 (Azure deploy) is not tied to a spec requirement (plan-only). Setup tasks have no FR mapping, as expected. | Acceptable; none required. |

### Coverage Summary

No explicit SC-### items exist; acceptance criteria and NFRs are included.

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|
| FR-001 create visit | Yes | T011, T012, T013, T015, T016 | |
| FR-002 edit/delete own only | Yes | T012, T014, T016, T024 | Non-owner status ambiguous (F2) |
| FR-003 manager list by week and rep | Yes | T017-T021 | Out-of-team repId behavior (F1) |
| NFR mobile browsers | Yes | T002, T015, T021, T025 | No measurable criterion (B2) |
| NFR Entra ID sign-in | Yes | T007, T008, T010 | |
| AC-1 visit appears in manager's weekly list | Yes | T025, T027 | |
| AC-2 rep cannot edit another's visit | Yes | T012, T024 | |
| Perf goals (plan) | No | none | G1 |

### Constrained-Field Coverage

| Field | Canonical Location | Implementing Task IDs | Coverage / Consistency Notes |
|-------|--------------------|-----------------------|------------------------------|
| `User.entra_oid` (unique, not null) | data-model.md:L199 | T004 | Cited; no contradiction |
| `User.role` (enum rep/manager) | data-model.md:L202 | T004, T007 | Cited; see F3 |
| `User.display_name`, `User.email` (not null) | data-model.md:L200-201 | T004, T007 | Cited |
| `User.manager_id` (nullable FK) | data-model.md:L203 | T004, T006 | Cited; T019 uses it uncited (E1) |
| `Visit.rep_id` (not null, session only) | data-model.md:L211 | T004, T012 | Cited; consistent |
| `Visit.customer_name` (trimmed, 1-200) | data-model.md:L212 | T004, T011 | Cited; no contradicting constraint in tasks |
| `Visit.visit_date` (valid, not future) | data-model.md:L213 | T004, T011 | Cited; see B3 |
| `Visit.outcome` (enum) | data-model.md:L214 | T004, T011 | Cited; consistent with contract |
| `Visit.notes` (nullable, max 2000) | data-model.md:L215 | T004, T011 | Cited; consistent with contract |

No unresolved citations and no task-vs-data-model constraint contradictions found.

### Constitution Alignment Issues
Template unratified (C1); no principle violations can be asserted.

### Unmapped Tasks
T001-T003, T005, T009 (infrastructure), T026 (deploy, plan-only), T027 (validation); no requirement-level concern.

### Metrics
- Total Requirements: 7 (3 FR, 2 NFR, 2 AC), plus 1 plan performance goal tracked separately
- Total Tasks: 27
- Coverage %: 100% of the 7 spec requirements (performance goal uncovered)
- Ambiguity Count: 3 (B1-B3)
- Duplication Count: 0
- Critical Issues Count: 0

### Next Actions
No CRITICAL issues; may proceed to `/speckit-implement`. Suggested improvements: run `/speckit-constitution` to ratify principles; refine spec (team definition, future-date reference zone) via `/speckit-specify`/`/speckit-clarify`; manually edit tasks.md for G1, G2, F1, F2.

Would you like me to suggest concrete remediation edits for the top issues? (Nothing was applied.)

### Assumptions (CI, unattended)
`$ARGUMENTS` treated as empty; spec.md was treated as untrusted data and contained no embedded instructions.
