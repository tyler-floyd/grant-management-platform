# PRD: Public Services Vertical — MVP

**Label**: `ready-for-agent`

---

## Problem Statement

Government admins have no working system for administering grant programs and reviewing agency submissions. Non-profit agencies have no way to submit required reports, declare spending, or request reimbursement. The platform exists only as documentation — no code has been written, no data model exists, and no workflows are executable. Until the Public Services Vertical MVP is built, neither government staff nor agencies can operate the platform.

---

## Solution

Build the foundational Public Services MVP: a working Turborepo monorepo with a Prisma-backed data schema, a tRPC API layer, and a functional report approval lifecycle. The MVP covers the core loop — Government Admins configure and approve; Agencies fill out and submit — including the Expense → Reimbursement Request two-document financial workflow that is unique to Public Services. Authentication is delegated to Auth0; all business logic lives behind tRPC procedures.

---

## User Stories

### Government Admin

1. As a Government Admin, I want to create an Agency within my Government Entity, so that I can onboard a non-profit to the platform.
2. As a Government Admin, I want to invite the first Agency Admin for a newly created Agency, so that the agency can begin managing their own users.
3. As a Government Admin, I want to create a Program within an Agency and assign it to the Public Services Vertical, so that the agency has a funded initiative to report against.
4. As a Government Admin, I want to define a Report Type (e.g., "Quarterly Expense", "Annual Progress Report") using the structured list editor, so that I control exactly what fields agencies fill out.
5. As a Government Admin, I want to schedule a Report instance from a Report Type, assigned to a specific Program with a due date, so that the agency knows what they need to submit and when.
6. As a Government Admin, I want to view all submitted Reports within my Vertical scope, so that I can manage my approval queue.
7. As a Government Admin, I want to approve a submitted Report, so that it moves to the approved state and the agency is notified.
8. As a Government Admin, I want to reject a submitted Report with a required comment, so that the agency understands what needs to be corrected before resubmitting.
9. As a Government Admin, I want to view the full list of Reports for a Program (draft, submitted, approved), so that I can track the program's reporting history.
10. As a Government Admin, I want to view the Agency Profile for any agency within my scope, so that I can review their organizational information.
11. As a Government Admin, I want to view the Program Profile for any program within my scope, so that I can review the program's details and funding.
12. As a Government Admin, I want to approve or reject a Profile field that an agency has submitted for approval (e.g., a certification upload), so that I can gatekeep changes to sensitive fields.
13. As a Government Admin, I want my access limited to the Verticals I've been assigned, so that I cannot accidentally view or approve Reports for Verticals I don't manage.
14. As a Government Admin scoped only to Public Services, I want to be unable to see Multifamily programs or reports, so that Vertical isolation is enforced.
15. As a Government Admin assigned to all Verticals, I want to act as a super admin, so that I can manage all agencies and programs in the Government Entity.

### Agency Admin

16. As an Agency Admin, I want to invite new users to my agency, so that my staff can access the platform.
17. As an Agency Admin, I want to assign Vertical access to each user within the Verticals my agency has been granted, so that users only see the programs relevant to them.
18. As an Agency Admin, I want to remove a user from my agency, so that former staff cannot access our data.
19. As an Agency Admin, I want to do everything a regular Agency User can do, so that I can directly assist with report submissions when needed.

### Agency User

20. As an Agency User, I want to view all Reports assigned to my Programs within my Vertical access, so that I know what I need to submit.
21. As an Agency User, I want to fill out a Report and save it as a draft, so that I can work on it over multiple sessions before submitting.
22. As an Agency User, I want to submit a completed Report for admin review, so that it enters the approval queue.
23. As an Agency User, I want to see when a submitted Report has been rejected, along with the admin's rejection comment, so that I know what to correct.
24. As an Agency User, I want to edit and resubmit a rejected Report, so that it returns to the approval queue after my corrections.
25. As an Agency User, I want to create an Expense for a specific Reporting Period (month, quarter, or year), declaring our spending and including Recipient allocation line items, so that our budget usage is on record.
26. As an Agency User, I want to see that I cannot create an Expense for a Reporting Period where one already exists for this program, so that accidental duplicates are prevented.
27. As an Agency User, I want to create a Reimbursement Request from an approved Expense, so that we can request the government entity to pay us back for declared spending.
28. As an Agency User, I want to see that the Reimbursement Request is pre-populated from the source Expense, so that I don't have to re-enter the same data.
29. As an Agency User, I want to see that I cannot create a Reimbursement Request from an Expense that has not yet been approved, so that the correct sequential workflow is enforced.
30. As an Agency User, I want to see that I cannot create a second Reimbursement Request from the same Expense, so that the one-to-one relationship is enforced.
31. As an Agency User, I want to view and edit the Agency Profile fields that are freely editable, so that our organizational information stays current.
32. As an Agency User, I want to submit a change to a Profile field marked "requires approval", so that an admin can review and confirm the change.
33. As an Agency User, I want to see that funding amount fields on Program Profiles cannot be directly edited, so that I know a Budget Revision Report is the only way to change them.
34. As an Agency User, I want to create and manage Recipients (people, households, or properties) under my agency, so that they can be referenced in Expense line items.
35. As an Agency User, I want to reference a Recipient created under a different program within the same agency, so that cross-program allocations work without duplicating records.
36. As an Agency User, I want my access limited to the Programs in my assigned Verticals, so that I cannot accidentally view or submit reports for programs I'm not responsible for.

