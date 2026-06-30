# Multi-tenant architecture, scoped by Government Entity

The platform could have been built for a single government client or for many. We chose multi-tenant: a single deployment can serve multiple Government Entities, each with its own isolated agencies, programs, and reports. Grant-management platforms like this tend to expand to additional government clients over time, and retrofitting tenant isolation after agencies/programs/reports already assume a single owner is far more costly than building the scoping in from the start.
