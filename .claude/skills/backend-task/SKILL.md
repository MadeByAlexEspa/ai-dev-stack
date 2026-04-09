---
name: backend-task
description: >
  Scoped backend-only work: Express endpoints, Prisma schema, services,
  middleware, and integrations. Use when the task does not require
  frontend changes. Skips the Tech Lead and goes directly to backend-dev.
argument-hint: <task description>
---

Complete the following backend task: $ARGUMENTS

Spawn the `backend-dev` subagent with this task.

Include in the prompt:
- The full task description
- Instruction to read `CLAUDE.md` first for project conventions
- Instruction to read existing routes and middleware before creating new ones
- Instruction to read `prisma/schema.prisma` if schema changes are needed
- Instruction to run `npm run lint && npm run typecheck && npm test -- --run` after completing

After the backend-dev agent completes, return its output including:
- Files created/modified
- API contract (endpoints, request/response shapes, auth requirements)
- Any test results
- Any decisions made that the user should be aware of
