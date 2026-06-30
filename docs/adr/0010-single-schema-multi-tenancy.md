# Multi-tenancy via single schema with government_entity_id FK, no Row-Level Security

All Government Entity data lives in a single PostgreSQL schema. Every table that holds tenant-scoped data carries a `government_entity_id` foreign key, and application-level queries are responsible for filtering by it.

PostgreSQL Row-Level Security was considered as a defense-in-depth layer to catch missing WHERE clauses at the database level. We chose not to implement it — the added setup complexity (session variable management, Prisma compatibility shims) was not worth it at this stage. A future reader should know this was a deliberate simplicity trade-off, not an oversight. If a data-leak incident occurs due to a missing tenant filter, adding RLS should be the first thing revisited.
