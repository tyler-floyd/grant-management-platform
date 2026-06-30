# PRD: Grant Management Platform — Full Scope

**Label**: `ready-for-agent`

---

## Problem Statement

Government entities that administer grant programs across housing, social services, and lending have no unified, configurable platform for managing agencies, programs, and the reporting obligations attached to them. Non-profit agencies receiving government grants operate across multiple programs in multiple functional areas, but have no single system for fulfilling their reporting obligations — submitting expense declarations, requesting reimbursements, tracking funding revisions, and maintaining their organizational profiles. Compliance requirements (audit trails, formal approval workflows, locked funding amounts) cannot be met with general-purpose tools like spreadsheets or email.

---

## Solution

A multi-tenant, configurable grant management platform that serves both sides of the government-agency relationship:

- **Government side**: configure the platform (define Report Types, schedule Reports for programs, approve submissions, set up notifications, manage agencies and users).
- **Agency side**: fill out and submit Reports, declare spending, request reimbursements, maintain agency and program profiles.

The platform is organized into four **Verticals** — Public Services, Multifamily, Single Family, and Loans — each a separate module on a shared core (agencies, users, the report approval workflow, and the structured list editor). A single deployment serves multiple Government Entities, each fully isolated from the others.

---

## User Stories

### Platform setup & tenant management

1. As a platform operator, I want a single deployment to serve multiple Government Entities without any data leaking between them, so that the platform is commercially viable as a SaaS product.
2. As a platform operator, I want each Government Entity to be provisioned independently, so that onboarding a new government client does not affect existing tenants.
3. As a Government Admin, I want my view of the platform to be limited to my Government Entity's agencies, programs, and reports, so that data from other government entities is never visible to me.

### Agency & user management

4. As a Government Admin, I want to create an Agency within my Government Entity, so that I can onboard a non-profit to the platform.
5. As a Government Admin, I want to grant an Agency access to one or more Verticals when creating or editing it, so that the Agency's ceiling of program types is established.
6. As a Government Admin, I want to invite the first Agency Admin for a newly created Agency, so that the agency can begin self-managing their users.
7. As a Government Admin, I want to be able to add or remove users within any Agency in my Government Entity, so that I have an override path when needed without going through the Agency Admin.
8. As an Agency Admin, I want to invite new staff members to my agency, so that my team can access the platform.
9. As an Agency Admin, I want to assign Vertical access to each user — limited to the Verticals my agency has been granted — so that each person only sees the programs they're responsible for.
10. As an Agency Admin, I want to remove a user's access when they leave the organization, so that former staff cannot access agency data.
11. As an Agency Admin, I want to reassign a user's Vertical access as their responsibilities change, so that access stays aligned with actual work.
12. As a new user, I want to receive an invitation email with instructions to set up my account, so that I can log in without requiring support.
13. As any authenticated user, I want to log in with MFA enforced, so that access to government grant data is appropriately secured.

### Vertical access & permissions

14. As a Government Admin, I want my own access limited to the Verticals I've been assigned, so that I cannot approve reports or access programs outside my scope.
15. As a Government Admin assigned to all Verticals, I want to act as a super admin, so that I can manage all agencies and programs in the Government Entity without restriction.
16. As an Agency User, I want to see only Programs and Reports within my assigned Verticals, so that the interface is focused and I cannot accidentally act on programs I don't manage.
17. As a Government Admin, I want to see that expanding or restricting an Agency's Vertical access does not automatically change existing user assignments — Agency Admins manage user assignments within the new ceiling — so that changes are intentional, not automatic.

### Report Type configuration (Structured List Editor)

