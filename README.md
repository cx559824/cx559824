# Rodolfo Raquion

Software engineer in Manila, Philippines.
I build backend systems, mostly in Go and TypeScript, and I care most about what happens when things go wrong: retries, duplicates, partial failures.

Website: [raquion.com](https://raquion.com)

### Projects

**[invoice-relay](https://github.com/cx559824/invoice-relay)** - invoice ingestion, LLM extraction and payment reconciliation.
The same invoice is caught twice over: by a hash of the file, and by supplier plus invoice number when it comes back as a different file.
Money is stored as integer minor units, never floats.
The audit log is append-only and hash-chained, and tests check that edits and deletions are detected.
Partial payments, overpayments and payments that match nothing all have defined outcomes.
58 tests, three runtime dependencies.

**[raquion-gallery.com](https://raquion-gallery.com)** - a photo and video gallery on AWS: Go on Lambda, DynamoDB, S3.
Uploads go straight to S3 through presigned URLs, so large files never pass through the API.
Older files move to a Glacier storage class on a lifecycle rule, and archived files can be restored from the app.
Deployed with SAM from GitHub Actions using OIDC, so no AWS keys are stored.
The source is private; the site is public.

### Not on this account

Work I did for Undetectable.ai, Selr AI and KlaudSol belongs to those organizations and is not included here.

### Tools

Go, TypeScript, React, Postgres, AWS, Docker.

The other public repos here are mostly experiments and learning projects.