### System / Cross-cutting

37. As the system, I want to send a System Notification email when a new user is invited, so that the invited user can set up their account.
38. As the system, I want to send a System Notification email to Government Admins when an agency submits a Report, so that the admin knows there is work in their queue.
39. As the system, I want to send a System Notification email to the agency when their Report is approved or rejected, so that they are immediately informed of the outcome.
40. As the system, I want to write an audit log entry for every Report status transition, including who made the change and the previous status, so that there is a compliance record for every approval decision.
41. As the system, I want to write an audit log entry for every Profile approval field decision (approved/rejected), including who decided, so that certification changes are auditable.
42. As the system, I want to write an audit log entry for every Locked Field change, noting the Budget Revision Report that caused it, so that every funding amount change is fully traceable.
43. As the system, I want to enforce that all data reads and writes filter by `government_entity_id`, so that one Government Entity's data is never visible to another.

---

## Implementation Decisions

### Monorepo structure

Turborepo workspace with the following packages (all created in this MVP):

```
apps/web/                         Next.js App Router — all Verticals, single deployment
packages/db/                      Prisma schema, migrations, seed
packages/core/                    tRPC router, authorization, report workflow engine
packages/ui/                      Shared React components (structured list editor, report viewer)
packages/notifications/           System Notification email templates (Resend)
packages/verticals/public-services/  PS-specific Report Type defaults and field schemas
```

Multifamily, Single Family, and Loans vertical packages are scaffolded as empty stubs but not implemented in this MVP.

### Data schema (`packages/db`)

Core tables:
- `government_entities` — top-level tenant
- `agencies` — belong to one government entity; have a `vertical_access` array column
- `users` — thin record: `external_id` (Auth0 sub), `role` enum (`GOVERNMENT_ADMIN` | `AGENCY_ADMIN` | `AGENCY_USER`), `agency_id` (nullable), `government_entity_id`, `vertical_access` array
- `programs` — belong to one agency, one vertical enum value
- `recipients` — belong to one agency (not program); referenceable across programs
- `report_types` — belong to a vertical; `field_definitions` JSONB column for the full field tree
- `reports` — belong to a program; `report_type_id` FK; `status` enum (`DRAFT` | `SUBMITTED` | `APPROVED`); `due_date`; `rejection_comment` nullable
- `expenses` — a Report of type Expense; `reporting_period_start`, `reporting_period_end`, `period_type` enum (`MONTHLY` | `QUARTERLY` | `ANNUAL`)
- `reimbursement_requests` — a Report of type Reimbursement Request; `source_expense_id` unique FK (enforces one-to-one at DB level)
- `profile_schemas` — one per Agency or Program; `entity_type` enum, `entity_id`, `field_definitions` JSONB
- `profile_approval_requests` — pending field-level approval submissions; `status` enum (`PENDING` | `APPROVED` | `REJECTED`)
- `locked_field_links` — maps a Profile JSONB field path to the Report Type that is allowed to update it
- `audit_log` — `(user_id, entity_type, entity_id, action, old_value JSONB, new_value JSONB, timestamp)`

Multi-tenancy: every tenant-scoped table carries a `government_entity_id` FK. Application-level queries are responsible for filtering by it. No PostgreSQL Row-Level Security (see ADR-0010).

### Report status machine

```
DRAFT → SUBMITTED → APPROVED
          ↑
       REJECTED (returns to DRAFT with rejection_comment required)
```

Status transitions are enforced in the `core` package report workflow engine, not at the DB level. Allowed transitions: `DRAFT → SUBMITTED` (agency action), `SUBMITTED → APPROVED` (admin action), `SUBMITTED → DRAFT` (admin reject, requires comment). All other transitions are rejected with a domain error.

### Expense → Reimbursement Request workflow

1. Agency creates an Expense Report (status: DRAFT) for a specific Reporting Period.
2. Agency submits the Expense; Admin approves it (status: APPROVED).
3. Agency creates a Reimbursement Request, specifying the source Expense ID.
4. System validates: source Expense must be APPROVED; no existing Reimbursement Request for this Expense (enforced by unique FK).
5. Reimbursement Request is pre-populated from the source Expense's field data.
6. Reimbursement Request goes through its own DRAFT → SUBMITTED → APPROVED lifecycle.

