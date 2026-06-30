# Audit trail via a dedicated audit_log table

An `audit_log` table records high-value state changes: `(user_id, entity_type, entity_id, action, old_value, new_value, timestamp)`. Focused on events that matter for compliance review: report status transitions, profile approval decisions, funding amount changes (and the Budget Revision that caused them), and user/Vertical access management changes.

Timestamps-only was ruled out — a government compliance platform cannot answer "who changed the funding amount and from what value?" with `updated_at` alone. Full event sourcing was ruled out as over-engineered for this domain; an audit log table answers every question a realistic audit or inspector will ask without the architectural complexity of event replay.