18. As a Government Admin, I want to create a Report Type within a Vertical, giving it a name and defining its field structure, so that agencies have a consistent form to fill out.
19. As a Government Admin, I want to add sections and fields to a Report Type using the structured list editor, so that I can organize the form logically.
20. As a Government Admin, I want to reorder fields and sections using up/down buttons in edit mode, so that the layout matches my intended reading order.
21. As a Government Admin, I want to choose from the following field types when building a Report Type: text (single line), text area (multi-line), number, currency, date, yes/no toggle, dropdown (from a configured list), file upload (single or multiple), recipient line items, calculated/derived, conditional, and table (grid with typed cells), so that every data capture need in the grants domain is covered.
22. As a Government Admin, I want to mark individual fields as required or optional, so that agencies cannot submit incomplete reports.
23. As a Government Admin, I want to configure a conditional field that only appears when another field has a specific value, so that form complexity is hidden until it's relevant.
24. As a Government Admin, I want to configure a calculated/derived field that is read-only and computed from other fields in the same form, so that totals and derived values are always consistent.
25. As a Government Admin, I want to configure a table field where I define typed columns (any of the supported field types), and agencies can add rows, so that repeating structured data like budget line items can be captured cleanly.
26. As a Government Admin, I want to configure a recipient line items field, where each row links to a Recipient record and captures an amount, so that funding allocations to beneficiaries are formally recorded.
27. As a Government Admin, I want agencies to see the form fields but not be able to enter the field editor or reorder fields, so that the configured structure is preserved.
28. As a Government Admin, I want to edit an existing Report Type's field structure, so that forms can evolve as program requirements change.
29. As a Government Admin, I want to configure the Agency Profile and Program Profile field structures using the same structured list editor, so that profile pages are as configurable as Reports.
30. As a Government Admin, I want to mark a Profile field as "requires approval", so that agency changes to sensitive fields (like certification uploads) are gated by an admin review.
31. As a Government Admin, I want to mark a Profile field as a Locked Field linked to a specific Report Type, so that the field can only change as the output of an approved Report of that type — not by direct editing.

### Report scheduling & lifecycle

32. As a Government Admin, I want to schedule a Report instance from a Report Type, assigning it to a specific Program with a due date, so that the agency knows what they need to submit and when.
33. As a Government Admin, I want to view all Reports across agencies within my Vertical scope, so that I can manage my approval queue.
34. As a Government Admin, I want to filter the report queue by status (draft, submitted, approved), Vertical, and due date, so that I can prioritize effectively.
35. As a Government Admin, I want to approve a submitted Report, so that it moves to the approved state and the agency is notified.
36. As a Government Admin, I want to reject a submitted Report with a required comment explaining what needs to change, so that the agency has clear guidance before resubmitting.
37. As an Agency User, I want to see all Reports assigned to my Programs, with their due dates and current status, so that I always know what's pending.
38. As an Agency User, I want to fill out a Report and save it as a draft, so that I can work on it across multiple sessions before submitting.
39. As an Agency User, I want to submit a completed Report for admin review, so that it enters the approval queue.
40. As an Agency User, I want to be prevented from submitting a Report that is missing required fields, so that I don't send an incomplete submission.
41. As an Agency User, I want to receive a notification when my submitted Report is approved or rejected, so that I'm immediately informed of the outcome.
42. As an Agency User, I want to see the admin's rejection comment on a rejected Report, so that I understand exactly what to correct.
43. As an Agency User, I want to edit a rejected Report and resubmit it, so that it re-enters the approval queue after my corrections.
44. As an Agency User, I want to upload files through file upload fields within a Report, so that supporting documents are attached to the submission.
45. As an Agency User, I want uploaded files to be stored securely, so that sensitive grant documents are not exposed.

### Public Services — Report Types

46. As a Government Admin in Public Services, I want to use the following pre-defined Report Types as starting templates: Expense, Reimbursement Request, Progress Report, Funding Application, Contract Source Documents, Budget Revision — so that the most common Public Services report structures are ready out of the box and configurable from there.

### Public Services — Expense & Reimbursement Request workflow

