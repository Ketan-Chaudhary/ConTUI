---
name: commit-message
description: >-
  Drafts and creates Conventional Commit messages for ConTUI based on staged
  and unstaged git changes. Use when the user asks to write a commit message,
  stage and commit changes, split work into atomic commits, or check commit
  history formatting in this repository.
---

# Commit Message Workflow (ConTUI)

Follow this procedure to produce accurate, concise Conventional Commits matching
ConTUI's repository history.

## 1. Inspect Current Changes & Style

Run in one command before writing a message:

```bash
git status -s && git diff --cached --stat && git diff --stat && git log -n 10 --oneline
```

- If nothing is staged yet, inspect `git diff` and stage only the intended files.
- If unrelated changes are mixed together, suggest splitting them into separate atomic commits.

## 2. Staging Safety Check

Never stage:
- Build/packaging outputs: `dist/`, `build/`, `*.egg-info/`, `*.spec`
- Environments/caches: `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`
- Local-only ignored paths: `scripts/`, `test-*/`, `.directory`
- Secrets or credentials: `.env`, API keys, tokens, `~/.config/contui/config.json`

## 3. Format Rules

```text
<type>(<optional-scope>): <imperative summary>

[optional body explaining WHY, not just WHAT]

[optional footer: Closes #123 / BREAKING CHANGE: ...]
```

### Types
| Type | When to Use |
| :--- | :--- |
| `feat` | New user-facing feature or capability |
| `fix` | Bug fix or CI stability fix |
| `refactor` | Code restructuring with no behavior change |
| `perf` | Performance or responsiveness improvement |
| `style` | TCSS/theme/visual styling or formatting only |
| `test` | Adding, updating, or stabilizing tests |
| `docs` | Documentation (`README.md`, `SECURITY.md`, `CODE_QUALITY.md`, skills) |
| `ci` | GitHub Actions workflows, Dependabot, build matrix |
| `security` | Security hardening or vulnerability fix |
| `chore` | Version bumps, dependencies, housekeeping |

### Recommended Scopes
`app`, `docker`, `containers`, `images`, `volumes`, `networks`, `compose`,
`system`, `themes`, `forms`, `terminal`, `logs`, `layers`, `ci`, `docs`, `tests`.

### Style Constraints
- Imperative subject line, lowercase after the colon, no trailing period, ≤72 characters.
- Reference real behavior from `git diff` — never invent changes or unrun tests.
- Add a body only when useful (root cause, rationale, trade-off).
- For breaking changes, use `!` after type/scope (e.g., `feat(docker)!: ...`) and/or a `BREAKING CHANGE:` footer.

### Examples
- `feat(forms): add port conflict pre-flight check and input validation`
- `feat(terminal): add input validation and pre-flight error handling for shell picker`
- `fix: stabilize CPU validation test for Windows CI`
- `test: set app._connected = True in layer and shell picker tests for CI runners`
- `chore: bump version to v1.0.0`
- `docs: add security policy, code quality guide, and PR template`

## 4. Commit & Verify

When committing code changes (not docs-only), run verification first if not already done:

```bash
ruff check . && pytest
```

Commit with the approved message:

```bash
git commit -m "<subject>" -m "<body>"
```

Verify the result:

```bash
git log -n 1 --stat && git status -s
```
