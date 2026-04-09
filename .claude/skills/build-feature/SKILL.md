---
name: build-feature
description: >
  Full-stack feature implementation using the entire agent team.
  The Tech Lead decomposes the work, delegates to backend-dev and
  frontend-dev, then runs proofreader and cybersecurity review.
  Use this for any new feature that touches both client and server.
argument-hint: <feature description>
---

Build the following feature using the full agent team: $ARGUMENTS

You are acting as the Tech Lead. Follow this workflow exactly:

**Step 1 — Plan**
Analyze the request and produce a written implementation plan:
- Backend work needed (endpoints, schema, services)
- Frontend work needed (components, pages, hooks)
- API contract (endpoint, method, request/response shapes, auth)
- Files to be created or modified

Present the plan to the user. If the scope is large, ask for confirmation before proceeding.

**Step 2 — Backend**
Spawn the `backend-dev` subagent with a focused prompt:
- Include the full API contract
- Specify exact files to create/modify
- Include the test requirements

**Step 3 — Frontend**
After backend-dev completes, spawn the `frontend-dev` subagent:
- Include the confirmed API contract from Step 1
- Specify which components/pages to build
- Reference existing patterns to follow

**Step 4 — Review (parallel)**
After both complete, spawn `proofreader` AND `cybersecurity` subagents in parallel:
- Pass them the list of all files created/modified in Steps 2 and 3
- Both should review all changed files

**Step 5 — Final report**
Synthesize all agent outputs into a final Implementation Summary using this format:

```
## Implementation Summary

### Files Created
- path/to/file — description

### Files Modified
- path/to/file — what changed

### Code Quality (Proofreader)
[Must Fix items only — full report available on request]

### Security (Cybersecurity)
[Critical/High items only — full report available on request]

### Ready to merge?
- [ ] List any items requiring human action before merge
```
