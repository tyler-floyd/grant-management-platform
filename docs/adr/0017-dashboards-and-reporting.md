# Operational dashboards now; analytical reporting layer deferred

Operational dashboards (pending/overdue report counts, agency submission status at a glance) are included from day one — Government Admins need them to manage their workload within each Vertical. These are built with standard Prisma queries against the existing data model, no separate reporting infrastructure needed.

Analytical reporting (aggregate financial summaries, cross-program comparisons, trend data) is deferred. Instead, list views expose CSV export so government staff can analyze data in their own tools (typically Excel). A dedicated reporting layer will be added when specific aggregate query requirements are known from real usage, rather than speculatively building a generic analytics engine.
