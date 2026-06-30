# Grant Management Platform — Design Overview

A comprehensive record of the platform's domain model, architecture, and key decisions, produced through a structured design session. The canonical glossary lives in `CONTEXT.md`; individual decision rationales live in `docs/adr/`. This document synthesizes both into a single readable reference.

---

## What This Platform Is

A **multi-tenant, configurable grant management platform** used by government entities to administer grant programs and by non-profit agencies to fulfill their reporting obligations. A single deployment serves multiple Government Entities, each fully isolated from the others.

The platform has four functional areas called **Verticals**: Public Services, Multifamily, Single Family, and Loans. Each Vertical operates as a loosely-coupled module with its own Program and Report configurations, built on a shared core of Agencies, Users, the report approval workflow, and the structured list editor.

---

## Core Entity Model

### Hierarchy

```
Government Entity
└── Agency (many per Government Entity)
    ├── Agency Profile
    ├── Users (Agency Admin + Agency Users)
    └── Program (many per Agency, each in one Vertical)
        ├── Program Profile
        ├── Reports (submitted by Agency, approved by Government Admin)
        └── Recipients (first-class records, agency-scoped)
```

### Key Relationships

- A **Government Entity** is the top-level tenant. It owns all Agencies under it and is fully isolated from other Government Entities in the same deployment.
- An **Agency** belongs to one Government Entity. It owns Programs, Users, and Recipients.
- A **Program** belongs to one Agency and lives within exactly one Vertical. An Agency can own many Programs across multiple Verticals.
- A **Recipient** is an individual beneficiary (person, household, or property) scoped to an Agency. Recipients are first-class records — not inline form data — so they can be referenced by multiple Programs within the same Agency, including across Verticals. Recipients are not shared between Agencies.
- A **Report** is scoped to a specific Program (and implicitly to its Agency and Vertical).

---

## Vertical Architecture

The four Verticals — **Public Services**, **Multifamily**, **Single Family**, **Loans** — are not a type enum on a single shared model. Each is a separate module with its own Program and Report Type definitions, sharing only the platform core (Agency, User, auth, approval workflow, structured list editor UI).

This means:
- New Verticals can be added without touching existing ones.
- Each Vertical defines its own Report Types independently.
- A user's access is Vertical-scoped — they can be granted one or more Verticals, and they only see Programs and Reports within their permitted Verticals.

Known Report Types for **Public Services**: Expense, Reimbursement Request, Progress Report, Funding Application, Contract Source Documents, Budget Revision. Report Types for the other three Verticals are defined as each is built.

---

## Report & Document Model

### Two Concepts: Report Type vs Report Instance

**Report Type** — a reusable schema configured by a Government Admin using the structured list editor. Defines sections, fields, field types, required/optional flags, conditional logic. Belongs to a Vertical. Examples: "Quarterly Expense," "Annual Progress Report."

**Report (instance)** — a specific Report created by a Government Admin from a Report Type, assigned to a Program, with a due date. This is what an Agency fills out and submits. Due dates and Program assignment live on instances, not on the Type definition.

### Status Machine

```
draft → submitted → approved
          ↑               
       rejected (returns to draft with a required admin comment)
```

Rejection sends the Report back to draft. The agency edits and resubmits. There is no revision history — each rejection/resubmit cycle overwrites the previous draft. If full submission history becomes a compliance requirement, a revision model will need to be added.

### Expense → Reimbursement Request Workflow

The financial reimbursement cycle follows a two-document sequence, both created by the Agency:

1. **Expense** — declares spending from the program budget for a specific Reporting Period (month, quarter, or year). Contains recipient allocation line items (which Recipients received how much). Goes through draft → submitted → approved.
2. **Reimbursement Request** — can only be created after the source Expense is approved. Pre-populated from the Expense. Represents what the Government Entity will pay the Agency. Goes through its own draft → submitted → approved lifecycle. Linked one-to-one with its source Expense — an Expense produces exactly one Reimbursement Request.

"Demand letter" and "RFR" are informal names for Reimbursement Request.

### Cross-Vertical Funding Declarations

A Public Services Program can declare funding given to a Recipient who is also tracked by a Single Family Program — this is the "cross-vertical allocation" pattern. It works because Recipients are first-class records at the Agency level, referenceable by any Program within the same Agency regardless of Vertical.

---

## Profile Pages

Both Agencies and Programs have permanent profile pages — **Agency Profile** and **Program Profile** — separate from the periodic Report cycle. These are living records maintained by the Agency, with fields configured by Government Admins using the structured list editor.

