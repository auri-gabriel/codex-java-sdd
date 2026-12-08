---
name: execute-qa
description: Validate an implemented feature against its PRD, TechSpec, tasks, tests, accessibility, and responsive behavior.
argument-hint: --prd feature-slug
---

Read the PRD, TechSpec, tasks, rules, and task files. Maintain `tasks/prd-[slug]/qa.md` and save browser evidence under `evidences/`. Verify every `CA-*`, run mapped `TU-*` and `TI-*` cases, execute relevant E2E flows with the available browser tool, and check keyboard navigation, labels, alternative text, contrast, forms, errors, and responsive states. Fix root causes and add regression tests when requested, revalidate, and clean up services started by this run.

