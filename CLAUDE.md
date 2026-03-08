# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Status

This is a **newly initialized, empty repository**. No source code, tests, or configuration files exist yet. This CLAUDE.md will be updated as the project takes shape.

- **Remote**: `http://local_proxy@127.0.0.1:45223/git/paveosprey/Claude`
- **Owner**: paveosprey
- **Signing**: GPG/SSH commit signing is enabled — do not bypass with `--no-gpg-sign` or `--no-verify`

---

## Development Workflow

### Branch Conventions

- Feature branches follow the pattern: `claude/<description>-<session-id>`
- Never push directly to `main` or `master` without explicit user permission
- Always develop on the designated branch for a session

### Git Operations

```bash
# Standard push (always use -u)
git push -u origin <branch-name>

# Fetch a specific branch (preferred over full fetch)
git fetch origin <branch-name>
```

If a push fails due to network issues, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s). A 403 error typically means the branch name does not match the required `claude/` prefix pattern.

### Commit Messages

Write clear, descriptive commit messages:
- Use imperative mood: "Add feature" not "Added feature"
- First line: concise summary (≤72 characters)
- Body (if needed): explain *why*, not just *what*

---

## Conventions for AI Assistants

### General Principles

- **Read before modifying**: Always read a file before editing it
- **Minimal changes**: Only change what is directly requested or clearly necessary
- **No over-engineering**: Avoid adding features, abstractions, or error handling beyond what the task requires
- **No unused code**: Do not leave dead code, unused imports, or backwards-compat shims
- **Security first**: Never introduce command injection, XSS, SQL injection, or other OWASP top-10 vulnerabilities
- **No emojis**: Unless explicitly requested by the user

### File Creation

- Prefer editing existing files over creating new ones
- Do not create documentation files (README, docs) unless explicitly asked
- Do not create helper utilities for one-time operations

### Risky Actions — Always Confirm First

Before performing any of the following, explicitly confirm with the user:
- Deleting files or branches
- Force-pushing (`--force`)
- Hard resets (`git reset --hard`)
- Dropping database tables or destructive schema changes
- Pushing to shared/production branches
- Sending messages or posting to external services
- Modifying CI/CD pipelines

Do **not** bypass git hooks (`--no-verify`) unless the user explicitly requests it.

---

## Project Setup (To Be Updated)

As this project grows, document the following here:

### Language & Framework

> _To be filled in once the project stack is decided._

### Running the Project

```bash
# To be documented
```

### Running Tests

```bash
# To be documented
```

### Building / Linting

```bash
# To be documented
```

### Environment Variables

> _Document required environment variables here as they are added._

---

## Project Setup

### Language & Framework

Vanilla HTML/CSS/JavaScript — no build step, no dependencies, no server required.

### Running the Project

Open `index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

### Running Tests

No automated test suite yet. Manual testing: open `index.html` and verify prime output for known inputs (e.g. count=10 should yield `2, 3, 5, 7, 11, 13, 17, 19, 23, 29`).

### Building / Linting

No build step. The app is a single self-contained file.

### Environment Variables

None required — all computation runs client-side in the browser.

---

## Key Files

| Path | Purpose |
|------|---------|
| `index.html` | Entire application — UI, styles, and prime-generation logic |
| `CLAUDE.md` | This file |

---

_This file should be kept up to date as the project evolves. Update it whenever the stack, structure, or conventions change significantly._
