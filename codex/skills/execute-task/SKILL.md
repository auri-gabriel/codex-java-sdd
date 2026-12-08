---
name: execute-task
description: Implement the next incomplete task from a PRD, TechSpec, and task plan.
argument-hint: --prd feature-slug
---

Read the next incomplete task and its subtasks, criteria, dependencies, and tests. Read `AGENTS.md` and applicable rules, inspect the repository and build commands, implement subtasks in order, and run the required validations. Mark completed subtasks, tests, and task tracking files. Clean up only services started by this run.

