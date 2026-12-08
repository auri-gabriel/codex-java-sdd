---
name: create-tech-spec
description: Create a technical specification from an existing PRD.
argument-hint: --prd feature-slug
---

Require `tasks/prd-[slug]/prd.md`. Read it, inspect `AGENTS.md`, applicable rules, affected code, interfaces, configuration, persistence, errors, tests, and infrastructure. Ask focused questions about unresolved contracts, failure modes, timeouts, idempotency, and critical tests. Then fill `references/TEMPLATE.md`, mapping `TU-*`, `TI-*`, and `E2E-*` cases to `CA-*` criteria. Save `tasks/prd-[slug]/techspec.md`.

