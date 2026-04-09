---
name: frontend-task
description: >
  Scoped frontend-only work: React components, pages, hooks, styling,
  and routing. Use when the task does not require backend changes.
  Skips the Tech Lead and goes directly to the frontend-dev agent.
argument-hint: <task description>
---

Complete the following frontend task: $ARGUMENTS

Spawn the `frontend-dev` subagent with this task.

Include in the prompt:
- The full task description
- Instruction to read `CLAUDE.md` first for project conventions
- Instruction to read existing related components before creating new ones
- Instruction to run `npm run lint && npm run typecheck` after completing

After the frontend-dev agent completes, return its output including:
- Files created/modified
- Any lint or type errors encountered
- Any decisions made that the user should be aware of
