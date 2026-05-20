# CLAUDE.md — AI Assistant Guide for Sebastian-Arias

This file is the primary reference for AI assistants (Claude Code, GitHub Copilot, etc.)
working inside this repository. Keep it up to date as the project evolves.

---

## Repository Overview

| Field | Value |
|---|---|
| GitHub | `Sebastian0818/Sebastian-Arias` |
| Default branch | `main` |
| Current state | Initial / empty — no application code yet |

This is a freshly initialised repository. As source files are added, update the
**Project Structure** section below to reflect them.

---

## Project Structure

```
Sebastian-Arias/
├── CLAUDE.md          ← this file (AI assistant guide)
└── ...                ← application files to be added
```

Update this tree whenever directories or top-level files are added.

---

## Development Workflow

### Branch naming

| Purpose | Pattern | Example |
|---|---|---|
| Features | `feature/<short-description>` | `feature/user-auth` |
| Bug fixes | `fix/<short-description>` | `fix/login-redirect` |
| Docs / config | `docs/<short-description>` | `docs/api-reference` |
| Claude Code tasks | `claude/<task-slug>` | `claude/add-claude-documentation-9rep4` |

### Commit messages

Use the imperative mood and keep the subject line under 72 characters:

```
Add user authentication middleware
Fix broken redirect after login
Update CLAUDE.md with project structure
```

For non-obvious changes add a short body paragraph separated by a blank line.

### Pull requests

- Title follows the same imperative style as commit messages.
- Include a **Summary** section and a **Test plan** checklist in the PR body.
- All PRs target `main` unless explicitly targeting another integration branch.
- Do **not** push directly to `main`.

---

## Key Conventions

### Code style

- Follow language-specific community standards (PEP 8 for Python, Prettier defaults
  for JS/TS, `gofmt` for Go, etc.) — enforce via automated formatters, not manual
  review comments.
- Prefer explicit over implicit: clear variable names beat terse abbreviations.
- Keep functions small and focused on a single responsibility.

### Comments

- Write comments only when the **why** is non-obvious — a hidden constraint, a
  subtle invariant, or a workaround for a specific external bug.
- Do not narrate what the code does; well-named identifiers already do that.
- No multi-line docblock walls unless the project adopts a doc-generation tool
  (e.g. JSDoc, Sphinx) — in that case follow the tool's format.

### Error handling

- Validate only at system boundaries (user input, external APIs, file I/O).
- Trust internal framework guarantees; do not add defensive checks for
  impossible states.

### Security

- Never commit secrets, credentials, or `.env` files.
- Sanitise all user-supplied input before using it in queries, shell commands,
  or HTML output.
- Follow OWASP Top 10 guidelines for web-facing code.

---

## Testing

> Update this section once a test framework is chosen.

- Run the full test suite before opening a PR.
- New features must ship with corresponding tests.
- Bug fixes must include a regression test.

```bash
# placeholder — replace with real command once framework is configured
npm test        # or: pytest / go test ./... / cargo test
```

---

## Environment Setup

> Update this section once dependencies and tooling are defined.

```bash
# 1. Clone
git clone https://github.com/Sebastian0818/Sebastian-Arias.git
cd Sebastian-Arias

# 2. Install dependencies  (update command for the chosen stack)
# npm install  /  pip install -r requirements.txt  /  go mod download

# 3. Copy and configure environment variables
# cp .env.example .env
```

---

## AI Assistant Instructions

1. **Always read this file first** before making changes to understand current
   conventions and structure.
2. **Develop on the branch specified in the task**; never push directly to `main`.
3. **Commit and push** completed work with a clear, descriptive commit message.
4. **Update this file** whenever you add significant new directories, change the
   tech stack, or establish new conventions.
5. **Do not create a pull request** unless the user explicitly asks for one.
6. **Do not add unnecessary abstractions** — implement only what the task requires.
7. **Do not leave TODO comments** in committed code; either implement it or open
   an issue.
8. When in doubt about scope or approach, ask the user rather than guessing.

---

## Updating This File

When the project grows, keep these sections current:

- **Project Structure** — reflect every new top-level directory.
- **Environment Setup** — update install and run commands for the real stack.
- **Testing** — add the actual test command once a framework is wired in.
- **Key Conventions** — add language-specific linting rules or style guides.
