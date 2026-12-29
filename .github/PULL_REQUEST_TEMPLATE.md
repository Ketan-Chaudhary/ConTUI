## Description

<!-- Provide a clear, concise summary of what changed and why. -->

### Related Issue(s)

<!-- Link related issues using closing keywords where applicable, e.g. Closes #42 -->
- Fixes / Closes #

## Type of Change

<!-- Check all that apply. Follow Conventional Commits for the PR title (e.g. feat:, fix:, refactor:, docs:, test:, ci:). -->
- [ ] `feat`: New feature
- [ ] `fix`: Bug fix
- [ ] `perf`: Performance improvement
- [ ] `refactor`: Code refactoring (no functional change)
- [ ] `style` / `ui`: Styling, TCSS, or theme changes
- [ ] `test`: Adding or updating tests
- [ ] `docs`: Documentation updates
- [ ] `ci` / `build`: CI workflow, packaging, or PyInstaller changes
- [ ] `security`: Security fix or hardening
- [ ] `chore`: Maintenance / version bump / dependency update

## Affected Areas

- [ ] Core app / routing / keybindings (`contui/app.py`)
- [ ] Docker / Compose client (`contui/docker_client.py`)
- [ ] Themes / config persistence (`contui/themes.py`, `contui/styles.tcss`)
- [ ] Screens (`contui/screens/`)
- [ ] Widgets (`contui/widgets/`)
- [ ] Modals (`contui/modals/`)
- [ ] Tests (`tests/`)
- [ ] CI / release workflows (`.github/workflows/`)
- [ ] Documentation (`README.md`, `SECURITY.md`, `CODE_QUALITY.md`, `.agents/skills/`)

## Visual Changes / Screenshots

<!-- Optional for TUI layout, tab, modal, widget, or theme changes. Remove or mark N/A if no UI changes. -->

| Before | After |
| :--- | :--- |
| <!-- N/A or attach in PR comment --> | <!-- N/A or attach in PR comment --> |

## Testing Performed

<!-- Describe how you verified these changes. Include OS, Python version, and whether a live Docker daemon was used. -->

- **Environment**: <!-- e.g. Arch Linux / Ubuntu 24.04 / macOS / Windows, Python 3.12 -->
- **Docker daemon**: <!-- Tested with live daemon / Mocked only -->

Commands run:
- [ ] `ruff check .`
- [ ] `pytest`
- [ ] `python -m build` *(if packaging/dependencies/entry points changed)*
- [ ] PyInstaller build verified *(if assets, hidden imports, or `CSS_PATH` changed)*

## Cross-Platform & Headless CI Checklist

- [ ] New UI/Pilot tests set `app._connected = True` and mock Docker/subprocess calls (no daemon required on CI).
- [ ] Async modal tests avoid flaky platform-specific click timing (see `tests/test_input_dialog.py` and `tests/test_forms_validation.py`).
- [ ] File I/O uses explicit `encoding="utf-8"` and `pathlib` / `os.path` safely across Linux, macOS, and Windows.
- [ ] Any new POSIX commands in `.github/workflows/` specify `shell: bash` for Windows runners.

## Code Quality Checklist

- [ ] New async Docker SDK calls run through `DockerClient._run_sync()` and `@_handle_errors`.
- [ ] `DataTable` updates use `app.batch_update()` / `update_cell`, and selections resolve via `RowKey` (not only `cursor_row`).
- [ ] Styling uses dynamic theme variables (`$background`, `$surface`, `$primary`, etc.) rather than hardcoded hex colors.
- [ ] Keybindings added/changed are reflected in `contui/modals/help_dialog.py` and `README.md`.
- [ ] No unused imports, dead widgets, or unnecessary broad `except Exception: pass` blocks introduced.
- [ ] Version bump (if releasing) updates both `pyproject.toml` and `contui/__init__.py`.

## Security Checklist

- [ ] Subprocess invocations use argument lists (no `shell=True`); any shell command snippet uses `shlex.quote`.
- [ ] Destructive actions (delete, prune, `compose down`) require `ConfirmDialog(..., danger=True)`.
- [ ] System networks (`bridge`, `host`, `none`) remain protected from deletion.
- [ ] Dynamic Docker/user strings interpolated into Rich markup are escaped with `rich.markup.escape` (or rendered with `markup=False`).
- [ ] No credentials, tokens, or secrets are logged, persisted to `~/.config/contui/config.json`, or committed.
- [ ] Any new/updated GitHub Actions or dependencies are documented and minimal.

## Breaking Changes & Notes for Reviewers

<!-- Call out breaking changes, follow-up tasks, or areas that need extra scrutiny. Write "None" if not applicable. -->
None.
