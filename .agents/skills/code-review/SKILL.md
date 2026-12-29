---
name: code-review
description: >-
  Performs structured code and security reviews for ConTUI diffs, files, or
  pull requests against CODE_QUALITY.md and SECURITY.md. Use when the user asks
  to review changes, audit a PR, check code quality or security before merging,
  or catch ConTUI-specific bugs.
---

# Code Review Workflow (ConTUI)

Review diffs or PRs against the repository's real conventions and failure modes.

## References
- Quality standards & known debt: [`CODE_QUALITY.md`](../../../CODE_QUALITY.md)
- Security rules & threat model: [`SECURITY.md`](../../../SECURITY.md)

## 1. Gather Scope

- For local working changes: `git status -s && git diff` (and `git diff --cached`)
- For a branch vs `main`: `git diff main...HEAD`
- For a PR (when `gh` is available): `gh pr view <num>` and `gh pr diff <num>`

Read full surrounding code for any modified function before raising a finding.

## 2. Review Checklist

### Correctness & Docker Client
- Async Docker calls run via `DockerClient._run_sync()` and `@_handle_errors`.
- Specific Docker SDK exceptions are ordered before base classes (e.g., `ImageNotFound` before `NotFound`).
- Caller dicts are not mutated in place (copy before `.pop()`).
- `run_compose_action()` return codes (`code, out`) are checked and surfaced on non-zero exit.
- `DataTable` selections resolve by `RowKey`, not solely `cursor_row`; multi-tag image keys remain unique.
- `open()` specifies `encoding="utf-8"`.

### Security
- No `shell=True` subprocess calls; shell fragments use `shlex.quote()`.
- Compose actions remain allowlisted (`up`, `down`, `start`, `stop`, `restart`, `pull`).
- Destructive operations (delete, prune, `compose down`) gate behind `ConfirmDialog(..., danger=True)`; `bridge`/`host`/`none` networks stay protected.
- Untrusted Docker/user strings placed inside Rich markup are escaped with `rich.markup.escape()` (or rendered with `markup=False`).
- File writes/exports handle directory checks, dot segments (`..`), and overwrite risk cleanly.
- No secrets/tokens logged, persisted in `~/.config/contui/config.json`, or committed.
- Workflow changes keep least-privilege `permissions` and avoid mutable action tags where feasible.

### UI, Theming & Docs Parity
- Shared styles live in `contui/styles.tcss` using `$theme` variables (no new hardcoded hex colors or duplicated `DEFAULT_CSS`).
- No `border-top` on single-line `Tab`, `Footer`, or `.actions-bar` widgets.
- Keybinding changes are reflected in `contui/modals/help_dialog.py` and `README.md`.
- No newly introduced dead widgets or silent `except Exception: pass` blocks.

### Cross-Platform Tests & CI
- Pilot tests set `app._connected = True` and mock Docker/subprocess calls.
- Modal/form tests cover invalid inputs, `-invalid` clearing, Cancel/Esc, and valid submission without relying on flaky cross-platform click coordinates.
- Any POSIX syntax in `.github/workflows/` sets `shell: bash` for Windows runners.

## 3. Run Checks (When Reviewing Local Changes)

```bash
ruff check . && pytest
```

## 4. Output Format

Report findings grouped by severity (`Critical` / `High` / `Medium` / `Low` / `Nit`):
- Include exact `file:line`, concrete failure scenario or impact, and a minimal suggested fix.
- Separate real issues introduced by the diff from pre-existing tech debt tracked in [`CODE_QUALITY.md`](../../../CODE_QUALITY.md).
- Keep praise brief; if no blocking issues exist, say so explicitly along with any residual risks or untested paths.