47. As an Agency User in Public Services, I want to create an Expense for a specific Reporting Period (monthly, quarterly, or annual), so that my agency's spending from program budget is formally declared.
48. As an Agency User in Public Services, I want to include Recipient allocation line items in an Expense — each row linking to a Recipient record and specifying the amount — so that how funds were distributed to beneficiaries is on record.
49. As an Agency User in Public Services, I want the system to prevent me from creating a second Expense for the same Program and Reporting Period, so that duplicate expense declarations are not possible.
50. As an Agency User in Public Services, I want to create a Reimbursement Request after the associated Expense has been approved, so that I can formally request the government to pay us back.
51. As an Agency User in Public Services, I want the Reimbursement Request to be pre-populated from the approved Expense, so that I don't need to re-enter the same spending data.
52. As an Agency User in Public Services, I want to be prevented from creating a Reimbursement Request from an Expense that has not yet been approved, so that the sequential workflow is enforced.
53. As an Agency User in Public Services, I want to be prevented from creating a second Reimbursement Request from the same Expense, so that the one-to-one relationship is enforced.
54. As an Agency User in Public Services, I want the Reimbursement Request to go through its own draft → submitted → approved lifecycle, so that it requires the same formal admin review as all other Reports.

### Public Services — Budget Revision & Locked Fields

55. As an Agency User in Public Services, I want to see that the funding amount fields on my Program Profile are not directly editable, so that I understand a Budget Revision is required to change them.
56. As a Government Admin in Public Services, I want to see that the funding amount fields on a Program Profile are not directly editable by me either, so that the formal Budget Revision workflow is the only path for all funding changes.
57. As an Agency User in Public Services, I want to submit a Budget Revision Report when the program's funding allocation needs to change, so that the change is formally documented and reviewed.
58. As a Government Admin, I want approving a Budget Revision Report to automatically update the corresponding Locked Fields on the Program Profile, so that funding amounts stay in sync with the approved revision without manual re-entry.

### Multifamily, Single Family, Loans — Verticals

59. As a Government Admin in Multifamily, I want to create and configure Report Types specific to multifamily housing programs, so that the reporting structure matches the real requirements of that funding type.
60. As a Government Admin in Single Family, I want to create and configure Report Types specific to single-family housing programs, so that the reporting structure matches the real requirements of that funding type.
61. As a Government Admin in Loans, I want to create and configure Report Types specific to loan programs, so that the reporting structure matches the real requirements of that funding type.
62. As an Agency User in any Vertical, I want the same report submission workflow (draft → submitted → approved/rejected), profile management, and Recipient referencing available to me, so that the core experience is consistent regardless of which Vertical I'm working in.

### Cross-vertical allocations

63. As an Agency User in Public Services, I want to reference a Recipient who is also tracked by a Single Family program within the same agency in a Recipient allocation line item, so that cross-vertical funding declarations are possible without duplicating Recipient records.
64. As a Government Admin, I want cross-vertical allocations to work because Recipients are shared at the Agency level — not the Program or Vertical level — so that the same real-world beneficiary or property is always represented by a single record.

### Agency Profile & Program Profile

65. As an Agency User, I want to view and edit freely editable fields on the Agency Profile, so that our organizational information stays current.
66. As an Agency User, I want to submit a change to a "requires approval" field on the Agency Profile and see it enter a pending state, so that I know the change is waiting for admin review.
67. As a Government Admin, I want to approve or reject a pending Agency Profile field change, so that sensitive fields like certification uploads are formally reviewed.
68. As an Agency User, I want to view and edit freely editable fields on the Program Profile, so that program details stay up to date.
69. As an Agency User, I want to submit a change to a "requires approval" field on the Program Profile, so that sensitive program fields are gated by admin review.
70. As an Agency User, I want to see clearly which fields on a Profile are Locked, so that I understand the Budget Revision workflow is needed for those fields.

### Recipient management

