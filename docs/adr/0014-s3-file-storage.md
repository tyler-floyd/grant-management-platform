# File storage via S3-compatible API, defaulting to AWS S3

Uploaded files (certification documents, report attachments, profile uploads) are stored using the AWS S3 SDK against an S3-compatible endpoint. The default target is AWS S3; switching to Cloudflare R2, MinIO, or a government GovCloud bucket requires only an environment variable change, not a code change.

Vercel Blob was ruled out because it conflicts with the containerized/portable deployment requirement (ADR-0011). The S3-compatible API abstraction ensures file storage works regardless of which hosting environment a government client mandates.
