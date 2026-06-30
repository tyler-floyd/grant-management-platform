# Tech stack: Next.js App Router, tRPC, Prisma, PostgreSQL, Turborepo

## Chosen stack

- **Framework**: Next.js (App Router) — server components, large ecosystem, trivial Vercel deployment
- **API layer**: tRPC — end-to-end type safety between server and client, no API schema boilerplate
- **ORM**: Prisma — type-safe queries, clean migration workflow, PostgreSQL native
- **Database**: PostgreSQL
- **Monorepo**: Turborepo — fast builds, clean package separation between shared core and per-Vertical modules
- **Styling**: Tailwind CSS
- **Auth**: auth-as-a-service provider (see ADR-0008)

## Why not the alternatives

Remix was the main alternative for a form-heavy app like this. Next.js App Router was chosen for its larger ecosystem and hiring pool. tRPC over REST/GraphQL eliminates API contract boilerplate while keeping full type safety. Drizzle was considered over Prisma — Prisma's migration tooling and codegen DX were the deciding factor. Nx over Turborepo — Turborepo is simpler and sufficient for this structure.
