---
name: execute-review
description: Review and stabilize an implemented feature against project rules, its TechSpec, tasks, and tests.
argument-hint: --prd feature-slug
---

Require `tasks/prd-[slug]/prd.md`, `techspec.md`, and `tasks.md`. If any prerequisite is missing, stop and report its expected path and the prerequisite skill. Read `AGENTS.md`, applicable rules, `techspec.md`, and `tasks.md`. Check rule compliance, architecture, contracts, task completeness, tests, and required validation commands. Generate `tasks/prd-[slug]/codereview.md` from this skill's `references/TEMPLATE.md`. Review is read-only by default: when fixes are not explicitly requested, report findings without modifying code. When fixes are requested, correct root causes and add regression tests. Use the verdict APPROVED, APPROVED WITH RESERVATIONS, or REJECTED. Clean up services started by the review.

