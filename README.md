# AI Dev Stack

A multi-agent AI developer team powered by Claude Code.

## Agents

| Agent | Model | Role |
|-------|-------|------|
| Tech Lead | Opus 4.6 | Plans, coordinates, synthesizes |
| Frontend Dev | Sonnet 4.6 | React, TypeScript, CSS Modules |
| Backend Dev | Sonnet 4.6 | Express, Prisma, PostgreSQL |
| Proofreader | Haiku 4.5 | Code quality, conventions, docs |
| Cybersecurity | Sonnet 4.6 | OWASP Top 10, vulnerabilities |

## Usage (from Claude Code)

```bash
# Open Claude Code in your project
claude

# Build a full-stack feature
/build-feature add a user profile page with avatar upload

# Review a PR
/review-pr 42

# Security audit
/security-audit full
/security-audit server/src/routes/

# Scoped tasks
/frontend-task fix mobile layout on the dashboard
/backend-task add pagination to GET /api/posts
```

## Setup

### 1. Add your Anthropic API key to GitHub Secrets
Go to your repo → Settings → Secrets and variables → Actions → New secret
- Name: `ANTHROPIC_API_KEY`
- Value: your key from https://console.anthropic.com

### 2. Use this stack in any project
Copy the `.claude/` directory into any React + Node project, then open Claude Code:
```bash
cd your-project
claude
```

Or reference it from another directory:
```bash
claude --add-dir /path/to/ai-dev-stack
```

### 3. Customize for your project
Edit `CLAUDE.md` to update:
- Tech stack details
- Coding standards
- Build/test commands
- Project structure

## GitHub Actions (automatic)

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| PR Review | Every PR opened/updated | Proofreader + security review posted as PR comment |
| Interactive | `@claude` in any comment | Responds to ad-hoc requests |
| Nightly Security | 2am UTC daily | Full OWASP audit, opens issues for findings |