### Field Editability — Three States

| State | Who can edit | How |
|---|---|---|
| **Freely editable** | Agency directly | Changes take effect immediately |
| **Requires approval** | Agency submits, Admin approves/rejects | Enters pending state; admin decision required |
| **Locked** | Nobody directly | Can only change via an approved Report of a specific type |

**Locked Fields** are the most important: funding amounts on Program Profiles are Locked Fields. Neither agencies nor admins can edit them directly. The only way to change program funding is to submit and have approved a Budget Revision Report. This enforces a complete audit trail for every funding change.

---

## Structured List Editor

The structured list editor is the core configuration UI for both Report Types and Profile pages. Admins use it to build the field list — adding, removing, and reordering fields with up/down buttons. The editor is only accessible to admins in "edit mode"; agencies see the resulting form but cannot reorder or add fields.

### Supported Field Types

- Text (single line)
- Text area (multi-line)
- Number
- Currency (with formatting and budget validation)
- Date
- Yes/No toggle
- Dropdown (select from a configured list)
- File upload (single or multiple)
- Recipient line items (repeating table: Recipient + amount per row)
- Calculated / derived (read-only, computed from other fields)
- Conditional (only appears when another field has a specific value)
- **Table** (a grid where rows and columns can be added; each cell can be any of the above field types)

### Storage

Field definitions are stored as a **JSONB column** on the Report Type / Profile schema record — the entire field tree (sections, fields, order, configuration) as a single JSON blob. The field tree is always read and written as a complete unit; there is no query pattern requiring individual field lookups across Report Types. PostgreSQL JSONB indexing handles the rare cases where querying inside the tree is needed.

Locked Field links (the one case requiring a relational reference between a Profile field and a specific Report Type) are stored in a small separate `locked_field_links` table pointing to a JSON path within the field definition.

---

## User Roles & Permissions

### Three Roles

**Government Admin** — configures the platform: creates Agencies, defines Report Types, schedules Report instances, approves Reports and Profile approval fields. Scoped to one or more Verticals. A Government Admin assigned to all Verticals acts as a super admin. Cannot exist outside a Government Entity.

**Agency Admin** — manages their own Agency's users: adds/removes staff, assigns Vertical access within the ceiling granted by their Government Entity. Can do everything an Agency User can do. The first Agency Admin is created by a Government Admin; subsequent user management is self-service.

**Agency User** — fills out and submits Reports, maintains Profile fields. Cannot manage other users. Access limited to their assigned Verticals.

### Cascading Vertical Access

Vertical access flows in two hops:

1. **Government Admin → Agency**: grants the Agency access to a set of Verticals (the ceiling).
2. **Agency Admin → Agency Users**: assigns any subset of those authorized Verticals to individual users.

Government Admins can directly manage any user within their Government Entity as an override, but in normal operation day-to-day user management is the Agency Admin's responsibility.

Both Government Admins and Agency Users are Vertical-scoped — the model is symmetric. A Government Admin only manages and approves within their assigned Verticals.

---

## Notifications

### System Notifications (fixed, always on)

Sent automatically on platform events via Resend (transactional email):
- Account invitation (new user created)
- Report submission received (Government Admin notified)
- Report approved or rejected (Agency notified)
- Profile approval field approved or rejected (Agency notified)

### Custom Notifications (admin-configured)

Government Admins can build their own notification templates with merge fields drawn from Report data, targeting themselves or their Agencies. Two trigger modes:

- **Event-triggered** — fires on a platform event (report submitted, approved, due date passed, etc.)
- **Time-scheduled** — fires on a calendar schedule (e.g., first Monday of the month)

Time-scheduled notifications require a job scheduler (Inngest). Both trigger types are supported in the data model from day one via a `trigger_type` field on notification template records.

---

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Next.js (App Router) | Large ecosystem, server components, Vercel-deployable |
| API | tRPC | End-to-end type safety, no API schema boilerplate |
| ORM | Prisma | Type-safe queries, clean migration workflow |
| Database | PostgreSQL | Relational, JSONB support, ACID |
| Monorepo | Turborepo | Fast builds, clean per-Vertical package separation |
| Styling | Tailwind CSS | |
| Auth | Auth0 (by Okta) | Compliance credibility for government clients, SAML/SSO, MFA |
| File storage | AWS S3 (S3-compatible API) | Portable — R2, MinIO, or GovCloud by env var swap |
| Email | Resend | Transactional email for System Notifications |
| Job scheduler | Inngest | Time-scheduled Custom Notifications |
| Deployment | Docker container | Portable to any government hosting requirement |
| Dev/staging | Vercel + Neon | Zero-ops for fast iteration |

