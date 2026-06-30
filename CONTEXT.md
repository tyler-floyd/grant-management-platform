# Grant Management Platform

A multi-tenant platform for government entities to manage grant programs, agencies, and reporting.

## Language

### Reports

**Report**:
The generic base concept for any document an Agency creates, fills out, and submits to a Government Entity for review and approval. All Reports share the same draft → submitted → approved lifecycle and configurable field structure. "Funding Application," "Contract Source Document," and "Progress Report" are all Reports.
_Avoid_: Submission, form, document

**Report Type**:
The configured schema for a category of Report within a Vertical — e.g., Expense, Reimbursement Request, Progress Report. Admins define a Report Type's sections and fields using the structured list editor. This is a reusable definition; many Report instances are created from it.
_Avoid_: Report template, report category, report kind

**Report** (instance):
A specific Report created by an admin from a Report Type, assigned to a specific Program, with a due date. This is what the agency fills out and submits. Due dates live on Report instances, not on Report Types. Because Programs belong to Agencies, a Report is implicitly scoped to an Agency as well. Status machine: `draft → submitted → approved`; an admin can reject a submitted Report (returning it to `draft`) with a required rejection comment.
_Avoid_: Report assignment, report task

**Expense**:
An Agency-created document declaring spending from a program budget for a specific reporting period (month, quarter, or year), including recipient allocation line items. Goes through the draft → submitted → approved lifecycle.
_Avoid_: Expense summary, expense report

**Reimbursement Request**:
An Agency-created document representing what the Government Entity will reimburse the Agency, pre-populated from an approved Expense for the same reporting period. Linked one-to-one with its source Expense — an Expense can only produce one Reimbursement Request. Can only be created after the source Expense is approved. Goes through its own draft → submitted → approved lifecycle.
_Avoid_: Demand letter, RFR, request for reimbursement

**Reporting Period**:
The time window an Expense covers — a specific month, quarter, or year. Set when the Expense is created.
_Avoid_: Period, cycle, term

**Agency Profile**:
A permanent, living record of an Agency's organizational information. Most fields are directly editable by the Agency. Fields marked "requires approval" by an admin (e.g., certification uploads) enter a pending state until an admin approves or rejects the change. Configured by admins using the structured list editor.
_Avoid_: Agency information page, agency form

**Program Profile**:
A permanent, living record of a Program's details. Most fields are directly editable by the Agency. Fields marked "requires approval" follow the same pending → approved/rejected flow as Agency Profile approval fields. Funding amount fields are locked — neither agencies nor admins can edit them directly; they can only change via an approved Budget Revision Report.
_Avoid_: Program information page, program form

**Locked Field**:
A Profile field whose value can only be changed as the output of an approved Report of a specific type. Funding amount fields are Locked Fields — they are updated by an approved Budget Revision, not by direct editing. Neither agencies nor admins can override a Locked Field directly.
_Avoid_: Read-only field (implies it can never change — Locked Fields do change, just via the Report workflow)

### Notifications

**System Notification**:
An automatically triggered email sent on a fixed platform event — account invitation, report submission received, report approved/rejected, profile approval field approved/rejected. Not configurable by admins; always fires for its event.
_Avoid_: Default notification, automatic email

**Custom Notification**:
An admin-configured email template with merge fields pulled from Report data. Can be event-triggered (fires when a platform event occurs) or time-scheduled (fires on a calendar schedule). Government Admins create these for themselves or for agencies within their Vertical scope.
_Avoid_: Notification template, custom email

### Roles

**Government Admin**:
A user on the government side who configures the platform — creates agencies, manages Report Type definitions, schedules Report instances, and approves submitted Reports and Profile approval fields. Scoped to a Government Entity and to one or more Verticals; a Government Admin can only manage and approve within their assigned Verticals. A Government Admin assigned to all Verticals acts as a super admin.
_Avoid_: Admin, super admin, government user

**Agency Admin**:
A designated user within an Agency who manages that agency's own users — adding staff, removing staff, and assigning Vertical access — within the Verticals the Agency has been granted. Created initially by a Government Admin; thereafter self-managed. Can also do everything a regular Agency User can do.
_Avoid_: Agency manager, agency owner

**Agency User**:
A standard user within an Agency who can fill out and submit Reports and maintain Profile fields. Cannot manage other users. Access is limited to the Verticals granted to them by their Agency Admin.
_Avoid_: Agency staff, agency member

### Core entities

**Government Entity**:
The top-level tenant. Owns agencies, defines reports, and approves submissions. A single deployment can serve multiple Government Entities, each fully isolated from the others.
_Avoid_: Tenant, client, government agency (ambiguous with "Agency" below)

**Vertical**:
One of the platform's major functional areas: Public Services, Multifamily, Single Family, or Loans. Each Vertical has its own Program and Report shapes, built on a shared core (Agency, User, report approval workflow, structured list editor). Users are granted access to one or more Verticals by admins.
_Avoid_: System, module, piece, product (all used loosely in conversation — "Vertical" is the canonical term)

**Program**:
A funded initiative owned by an Agency within a single Vertical. An Agency may own many Programs across multiple Verticals. Programs have their own configuration, reports, and funding lifecycle.
_Avoid_: Project, initiative, grant (overloaded)

**Recipient**:
An individual beneficiary — a person, household, or property — that a Program allocates funding to. Recipients are first-class records scoped to an Agency. A Recipient can be referenced by multiple Programs within the same Agency, including Programs in different Verticals.
_Avoid_: Beneficiary, project, participant, client
