---
name: contui
description: >-
  Project guide and development runbook for ConTUI, a Python/Textual terminal
  Docker management dashboard. Use when exploring the codebase, adding or
  modifying tabs, modals, widgets, themes, or DockerClient operations, running
  lint/tests/PyInstaller builds, or preparing PRs and releases for ConTUI.
---

# ConTUI Project Skill

Use this skill to work efficiently and accurately on **ConTUI** (`contui`
`v1.0.0`), a keyboard-driven terminal UI for managing Docker built with
Python, Textual, Rich, and `docker-py`.

## Project Details

| Property | Value |
| :--- | :--- |
| **Package / CLI** | `contui` (`contui = "contui.app:main"`) |
| **Version** | `1.0.0` (`pyproject.toml` and `contui/__init__.py`) |
| **Repository** | `https://github.com/Ketan-Chaudhary/contui` |
| **License** | MIT (`LICENSE` / `pyproject.toml`) |
| **Python** | `>=3.10` (CI matrix: `3.10`–`3.13`) |
| **Core deps** | `textual>=1.0.0`, `docker>=7.0.0`, `rich>=13.0.0` |
| **Optional deps** | `syntax`: `textual[syntax]`; `dev`: `textual-dev>=1.0.0`, `pytest>=7.0`, `pytest-asyncio>=0.21.0`, `ruff>=0.1.0` |
| **User config** | `~/.config/contui/config.json` (theme persistence only) |
| **CI / Release** | `.github/workflows/ci.yml` (lint → test → build-check), `.github/workflows/release.yml` (verify → binaries + wheel → `SHA256SUMS.txt` + release) |

## Repository Structure

```text
contui/
├── pyproject.toml                   # Packaging, entry point, pytest & ruff config
├── README.md                        # User docs, shortcuts, architecture overview
├── SECURITY.md                      # Threat model, controls, hardening backlog
├── CODE_QUALITY.md                  # Quality standards, metrics, tech-debt log
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md     # PR description & verification checklist
│   ├── ISSUE_TEMPLATE/              # bug_report.md, feature_request.md
│   ├── dependabot.yml               # Monthly pip & github-actions updates
│   └── workflows/
│       ├── ci.yml                   # Ruff → pytest matrix (3.10–3.13) → PyInstaller + build
│       └── release.yml              # Verify gate → native binaries + sdist/wheel → SHA256SUMS
├── .agents/skills/                  # contui, commit-message, pull-request, code-review, release
├── contui/
│   ├── __init__.py                  # __version__, __app_name__
│   ├── app.py                       # ConTUIApp, tabs 1–6, global bindings, PyInstaller CSS_PATH
│   ├── docker_client.py             # Singleton async Docker SDK & Compose CLI wrapper
│   ├── themes.py                    # 2 custom + 7 built-in themes (9 total), JSON persistence
│   ├── styles.tcss                  # Variable-driven theme stylesheet (0 hardcoded hex colors)
│   ├── screens/                     # containers, images, volumes, networks, compose, system
│   ├── widgets/                     # container_detail, log_viewer, pull_progress (unused), search_bar, stats_display
│   └── modals/                      # confirm_dialog, container_create, dockerfile_editor, exit_dialog,
│                                    # help_dialog, image_layers, input_dialog, inspect_dialog, shell_picker, theme_dialog
└── tests/                           # 8 pytest modules (62 tests, asyncio_mode = "auto")
```

## Essential Commands

```bash
# Editable install with dev tools
pip install -e ".[dev]"

# Launch the TUI
contui

# Lint (matches CI)
ruff check .

# Run full test suite (matches CI)
pytest

# Run a single test file
pytest tests/test_forms_validation.py -v

# Verify Python wheel/sdist build
python -m build

# Verify PyInstaller standalone binary (Linux/macOS)
pyinstaller --onefile --name contui \
  --collect-all textual \
  --add-data "contui/styles.tcss:contui" contui/app.py

# Verify PyInstaller standalone binary (Windows PowerShell)
pyinstaller --onefile --name contui `
  --collect-all textual `
  --add-data "contui/styles.tcss;contui" contui/app.py
```

Note: `.gitignore` ignores `scripts/`, `test-*/`, `dist/`, `build/`, and `*.spec`. Do not commit build artifacts.

## Architectural Patterns & Invariants

1. **Non-blocking Docker calls**: `DockerClient` (`contui/docker_client.py`) is a singleton wrapping `docker.from_env()`. Synchronous SDK calls run through `_run_sync()` (`loop.run_in_executor`). Wrap new async client methods with `@_handle_errors` so callers catch `DockerClientError`.
2. **Exclusive workers & smooth tab switching**: Use Textual `@work(exclusive=True)` for overlapping refresh/action calls (`containers.py`, `compose.py`, `app.py`). `ConTUIApp._refresh_active_tab` sleeps `0.3s` so tab transition animations complete before querying Docker.
3. **Flicker-free `DataTable` updates & safe selection**: Wrap updates in `with self.app.batch_update():`, diff rows by `RowKey`, and update existing cells via `table.update_cell(..., update_width=True)`. Always resolve the selected item using `table.coordinate_to_cell_key(table.cursor_coordinate)` (`RowKey`), never solely by `cursor_row`, to avoid targeting the wrong resource after reordering or filtering.
   - For images, compose row keys as `f"{img['full_id']}:{img['repository']}:{img['tag']}"` to prevent duplicate key collisions when one image has multiple tags.
