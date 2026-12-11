# Feature Specification: Sales Visit Log

## Summary
Sales reps need a simple way to log customer visits from their phone so managers can see weekly field activity.

## User Stories
- As a sales rep, I log a visit (customer, date, outcome, notes) in under one minute.
- As a sales manager, I see all visits from my team for the current week.

## Functional Requirements
- FR-001: A rep can create a visit with customer name, visit date, outcome (Interested, Not interested, Follow-up) and optional notes.
- FR-002: A rep can edit or delete only their own visits.
- FR-003: A manager can list team visits filtered by week and rep.

## Non-Functional Requirements
- Works on mobile browsers.
- Users sign in with Microsoft Entra ID.

## Out of Scope
- CRM integration and reporting exports.

## Acceptance Criteria
- A rep logs a visit and it appears in the manager's weekly list.
- A rep cannot edit another rep's visit.
