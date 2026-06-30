# Containerized deployment, defaulting to Vercel + Neon for dev/staging

The platform is packaged as a Docker container from the start, even though initial development and staging environments run on Vercel (Next.js) and Neon (PostgreSQL). This means the app must run cleanly in a container without Vercel-specific platform dependencies.

Government clients frequently mandate specific hosting environments (AWS GovCloud, Azure Government, on-premises Kubernetes). Building container support retroactively when the first such client appears would require infrastructure work under deadline pressure. The marginal cost of containerizing a Next.js app up front is low.

Vercel and Neon remain the recommended dev/staging targets for fast iteration and low ops overhead.
