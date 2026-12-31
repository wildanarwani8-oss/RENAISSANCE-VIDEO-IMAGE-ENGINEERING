# LYCEUM Academy archive reference

This directory is an index for Academy-related source files preserved unchanged under `../source-snapshot/`.

Academy-specific content includes:
- `../source-snapshot/src/`: Next.js pages, API routes, modules, DB schema and migrations.
- `../source-snapshot/tests/`: web/backend, integration, security and UI tests.
- `../source-snapshot/package.json` and `package-lock.json`: Node dependencies and scripts.
- `../source-snapshot/next.config.ts`, `drizzle.config.ts`, `tsconfig.json`, `.nvmrc`, and `.env.example`: web app/build configuration.
- `../source-snapshot/docs/architecture/`: shared architecture and Academy workflow references; inspect each document before reuse.

These files are preserved for traceability only. Do not wire them into the RENAISSANCE runtime or activate identity/session/backend flows without separate architecture and security review.
