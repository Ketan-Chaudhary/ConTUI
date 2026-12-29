---
name: pull-request
description: >-
  Prepares, validates, and creates or updates GitHub Pull Requests for ConTUI
  using the repository PR template, CI checks, and code quality/security rules.
  Use when the user asks to open a PR, draft a PR title and description, check
  PR readiness, or prepare a branch for review.
---

# Pull Request Workflow (ConTUI)

Use this procedure to prepare high-signal PRs targeting `main` in
`Ketan-Chaudhary/contui`.

## References
- Template: [`.github/PULL_REQUEST_TEMPLATE.md`](../../../.github/PULL_REQUEST_TEMPLATE.md)
- Quality rules: [`CODE_QUALITY.md`](../../../CODE_QUALITY.md)
- Security rules: [`SECURITY.md`](../../../SECURITY.md)

## 1. Inspect Branch & Diff Against `main`

```bash
git branch --show-current && git status -s && git log main..HEAD --oneline && git diff main...HEAD --stat
```

- Work on a feature/fix/release branch (`feat/<topic>`, `fix/<topic>`, `docs/<topic>`, `refactor/<topic>`, `chore/<topic>`, `release/vX.Y.Z`), never directly on `main`.
- Confirm there are no stray untracked/ignored artifacts or unrequested edits.
- Review `git diff main...HEAD` before writing the summary so every claim is verified.

## 2. Run Pre-PR Checks

```bash
ruff check . && pytest
```

Also run when applicable:
- `python -m build` — if `pyproject.toml`, dependencies, entry points, or packaging changed.
- PyInstaller build — if assets (`styles.tcss`), hidden imports, or `CSS_PATH` changed (see [`.agents/skills/contui/SKILL.md`](../contui/SKILL.md)).

## 3. Check ConTUI-Specific Parity

- If any keybinding changed, confirm updates in:
  1. Widget `BINDINGS` and `.actions-bar` text
  2. `contui/modals/help_dialog.py`
  3. `README.md` keyboard shortcut tables
- Verify new Pilot tests set `app._connected = True` and mock Docker/subprocess calls (headless CI).
- Verify any new file `open()` specifies `encoding="utf-8"` and any POSIX workflow step on Windows uses `shell: bash`.

## 4. Draft PR Title & Body

- **Title**: Conventional Commit style matching the primary change.
- **Body**: Follow [`.github/PULL_REQUEST_TEMPLATE.md`](../../../.github/PULL_REQUEST_TEMPLATE.md) section by section:
  - Fill in **Description** and **Related Issue(s)** (`Closes #<id>` if applicable).
  - Check only the boxes that are actually verified.
  - Record exact **Environment**, **Docker daemon** mode (live vs mocked), and commands run.
  - List **Breaking Changes & Notes for Reviewers** (or `None.`).

## 5. Create or Update the PR

Only push or open the PR when the user asks to publish it:

```bash
git push -u origin "$(git branch --show-current)"
gh auth status
gh pr create --base main --title "<title>" --body-file /tmp/pr_body.md
```

- If `gh` is unavailable or unauthenticated, return the exact PR title, Markdown body, and compare URL.
- Note that `.github/workflows/ci.yml` will run `lint` → `test` (Linux/macOS/Windows × Python `3.10`–`3.13`) → `build-check`.
