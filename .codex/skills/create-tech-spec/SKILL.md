---
name: create-tech-spec
description: Create a technical specification from an existing PRD.
argument-hint: --prd feature-slug
---

Require `tasks/prd-[slug]/prd.md`. If it is missing, stop and report the expected path and the prerequisite skill. Read it, inspect `AGENTS.md`, applicable rules, affected code, interfaces, configuration, persistence, errors, tests, and infrastructure. Ask focused questions about unresolved contracts, failure modes, timeouts, idempotency, and critical tests. This skill only creates planning artifacts; it must not modify application code. Use this skill's `references/TEMPLATE.md`, mapping `TU-*`, `TI-*`, and `E2E-*` cases to `CA-*` criteria. Save `tasks/prd-[slug]/techspec.md`.

