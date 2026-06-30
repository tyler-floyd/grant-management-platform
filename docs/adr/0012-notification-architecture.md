# Notifications: transactional email provider + job scheduler for custom notifications

The platform has two notification tiers:

1. **System Notifications** — fixed events (account invitation, submission received, approval decision) sent via a transactional email provider (Resend). These are always on and not configurable.

2. **Custom Notifications** — admin-configured templates with Report data merge fields, supporting both event-triggered and time-scheduled delivery. Event-triggered custom notifications are handled in tRPC event handlers. Time-scheduled notifications require a job scheduler.

A job scheduler (Inngest or Trigger.dev) is added to the stack to support time-scheduled Custom Notifications. This was considered a later-phase addition but is included in the data model from day one: notification template records carry a `trigger_type` of either `event` or `schedule`, with corresponding trigger configuration. Building the scheduler in as needed rather than retro-fitting it avoids a schema migration later.

A future reader will notice a job scheduler in a grant management platform — it is there specifically for time-scheduled Custom Notifications.