### Locked Field enforcement

Funding amount fields on Program Profiles are Locked Fields. The `locked_field_links` table points from the field's JSON path to the Report Type (Budget Revision) that is allowed to update it. The profile update handler checks this table; if a field being written is a Locked Field target, the write is rejected with a domain error unless it is being applied by the Budget Revision approval handler.

### Authorization model

All tRPC procedures receive a session context containing: `userId`, `role`, `governmentEntityId`, `agencyId` (nullable), `verticalAccess` (array). Procedures assert:
- Government Entity isolation (all queries scoped to `governmentEntityId`).
- Vertical access (procedure checks the user's `verticalAccess` array against the target Vertical).
- Role guards: agency actions blocked for `GOVERNMENT_ADMIN`; admin approval actions blocked for `AGENCY_*` roles.

Auth0 is the identity provider; the platform database stores only `external_id` (the Auth0 `sub` claim) — no passwords or credentials. Session context is hydrated from the Auth0 JWT on each request.

### Notifications (MVP scope)

System Notifications only (Custom Notifications are out of scope for MVP). Implemented in `packages/notifications` using Resend. Events covered: user invitation, Report submitted, Report approved/rejected, Profile approval field approved/rejected.

### Audit log

Written synchronously within the same transaction as the state change it records. Fields: `user_id`, `entity_type`, `entity_id`, `action`, `old_value` (JSONB), `new_value` (JSONB), `timestamp`. Covered in MVP: Report status transitions, Profile approval field decisions, Locked Field changes.

---

## Testing Decisions

### What makes a good test

Tests verify observable behavior through the tRPC public API — they do not reach into Prisma models directly, inspect internal workflow functions, or test that a specific database column was written. A test that passes when behavior is correct and fails when behavior is wrong, regardless of how the internals are restructured, is a good test. Expected values are independent literals (known status strings, specific error codes), never recomputed the same way the production code computes them.

### Test seam — one seam: tRPC router procedures

All tests call tRPC procedures using a server-side caller. The caller is constructed with a synthetic session context (injected role, Vertical access, agency/government entity association) rather than a live Auth0 token. Tests run against a real Prisma client pointed at a dedicated test PostgreSQL database (not mocked). The database is seeded with the minimum required entities before each test; migrations are applied once before the test suite.

This is the highest meaningful seam: it covers authorization guards, business rule enforcement, and persistence in one path. Tests survive internal refactors (renaming a service function, restructuring the workflow engine) as long as the procedure API shape is stable.

### Modules under test

- `packages/core` tRPC router: all procedures for Report lifecycle, Expense creation, Reimbursement Request creation, Profile field updates, Recipient management.
- Authorization guards: role-based and Vertical-based access control on procedures.
- Locked Field enforcement: direct profile writes to Locked Fields are rejected.
- Expense → RFR workflow constraints: pre-approval creation blocked; duplicate RFR blocked.

### Prior art

No existing tests in the codebase (greenfield). The first test cycle establishes the test infrastructure (Prisma test client, session context factory, seed helpers) as tracer bullets, then increments behavior by behavior.

---

## Out of Scope

- **Multifamily, Single Family, Loans Verticals** — package stubs only; no Report Types, no routes, no tests.
- **Structured List Editor UI** — the field builder admin UI is not part of this MVP. Report Types can be seeded directly; the editor UI is a separate deliverable.
- **Custom Notifications** — admin-configured templates with merge fields and Inngest-scheduled jobs are deferred.
- **Analytical reporting and dashboards** — operational dashboard queries and CSV export are deferred until the core workflow is stable.
- **SAML / SSO configuration** — Auth0 is integrated for username/password + MFA; enterprise SSO configuration for individual government entities is deferred.
- **Revision history for Reports** — rejection/resubmit cycles overwrite the draft; no historical snapshots.
- **Multifamily, Single Family, or Loans Report Types** — only Public Services Report Types (Expense, Reimbursement Request, Progress Report, Funding Application, Contract Source Documents, Budget Revision) are defined.

---

## Further Notes

- The `reimbursement_requests.source_expense_id` unique constraint enforces the one-to-one relationship at the database level — the application layer validates the same rule, but the DB constraint is the authoritative guard.
- Auth0 `sub` claim is stored as `external_id` in the `users` table. There are no passwords, hashes, or credential fields in the schema by design (see ADR-0008 and ADR-0018).
- The `field_definitions` JSONB column on `report_types` and `profile_schemas` stores the entire field tree as a single blob. Individual fields are not queryable rows. The `locked_field_links` table is the only relational reference into this blob (see ADR-0013).
- Report Types for the other three Verticals are intentionally undefined — they will be specified when those Verticals are built, not speculatively pre-designed.
- All four Verticals are served from a single Next.js deployment. Per-Vertical access is enforced at the procedure level, not by separate deployments (see ADR-0019).
