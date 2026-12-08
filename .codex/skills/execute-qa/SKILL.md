---
name: execute-qa
description: Validate an implemented feature against its PRD, TechSpec, tasks, tests, accessibility, and responsive behavior.
argument-hint: --prd feature-slug
---

Require `tasks/prd-[slug]/prd.md`, `techspec.md`, `tasks.md`, and the task files. If any prerequisite is missing, stop and report its expected path and the prerequisite skill. Read the PRD, TechSpec, tasks, rules, and task files. Maintain `tasks/prd-[slug]/qa.md` using this skill's `references/TEMPLATE.md`. Verify every `CA-*` and run every mapped `TU-*`, `TI-*`, and applicable `E2E-*` case. Use the available browser tool only when the repository has a UI or the feature has a browser flow. For backend-only work, mark browser, accessibility, and responsive checks `N/A` with a reason. QA is read-only by default: report failures and root causes without modifying code. Fix root causes and add regression tests only when the user explicitly requests fixes, then revalidate. Clean up services started by this run.