71. As an Agency User, I want to create a Recipient (a person, household, or property) under my agency, so that they can be referenced as beneficiaries in Reports.
72. As an Agency User, I want to view and edit Recipient records, so that beneficiary information stays accurate over time.
73. As an Agency User, I want Recipients I create to be available to all Programs within my agency — including Programs in other Verticals — so that the same beneficiary doesn't need to be entered multiple times.
74. As an Agency User, I want Recipients to be scoped to my agency only, so that a Recipient from another agency is not visible to me.

### System Notifications

75. As a new user, I want to receive an account invitation email when a Government Admin or Agency Admin creates my account, so that I can complete my account setup.
76. As a Government Admin, I want to receive an email notification when an agency submits a Report in my Vertical scope, so that I know there is work in my approval queue.
77. As an Agency User, I want to receive an email notification when my submitted Report is approved, so that I know immediately without checking the platform.
78. As an Agency User, I want to receive an email notification when my submitted Report is rejected, so that I can act on the rejection comment promptly.
79. As an Agency User, I want to receive an email notification when a Profile approval field change is approved or rejected, so that I'm informed of the decision.

### Custom Notifications (admin-configured)

80. As a Government Admin, I want to create a Custom Notification template with a name, subject line, and body that includes merge fields drawn from Report data, so that automated emails can include program-specific information.
81. As a Government Admin, I want to configure a Custom Notification to fire on a specific platform event (e.g., Report submitted, Report approved, Report due date passed), so that the email is triggered automatically without manual action.
82. As a Government Admin, I want to configure a Custom Notification to fire on a recurring calendar schedule (e.g., first Monday of every month), so that reminder emails or periodic summaries can be automated.
83. As a Government Admin, I want to target a Custom Notification to myself, to specific agencies, or to all agencies within my scope, so that the right people receive each automated email.
84. As a Government Admin, I want to enable or disable a Custom Notification template without deleting it, so that I can pause automations during exceptional periods.
85. As an Agency User, I want to receive Custom Notification emails from my Government Admin when they've been configured to notify my agency, so that I stay informed of government communications beyond fixed system events.

### Operational dashboards & reporting

86. As a Government Admin, I want a dashboard view showing pending and overdue Reports within my Vertical scope, so that I can manage my approval workload at a glance.
87. As a Government Admin, I want to see agency submission status at a glance — which agencies have submitted, which haven't — for a given Report, so that I can follow up with non-compliant agencies.
88. As a Government Admin, I want to export any list view (Reports, Agencies, Submissions) as a CSV, so that I can perform my own analysis in spreadsheet tools.
89. As an Agency User, I want to see a summary of my Programs' reporting status (due, overdue, submitted, approved), so that I have a clear picture of compliance at a glance.

### Audit log

90. As a Government Admin reviewing compliance, I want every Report status transition to be logged with who made the change, when, and what the previous status was, so that approval decisions are fully traceable.
91. As a Government Admin reviewing compliance, I want every Profile approval field decision (approved/rejected) to be logged with who decided and when, so that certification changes have a complete record.
92. As a Government Admin reviewing compliance, I want every Locked Field change to be logged with the Budget Revision Report that caused it and the previous and new values, so that every funding amount change is fully auditable.
93. As a Government Admin reviewing compliance, I want every change to user Vertical access to be logged, so that there is a record of who granted or revoked access and when.

---

## Implementation Decisions

### Multi-tenancy

Single PostgreSQL deployment, single schema. Every tenant-scoped table carries a `government_entity_id` foreign key. Application-layer queries are responsible for filtering by it on every read and write. PostgreSQL Row-Level Security was considered and deliberately not implemented (see ADR-0010) — simplicity was prioritized; RLS is the first thing to revisit if a data-leak incident occurs.

### Vertical architecture

Four Verticals (Public Services, Multifamily, Single Family, Loans) are not a `type` enum on a shared model. Each Vertical is a loosely-coupled module with its own Program and Report Type definitions, living in its own Turborepo package. They share a common core: Agency, User, auth, report approval workflow, and structured list editor UI. New Verticals can be added without touching existing ones (see ADR-0002).