4. **Dynamic theming & TCSS**: Put shared styles in `contui/styles.tcss` using Textual theme variables (`$background`, `$surface`, `$panel`, `$primary`, `$secondary`, `$accent`, `$success`, `$warning`, `$error`, `$foreground`, `$text-muted`, `$border`). Avoid adding hardcoded hex colors to `DEFAULT_CSS`.
   - Avoid putting `border-top` on single-line `Tab`, `Footer`, or `.actions-bar` widgets (it clips text or pushes content off-screen).
   - Keep `CSS_PATH` working under PyInstaller (`sys.frozen` / `sys._MEIPASS` check in `contui/app.py`).
5. **Form validation & pre-flight checks**:
   - Use `InputDialog` / `MultiInputDialog` with `required=True` and `validator` callbacks; they toggle `-invalid` on `Input`, display `#dialog-error`, and clear errors on `Input.Changed`.
   - For container creation, preserve `check_port_conflicts()` (duplicate form mappings → running container port bindings → `is_host_port_in_use()` socket bind + privileged-port `connect_ex` fallback).
   - Keep private registry port parsing intact (`last_colon > last_slash` in `ImagesTab._do_pull`).
6. **Terminal attach (`docker exec -it`)**: `ContainersTab._validate_and_attach` inspects container state, verifies non-numeric `-u` users and custom executables before suspending Textual via `driver.stop_application_mode()`, runs `subprocess.run` with an argument list, pauses for Enter on fast non-zero exits (`duration < 2.0` and exit code not in `(0, 130)`), then restores `driver.start_application_mode()`.
7. **Command palette & exit flow**: `q` / `Ctrl+C` opens `ExitDialog` (Quit / Theme Settings / Esc); `Quit` in the Textual command palette (`get_system_commands`) calls `self.exit` directly.
8. **Destructive actions & protections**: Always wrap deletions, `compose down`, and prunes in `ConfirmDialog(..., danger=True)`. Keep deletion blocked for system networks (`bridge`, `host`, `none`).

## Common Workflows

### Adding a New Tab or Resource Action
1. Add async method(s) to `DockerClient` in `contui/docker_client.py` using `_run_sync` and `@_handle_errors`.
2. Add or update the screen under `contui/screens/`, wiring `BINDINGS`, `.actions-bar`, `SearchBar` (if table-backed), and `RowKey` lookup.
3. If adding a new tab, register its `TabPane`, number binding, `on_key` mapping, and `tab_map` entry in `contui/app.py`.
4. Update `contui/modals/help_dialog.py` and `README.md` keyboard shortcut tables so help stays in sync with bindings.
5. Add unit/Pilot tests under `tests/`.

### Adding a Theme
1. Built-in Textual themes only need a `ThemeMeta` entry in `AVAILABLE_THEMES` in `contui/themes.py`.
2. Custom themes also need a `Theme(...)` definition in `CUSTOM_THEMES` so `register_themes(app)` registers them at startup.
3. Verify live preview and Escape revert via `tests/test_app.py`.

### Preparing a Release
1. Bump version in **both** `pyproject.toml` and `contui/__init__.py`.
2. Ensure `ruff check .`, `pytest`, and `python -m build` pass (CI must be green on `main`).
3. Push a `v*` git tag matching `contui.__version__` (e.g., `v1.0.0`); `.github/workflows/release.yml` verifies lint/tests/tag match, builds native binaries + wheel/sdist, generates `SHA256SUMS.txt`, and publishes the GitHub Release.

## Cross-Platform CI Testing Rules

- Set `app._connected = True` in headless Pilot tests that inspect tabs, modals, or widgets (CI runners have no Docker daemon).
- Prefer calling `dialog._submit()` for positive-path submission in modal tests when `pilot.click()` is flaky on macOS ARM64 CI, while keeping one click-wiring assertion on the error path (see `tests/test_input_dialog.py`).
- Add extra `await pilot.pause()` drains when testing `Input.Changed` class toggles if slower Windows CI runners lag an event tick (see `tests/test_forms_validation.py`).
- Always use `shell: bash` for POSIX shell syntax in GitHub Actions steps that may run on Windows runners.
- Mock `DockerClient` methods or `subprocess.run` rather than requiring a live daemon.

## Workflow Skills

- [`.agents/skills/commit-message/SKILL.md`](../commit-message/SKILL.md) — Draft and create Conventional Commits matching ConTUI's history and staging rules.
- [`.agents/skills/pull-request/SKILL.md`](../pull-request/SKILL.md) — Verify branches, fill `.github/PULL_REQUEST_TEMPLATE.md`, and create/update PRs.
- [`.agents/skills/code-review/SKILL.md`](../code-review/SKILL.md) — Review local diffs or PRs against `CODE_QUALITY.md` and `SECURITY.md`.
- [`.agents/skills/release/SKILL.md`](../release/SKILL.md) — Bump versions, open `release/vX.Y.Z`, and tag releases.

## Related Docs & Verification

Before opening or reviewing a PR, consult and follow:
- [`.github/PULL_REQUEST_TEMPLATE.md`](../../../.github/PULL_REQUEST_TEMPLATE.md) — PR checklist and required testing notes.
- [`SECURITY.md`](../../../SECURITY.md) — Docker socket threat model, subprocess/path/markup rules, and hardening backlog.
- [`CODE_QUALITY.md`](../../../CODE_QUALITY.md) — Ruff rules, quality standards, known bugs/tech debt, and review criteria.

### Quick Verification Checklist
1. `ruff check .` reports `All checks passed!`
2. `pytest` passes without requiring a live Docker daemon.
3. New or changed bindings appear in `HelpDialog` and `README.md`.
4. New CSS uses `$theme` variables in `contui/styles.tcss`.
5. No hardcoded secrets, unvalidated shell strings, or unescaped user-supplied Rich markup were introduced.
