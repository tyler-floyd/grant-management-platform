# Single Next.js app serving all Verticals, not one app per Vertical

All four Verticals (Public Services, Multifamily, Single Family, Loans) are served from one Next.js deployment. Vertical-specific code is isolated in per-Vertical packages in the monorepo; the app gates routes by the user's Vertical permissions. Routing convention: `/[vertical]/programs`, `/[vertical]/reports`, etc.

A separate app per Vertical was considered as a way to enforce isolation at the infrastructure level. It was rejected because users with multi-Vertical access need a single session and unified navigation — separate deployments would mean separate auth sessions and a duplicated shell (layout, notifications, navigation) across four apps with no meaningful benefit. The monorepo package structure provides the code-level isolation that matters for maintainability without the operational overhead of four deployments.

## Monorepo package structure

```
apps/
  web/                        # Single Next.js (App Router) app
packages/
  db/                         # Prisma schema, migrations, seed data
  core/                       # Government Entity, Agency, User, Recipient,
                              #   auth helpers, audit log, report engine
  ui/                         # Shared components: structured list editor,
                              #   report viewer, approval workflow UI
  notifications/              # Email templates, System + Custom notification
                              #   triggers, Inngest job definitions
  verticals/
    public-services/          # PS Report Types, Program/Profile field schemas
    multifamily/              # MF-specific
    single-family/            # SF-specific
    loans/                    # Loans-specific
```