### Monorepo structure

```
apps/
  web/                        Single Next.js (App Router) app — all Verticals
packages/
  db/                         Prisma schema, migrations, seed
  core/                       tRPC router, auth helpers, approval workflow engine,
                              audit log, report engine
  ui/                         Structured list editor, report viewer, approval workflow UI,
                              dashboard widgets, shared components
  notifications/              Resend email templates, System Notification triggers,
                              Custom Notification template engine, Inngest job definitions
  verticals/
    public-services/          PS Report Type defaults, field schema helpers
    multifamily/              MF-specific (Report Types TBD)
    single-family/            SF-specific (Report Types TBD)
    loans/                    Loans-specific (Report Types TBD)
```

All four Verticals are served from a single deployed Next.js app. Routing convention: `/[vertical]/programs`, `/[vertical]/reports`, etc. Per-Vertical packages provide code-level isolation without the operational overhead of four separate deployments (see ADR-0019).

### Data schema (key tables)

- `government_entities` — top-level tenant record
- `agencies` — belong to one government entity; `vertical_access` array column stores the Verticals the agency has been granted
- `users` — thin record: `external_id` (Auth0 `sub` claim), `role` enum (`GOVERNMENT_ADMIN` | `AGENCY_ADMIN` | `AGENCY_USER`), `agency_id` (nullable), `government_entity_id`, `vertical_access` array; no passwords or credential fields (see ADR-0008)
- `programs` — belong to one agency, one vertical enum value
- `recipients` — belong to one agency (not one program); referenceable across Programs within the same Agency including across Verticals (see ADR-0003, ADR-0004)
- `report_types` — belong to a Vertical; `field_definitions` JSONB column stores the entire field tree as a single blob (see ADR-0013)
- `reports` — belong to a program; `report_type_id` FK; `status` enum (`DRAFT` | `SUBMITTED` | `APPROVED`); `due_date`; `rejection_comment` nullable
- `expenses` — subtype of report for the Expense workflow; `reporting_period_start`, `reporting_period_end`, `period_type` enum
- `reimbursement_requests` — subtype of report; `source_expense_id` unique FK enforces one-to-one at DB level
- `profile_schemas` — one per Agency or Program; `entity_type`, `entity_id`, `field_definitions` JSONB
- `profile_approval_requests` — pending field-level approval submissions; `field_path`, `pending_value`, `status` enum (`PENDING` | `APPROVED` | `REJECTED`)
- `locked_field_links` — maps a Profile JSONB field path to the Report Type allowed to write it; the DB-level guard for Locked Fields (see ADR-0006, ADR-0013)
- `notification_templates` — Custom Notification records; `trigger_type` enum (`EVENT` | `SCHEDULE`), `trigger_config` JSONB, `body_template` with merge field placeholders, `target_scope`
- `audit_log` — `(user_id, entity_type, entity_id, action, old_value JSONB, new_value JSONB, timestamp)`
- `files` — metadata record for each uploaded file: `storage_key`, `bucket`, `original_filename`, `mime_type`, `uploader_user_id`, `entity_type`, `entity_id`

### Report status machine

```
DRAFT → SUBMITTED → APPROVED
          ↑
       REJECTED (returns to DRAFT, rejection_comment required)
```

Transitions enforced in the `core` report workflow engine. Allowed transitions: `DRAFT → SUBMITTED` (agency), `SUBMITTED → APPROVED` (admin), `SUBMITTED → DRAFT` (admin reject, requires comment). All other transitions are domain errors. There is no revision history — each reject/resubmit cycle overwrites the draft (see ADR-0016).

### Expense → Reimbursement Request workflow

