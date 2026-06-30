# Report Type and Profile field definitions stored as JSONB, not normalized rows

Field definitions for Report Types and Profile pages (sections, fields, order, types, conditional logic, required flags) are stored as a JSONB column on the Report Type / Profile schema record, not as individual normalized database rows.

The field tree is always read and written as a complete unit — the structured list editor loads the whole tree, the admin makes changes, and the entire tree is saved back atomically. There is no query pattern that needs to find individual fields across Report Types (e.g., "all Report Types containing a date field"). JSONB in PostgreSQL is fast, supports indexing with `@>` and `jsonpath` operators when needed, and keeps the schema simple.

Locked Field links — where a Profile field's value is written by an approved Report — are the one case requiring a relational reference. These are stored as a small separate table (`locked_field_links`) pointing to a JSON path within a Profile's field definition, rather than making the entire field schema relational.
