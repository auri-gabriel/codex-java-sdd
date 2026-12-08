---
name: execute-review
description: Review and stabilize an implemented feature against project rules, its TechSpec, tasks, and tests.
argument-hint: --prd feature-slug
---

Read `AGENTS.md`, applicable rules, `techspec.md`, and `tasks.md`. Check rule compliance, architecture, contracts, task completeness, tests, and required validation commands. Generate `tasks/prd-[slug]/codereview.md` from the template. When fixes are requested, correct root causes and add regression tests. Use the verdict APPROVED, APPROVED WITH RESERVATIONS, or REJECTED. Clean up services started by the review.