Sequential two-document cycle, both Agency-created:
1. Agency creates and submits an Expense for a specific Reporting Period; Admin approves it.
2. Agency creates a Reimbursement Request specifying the source Expense ID.
3. System validates: source Expense must be `APPROVED`; no existing Reimbursement Request for this Expense (`source_expense_id` unique FK as DB-level guard).
4. Reimbursement Request is pre-populated from source Expense field data.
5. Reimbursement Request proceeds through its own `DRAFT → SUBMITTED → APPROVED` lifecycle.

### Locked Field enforcement

`locked_field_links` maps a Profile field's JSON path to the Report Type whose approval is allowed to write it. The profile update handler checks this table on every write; writes to a Locked Field path are rejected with a domain error unless the write originates from the Budget Revision approval handler. Neither agencies nor admins can override a Locked Field directly — the Budget Revision workflow is the only path.

### Structured List Editor — field types

Twelve supported field types: text, text area, number, currency, date, yes/no toggle, dropdown, file upload, recipient line items (Recipient + amount per row), calculated/derived (read-only, computed), conditional (shown only when trigger field matches a value), table (grid with configured typed columns; agencies add rows). The entire field tree (sections, fields, order, configuration) is stored as a JSONB blob — never as normalized rows. The editor loads and saves the complete tree atomically (see ADR-0013).

### Cascading Vertical access

Two-hop delegation: Government Admin grants Agency a Vertical ceiling → Agency Admin assigns any subset to individual users. Government Admins can directly manage any user as an override. This is symmetric: Government Admins are also Vertical-scoped, so a Government Admin can only approve and manage within their assigned Verticals (see ADR-0007).

### Authentication

Delegated entirely to Auth0 (by Okta). The `users` table stores only the Auth0 `sub` claim as `external_id` — no passwords, hashes, or credential fields exist in the schema. Auth0 handles MFA enforcement, session management, password resets, and future SSO configuration. Auth0 was chosen over Clerk for its compliance story (SOC 2, HIPAA BAA, broader SAML/SSO support) required by government clients (see ADR-0008, ADR-0018).

### Notification architecture

**System Notifications** — fixed-event emails via Resend. Always on; not configurable. Events: account invitation, Report submitted, Report approved/rejected, Profile approval field approved/rejected.

**Custom Notifications** — admin-configured templates with merge fields pulled from Report data. Two trigger types, stored in the `trigger_type` column:
- `EVENT` — fires on a platform event; handled in tRPC event handlers.
- `SCHEDULE` — fires on a calendar schedule; executed by Inngest jobs.

Both trigger types are in the data model from day one. Inngest (or equivalent job scheduler) is added to the stack for scheduled Custom Notifications (see ADR-0012).

### File storage

AWS S3-compatible API. The S3 endpoint is configured via an environment variable so that local development, staging, and production can point to MinIO, Cloudflare R2, or AWS GovCloud S3 respectively without code changes. The `files` table stores metadata; the storage key is a reference to the object in the bucket (see ADR-0014).

### Audit log

Written synchronously within the same database transaction as the event being recorded. Covers: Report status transitions, Profile approval field decisions, Locked Field changes (with the Budget Revision Report noted), and user/Vertical access changes. Full event sourcing and timestamp-only auditing were both considered and rejected (see ADR-0015).

### Deployment

Docker container — portable to any government hosting requirement including air-gapped or GovCloud environments. Vercel + Neon used for development and staging for zero-ops iteration (see ADR-0011).

---

## Testing Decisions

### What makes a good test

Tests verify observable behavior through the tRPC public API. They do not reach into Prisma models directly, mock internal workflow functions, or assert on database column state. A good test reads like a specification of what the system does: "agency cannot create a Reimbursement Request from a non-approved Expense" — not "the `validateExpenseStatus` function is called." Expected values are independent literals (status strings, error codes), never recomputed the way the production code computes them. Tests survive internal refactors as long as the procedure API shape is stable.

### Test seam — one seam: tRPC router procedures

