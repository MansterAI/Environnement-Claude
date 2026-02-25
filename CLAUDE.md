# CLAUDE.md — AI Assistant Guide for Environnement-Claude

This file provides guidance for AI coding assistants (Claude Code and similar tools) working in this repository. It documents the project structure, development workflows, conventions, and rules to follow.

---

## Project Overview

**Repository:** MansterAI/Environnement-Claude
**Purpose:** This repository defines the development environment, tooling, and configuration for Claude-powered AI workflows within the MansterAI organization.

This repository is the canonical source of truth for how AI assistants should be configured, what tools they have access to, and how development work should be structured and validated.

---

## Repository Structure

```
Environnement-Claude/
├── CLAUDE.md          # This file — AI assistant guide
├── README.md          # Human-facing project documentation (if present)
├── .github/           # GitHub Actions workflows and templates (if present)
│   └── workflows/
├── scripts/           # Utility and automation scripts (if present)
├── config/            # Environment and tool configuration (if present)
└── docs/              # Extended documentation (if present)
```

> **Note:** This repository is in its initial state. As files are added, update this section to reflect the actual directory structure.

---

## Branch Conventions

### Branch Naming

| Branch Type         | Pattern                          | Example                                  |
|---------------------|----------------------------------|------------------------------------------|
| Claude feature work | `claude/<description>-<id>`      | `claude/add-claude-documentation-blqkV`  |
| Human features      | `feature/<description>`          | `feature/add-authentication`             |
| Bug fixes           | `fix/<description>`              | `fix/null-pointer-exception`             |
| Releases            | `release/<version>`              | `release/1.0.0`                          |
| Hotfixes            | `hotfix/<description>`           | `hotfix/critical-security-patch`         |

**Rules:**
- All Claude Code sessions develop on a `claude/<description>-<session-id>` branch.
- Never commit directly to `main` or `master`.
- Branch names must be lowercase with hyphens; no spaces or special characters.
- Session IDs at the end of Claude branches are required — push will fail with HTTP 403 without them.

---

## Git Workflow

### Commit Standards

Write clear, descriptive commit messages following Conventional Commits format:

```
<type>(<scope>): <short description>

[optional body]

[optional footer with issue references]
```

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation only
- `style` — formatting, whitespace (no logic change)
- `refactor` — code change that is neither a fix nor a feature
- `test` — adding or updating tests
- `chore` — build process, dependency updates, tooling

**Examples:**
```
feat(config): add default environment variables for Claude sessions
docs: create initial CLAUDE.md with project conventions
fix(scripts): correct path resolution on Linux hosts
```

### Push Protocol

Always use the explicit upstream flag:
```bash
git push -u origin <branch-name>
```

If the push fails due to a network error, retry with exponential backoff:
- Wait 2s, retry
- Wait 4s, retry
- Wait 8s, retry
- Wait 16s, retry
- After 4 retries, investigate the root cause before continuing

**Never force-push** to shared branches without explicit user approval.

### Pull / Fetch Protocol

Prefer fetching specific branches over broad fetches:
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```

---

## Development Principles

### Code Quality

1. **Minimal changes** — Only modify what is necessary. Do not refactor surrounding code, add unsolicited comments, or clean up unrelated issues.
2. **No over-engineering** — Implement the simplest solution that satisfies the requirement. Avoid abstractions for single-use cases.
3. **Security first** — Never introduce command injection, SQL injection, XSS, path traversal, or other OWASP Top 10 vulnerabilities. Fix insecure code immediately if discovered.
4. **No backwards-compatibility hacks** — Remove unused code cleanly rather than leaving stubs, re-exports, or `// removed` comments.

### File Management

- Prefer editing existing files over creating new ones.
- Never create documentation files (`*.md`, `README`) unless explicitly requested.
- Do not add or modify `.env` files with real secrets; use `.env.example` for templates.
- Do not commit files that contain credentials, API keys, or sensitive configuration.

### Testing

- Write or update tests alongside feature changes when a test suite exists.
- Never mark a task complete if tests are failing.
- Run the full test suite before pushing.

---

## AI Assistant Behavior Rules

These rules apply to Claude Code and any other AI assistant operating in this repository:

### Always Do
- Read files before modifying them.
- Check for an existing implementation before creating a new one.
- Ask for clarification when requirements are ambiguous.
- Track multi-step work with a todo list.
- Prefer reversible actions; confirm before destructive operations.

### Never Do
- Push to a branch not prefixed with the correct Claude session ID.
- Run `git push --force` without explicit user approval.
- Delete files, branches, or database tables without confirmation.
- Skip commit signing (`--no-gpg-sign`, `--no-verify`).
- Retry a failed operation indefinitely — diagnose and adapt instead.
- Add `sleep` loops to poll for completion; use background task notifications instead.
- Guess or fabricate URLs, API endpoints, or credentials.

### Risky Actions Requiring Confirmation
The following actions must be confirmed by the user before execution:
- Force push (`git push --force`)
- Hard reset (`git reset --hard`)
- Deleting files, directories, or branches
- Modifying CI/CD pipeline configuration
- Pushing to `main` / `master`
- Sending messages, creating PRs, or posting to external services

---

## Environment & Tooling

### Git Configuration (auto-applied in this environment)

```ini
user.name = Claude
user.email = noreply@anthropic.com
commit.gpgsign = true
gpg.format = ssh
```

Commit signing uses an SSH key. The sign program is located at `/tmp/code-sign`. Do not modify signing configuration.

### Recommended Tools

| Tool          | Purpose                         |
|---------------|---------------------------------|
| `gh`          | GitHub CLI for PRs, issues, CI  |
| `git`         | Version control                 |

When creating pull requests, use `gh pr create` with a HEREDOC body:
```bash
gh pr create --title "feat: short description" --body "$(cat <<'EOF'
## Summary
- What changed and why

## Test plan
- [ ] Tests pass locally
- [ ] Reviewed for security issues
EOF
)"
```

---

## Adding New Documentation

When new services, scripts, or configuration files are added to this repository:
1. Update the **Repository Structure** section of this file.
2. Add the relevant **build/run/test commands** to a new section below.
3. Document any **environment variables** required.
4. Note any **external dependencies** or prerequisite setup steps.

---

## Updating This File

This file should be updated whenever:
- A new tech stack or language is added to the repository.
- Build, test, or lint commands change.
- New branching or commit conventions are adopted.
- New AI assistant rules or restrictions are established.

Keep this file accurate and concise — it is the first document an AI assistant reads when starting work in this repository.