### Multi-tenancy

Single PostgreSQL schema. Every tenant-scoped table carries a `government_entity_id` foreign key. Application-level queries are responsible for filtering by it. PostgreSQL Row-Level Security was considered and deliberately not implemented (see ADR-0010) — simplicity was prioritized; RLS is the first thing to revisit if a data-leak incident occurs.

---

## Monorepo Package Structure

```
apps/
  web/                        # Single Next.js (App Router) app — all Verticals
                              # Routing: /[vertical]/programs, /[vertical]/reports, etc.
packages/
  db/                         # Prisma schema, migrations, seed data
  core/                       # Government Entity, Agency, User, Recipient,
                              #   auth helpers, audit log, report approval engine
  ui/                         # Shared components: structured list editor,
                              #   report viewer, approval workflow UI, dashboard widgets
  notifications/              # Email templates, System + Custom notification
                              #   triggers, Inngest job definitions
  verticals/
    public-services/          # PS Report Types, Program/Profile field schemas
    multifamily/              # MF-specific
    single-family/            # SF-specific
    loans/                    # Loans-specific
```

All four Verticals are served from one deployed app. Users with multi-Vertical access navigate between them in a single session. Per-Vertical packages keep Vertical code cleanly separated at the source level without the operational overhead of four deployments.

---

## Audit Logging

An `audit_log` table records high-value state changes for compliance review:

```
(user_id, entity_type, entity_id, action, old_value, new_value, timestamp)
```

Covered events: report status transitions, profile approval decisions, Locked Field changes (noting the Budget Revision that caused them), and user/Vertical access management changes.

Full event sourcing was considered and rejected as over-engineered. `updated_at` timestamps alone were rejected as insufficient for compliance questions ("who changed the funding amount and from what value?").

---

## Analytics & Reporting

**Operational dashboards** are included from day one — Government Admins need at-a-glance views of pending/overdue Reports and agency submission status within their Vertical scope. Built with standard Prisma queries.

**CSV export** is available on list views so government staff can perform their own analysis.

**Analytical reporting** (aggregate financial summaries, cross-program comparisons, trend data) is deferred until specific query requirements are known from real usage.

---

## Key Decisions Index

| ADR | Decision |
|---|---|
| [0001](./adr/0001-multi-tenant-government-entity.md) | Multi-tenant — Government Entity as top-level scope |
| [0002](./adr/0002-verticals-as-modules.md) | Verticals are separate modules, not a type enum |
| [0003](./adr/0003-recipients-as-first-class-shared-entities.md) | Recipients are first-class shared entities |
| [0004](./adr/0004-recipients-scoped-to-agency.md) | Recipients scoped to Agency, not Government Entity |
| [0005](./adr/0005-reports-scoped-to-programs.md) | Reports scoped to Programs (not Agencies) |
| [0006](./adr/0006-funding-locked-to-budget-revision.md) | Funding amounts are Locked Fields — Budget Revision only |
| [0007](./adr/0007-cascading-vertical-access.md) | Vertical access cascades: Government Entity ceiling → Agency Admin assigns |
| [0008](./adr/0008-auth-as-a-service.md) | Auth delegated to Auth0 |
| [0009](./adr/0009-tech-stack.md) | Full tech stack |
| [0010](./adr/0010-single-schema-multi-tenancy.md) | Single schema, no RLS |
| [0011](./adr/0011-containerized-deployment.md) | Containerized deployment, Vercel + Neon for dev |
| [0012](./adr/0012-notification-architecture.md) | Resend + Inngest for notifications |
| [0013](./adr/0013-jsonb-field-definitions.md) | Field definitions as JSONB |
| [0014](./adr/0014-s3-file-storage.md) | S3-compatible file storage |
| [0015](./adr/0015-audit-log-table.md) | Audit log table (not event sourcing) |
| [0016](./adr/0016-report-rejection-back-to-draft.md) | Rejection returns to draft, no revision history |
| [0017](./adr/0017-dashboards-and-reporting.md) | Operational dashboards + CSV export, analytics deferred |
| [0018](./adr/0018-auth0-over-clerk.md) | Auth0 over Clerk for compliance |
| [0019](./adr/0019-single-app-all-verticals.md) | Single app serving all Verticals |