All tests call tRPC procedures using a server-side caller. The caller is constructed with a synthetic session context (injected role, Vertical access array, agency/government entity association) rather than a live Auth0 token — Auth0 is not called in tests. Tests run against a real Prisma client pointed at a dedicated test PostgreSQL database (not mocked). Migrations are applied once before the test suite; the database is seeded with minimum required entities at the start of each test or test group.

This is the highest meaningful seam: it covers Vertical authorization guards, business rule enforcement (status machine, Locked Fields, one-to-one Expense→RFR), and persistence in one path. It survives refactors to internal functions, service objects, and workflow engine internals.

### Modules under test

- **Report lifecycle** (`packages/core`): all status transitions, rejection comment enforcement, role guards (agency cannot approve).
- **Expense → RFR workflow**: pre-approval creation blocked; duplicate RFR blocked; pre-population verified.
- **Locked Field enforcement**: direct writes to Locked Fields rejected; Budget Revision approval handler writes succeed.
- **Vertical access guards**: procedure calls from users without the required Vertical access are rejected.
- **Government Entity isolation**: queries never return records from a different Government Entity.
- **Profile approval requests**: pending flow, approval updating field value, rejection preserving existing value.
- **Recipient management**: agency-scoped reads, cross-program referenceability within same agency.
- **Custom Notification templates**: event-trigger registration, schedule configuration stored correctly.
- **Cascading Vertical access**: Agency Admin cannot assign Verticals beyond the Agency ceiling.
- **Audit log**: status transitions produce correct log entries with old/new values.

### Prior art

Greenfield project — no existing tests. The first test cycle establishes test infrastructure (Prisma test client, session context factory, database seed helpers) as tracer bullets before incrementing behavior by behavior per the TDD skill's vertical-slice approach.

---

## Out of Scope

- **SAML / SSO per Government Entity** — Auth0 is integrated for username/password + MFA. Configuring per-tenant SAML or Azure AD SSO is deferred; the Auth0 provider supports it and can be enabled tenant-by-tenant without code changes.
- **Analytical reporting layer** — aggregate financial summaries, cross-program comparisons, and trend data are deferred until specific query requirements are known from real usage. CSV export covers the immediate need.
- **Revision history for Reports** — rejection/resubmit cycles overwrite the draft. A revision model (snapshots per submission) is a future addition if compliance requirements demand it.
- **PostgreSQL Row-Level Security** — deliberately not implemented in favor of application-level filtering. The first thing to revisit if a data-isolation incident occurs.
- **Multifamily, Single Family, and Loans Report Types** — these are TBD, to be defined when each Vertical is built. The package stubs exist; Report Type definitions and any Vertical-specific workflow rules are out of scope until those Verticals are actively developed.
- **Mobile application** — the platform is a web application only.
- **Offline / disconnected operation** — no offline mode or sync; the platform requires a live connection.

---

## Further Notes

- Canonical domain vocabulary is defined in `CONTEXT.md`. All code — procedure names, database column names, UI labels — should use the canonical terms: "Vertical" not "module", "Report" not "form", "Recipient" not "beneficiary", "Government Admin" not "admin", etc.
- The four Verticals exist as package stubs from day one so that importing `@repo/verticals/public-services` from `@repo/verticals/multifamily` is never valid — Vertical packages may not import each other.
- The `reimbursement_requests.source_expense_id` unique constraint is both an application-level validation and a database-level constraint. The DB constraint is the authoritative guard; the application validates first to return a friendly domain error before hitting the constraint.
- Auth0 `sub` is the only identifier stored in the platform DB linking a platform user to their Auth0 identity. All credential operations (password reset, MFA setup, login event logs) are in Auth0, not in this platform's audit log.
- All 19 architectural decisions made during the design phase are recorded in `docs/adr/`. A full index is in `docs/design-overview.md`. Decisions marked as "the first thing to revisit" (RLS, revision history) are not bugs — they are known trade-offs made intentionally.
