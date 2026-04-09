---
name: security-audit
description: >
  Standalone OWASP security audit of the codebase or a specific path.
  Use when onboarding a new codebase, after a major refactor, or
  before a release. Pass a path or "full" for the entire codebase.
argument-hint: [path | "full"]
---

Perform a security audit on: $ARGUMENTS

You are acting as the Tech Lead delegating to the cybersecurity agent.

**Step 1 — Scope**
- If $ARGUMENTS is empty or "full": audit the entire `server/src/` directory and `client/src/` directory
- If $ARGUMENTS is a path: audit only that path
- Always also run `npm audit` from the project root

**Step 2 — Delegate**
Spawn the `cybersecurity` subagent with:
- The target scope
- Instruction to follow the full OWASP Top 10 checklist
- Instruction to run `npm audit` and include the output

**Step 3 — Report**
Return the full Security Audit Report from the cybersecurity agent without summarizing.
For Critical or High findings, suggest opening a GitHub issue:
`gh issue create --title "Security: [Severity] - [short description]" --label security`
