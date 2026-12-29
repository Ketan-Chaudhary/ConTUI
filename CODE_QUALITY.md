# Code Quality Guide

This document defines the code quality standards, baseline metrics, testing
conventions, review criteria, and tracked technical debt for **ConTUI**
(`v1.0.0`).

## Current Quality Baseline

| Metric | Current State | Notes |
| :--- | :--- | :--- |
| **Lint (`ruff check .`)** | Passing | Rules `E`, `F`, `W`, `I` (ignoring `E501`), `line-length = 100`, `target-version = "py310"` |
| **Tests (`pytest`)** | `62` tests passing | 8 test modules under `tests/`, `asyncio_mode = "auto"` |
| **CI Matrix** | Ubuntu, Windows, macOS × Python `3.10`–`3.13` | Runs `lint` → `test` → `build-check` (PyInstaller + `python -m build`) |
| **Codebase size** | `7,439` lines in `contui/` (incl. `693` lines `styles.tcss`), `1,576` lines in `tests/` | 28 source files + 8 test files |
| **Theme stylesheet (`styles.tcss`)** | `0` hardcoded hex colors | Fully variable-driven (`$background`, `$surface`, `$primary`, etc.) |
| **Hex colors in Python files** | `242` occurrences | Mix of `themes.py` definitions, Rich markup, and inline `DEFAULT_CSS` in modals/widgets |
| **Broad `except Exception` blocks** | `53` occurrences in `contui/` | Many silently `pass` without logging or narrowing exception types |
| **Static typing / coverage / SAST** | Not yet configured in CI | No `mypy`/`pyright`, `pytest-cov`, `ruff format --check`, or `bandit` |

## Tooling & Configuration

Defined in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "W", "I"]
ignore = ["E501"]
```

### Local Verification Commands

```bash
# Lint check (CI gate)
ruff check .

# Full test suite (CI gate)
pytest

# Verbose single-module run
pytest tests/test_forms_validation.py -v

# Package build check (CI gate)
python -m build
```

### Recommended Tooling Upgrades
1. Enable `ruff format --check .` in CI for consistent formatting.
2. Expand Ruff lint rules incrementally: `B` (flake8-bugbear), `UP` (pyupgrade), `SIM` (flake8-simplify), `RUF` (Ruff-specific), and `S` (Bandit subset for security).
3. Add `mypy` or `pyright` for type-checking `contui/docker_client.py` and modal return types first.
4. Add `pytest-cov` reporting to highlight untested screens (`volumes.py`, `networks.py`, `compose.py`, `system.py`).

## Coding & Architecture Standards

### 1. Async & Docker SDK Access
- Route all Docker Engine API calls through the `DockerClient` singleton (`contui/docker_client.py`).
- Run synchronous `docker-py` calls via `await self._run_sync(...)` so Textual's event loop stays responsive.
- Decorate async client methods with `@_handle_errors` so UI layers handle `DockerClientError` uniformly.
- Use `@work(exclusive=True)` for overlapping UI refresh or action handlers.
- Do **not** mutate caller-provided dicts in-place inside `DockerClient` methods (copy before `.pop()`).
- Always check and surface `(returncode, output)` from `run_compose_action()`.

### 2. Textual UI & `DataTable` Discipline
- Wrap bulk table refreshes in `with self.app.batch_update():`.
- Diff rows by `RowKey` and update existing rows with `table.update_cell(key, col_key, val, update_width=True)` instead of clearing/rebuilding tables.
- Resolve the selected item by `RowKey` (`table.coordinate_to_cell_key(table.cursor_coordinate)`), never solely by `cursor_row`, so reordering/filtering cannot target the wrong resource.
- Ensure row keys are unique (for images, include repository and tag alongside `full_id`).
- Keep shared styles in `contui/styles.tcss` using `$theme` variables rather than duplicating CSS inside `DEFAULT_CSS` or hardcoding hex colors.
- Do not add `border-top` to single-line `Tab`, `Footer`, or `.actions-bar` widgets (causes clipping/displacement).

### 3. Input Validation & Error Handling
- Use `InputDialog` / `MultiInputDialog` with `required=True` and `validator` callbacks for modal text entry.
- On invalid inputs: apply `.add_class("-invalid")`, display actionable feedback via `#dialog-error` or `self.notify(..., severity="error")`, and clear `-invalid` in `on_input_changed`.
- Prefer narrow exception types (`OSError`, `ValueError`, `DockerClientError`, `NoMatches`) over bare `except Exception: pass`.
- Always pass `encoding="utf-8"` when reading or writing text files with `open()`.

### 4. Documentation & Keybinding Parity
- Follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages and PR titles.
- Keep docstrings concise on public classes, dialogs, and helper functions; use `from __future__ import annotations` and clear type hints.
- Whenever a keybinding is added, removed, or renamed, update:
  1. The widget's `BINDINGS` list and `.actions-bar` text.
  2. `contui/modals/help_dialog.py`.
  3. `README.md` keyboard shortcut tables.

## Testing Standards

- **Headless CI compatibility**: Never require a live Docker daemon. Set `app._connected = True` in Pilot tests and mock `DockerClient` methods or `subprocess.run`.
- **Cross-platform stability**:
  - Avoid relying on flaky coordinate-based `pilot.click()` for positive-path modal submits on macOS ARM64 CI; keep click wiring tested on one assertion and use `dialog._submit()` where appropriate (see `tests/test_input_dialog.py`).
  - Drain extra `await pilot.pause()` cycles around `Input.Changed` reactions when slower Windows CI runners are affected (see `tests/test_forms_validation.py`).
- **Expected test coverage for new code**:
  - Pure parsing/formatting/validation helpers → fast synchronous unit tests.
  - Modals and interactive forms → Pilot tests verifying invalid-state blocking, `-invalid` clearing, Cancel/Esc behavior, and valid submission.
  - Screens/tabs → Pilot tests verifying `RowKey` selection, search/filter lifecycle, and mocked Docker error notifications.
  - Destructive/security-sensitive logic → verify confirmation dialog gating and rejection of malformed inputs.

## Verified Findings & Technical Debt Backlog

| Priority | Location | Finding | Recommended Fix |
| :--- | :--- | :--- | :--- |
| **High** | `contui/docker_client.py:38-41` | `ImageNotFound` is a subclass of `NotFound`, so `except NotFound` catches it first and `except ImageNotFound` is unreachable. | Place `except ImageNotFound` **before** `except NotFound`. |
| **High** | `contui/screens/compose.py:293-339` | `action_compose_start`, `action_compose_stop`, `action_compose_restart`, and `action_compose_pull` discard `code, out` and always report success even on non-zero exit. | Check `if code == 0:` and surface errors on failure. |
| **Medium** | `contui/modals/dockerfile_editor.py:127, 201, 228` | `open()` omits `encoding="utf-8"`, which can fail on Windows default encodings (e.g., CP1252). | Pass `encoding="utf-8"` to all `open()` calls. |
| **Medium** | `contui/modals/dockerfile_editor.py:221` | `tag.count(":") > 1` rejects valid private registry tags containing ports (e.g., `registry.example.com:5000/app:1.0`). | Reuse the `last_colon > last_slash` parsing pattern from `ImagesTab._do_pull`. |
| **Medium** | `contui/screens/compose.py:372` | Editing a Compose file opens `DockerfileEditorDialog`, showing Dockerfile title and syntax highlighting for YAML files. | Generalize into a shared `FileEditorDialog` parameterized by `title` and `language`. |
| **Medium** | `contui/docker_client.py:267-280` | `create_container(config)` mutates the caller's dict in place via `config.pop(...)`. | Work on a shallow copy (`cfg = dict(config)`). |
| **Medium** | `contui/docker_client.py:576-687` | Compose binary lookup and `-f`/`-p` command construction are duplicated across `run_compose_action`, `get_compose_logs`, and `stream_compose_logs`. | Extract a shared `_build_compose_cmd(...)` helper (with action allowlisting). |
| **Medium** | `contui/modals/container_create.py`, `dockerfile_editor.py`, `inspect_dialog.py`, `shell_picker.py`, `image_layers.py`, `widgets/stats_display.py`, `widgets/pull_progress.py` | Inline `DEFAULT_CSS` and Rich markup retain hardcoded hex colors, so these modals do not fully adapt to non-default themes. | Migrate inline CSS to theme variables in `contui/styles.tcss`. |
| **Medium** | `contui/widgets/search_bar.py:19-51` vs `contui/styles.tcss:632-664` | `SearchBar` CSS rules are duplicated in both files. | Keep a single source of truth in `contui/styles.tcss`. |
| **Medium** | `contui/widgets/pull_progress.py` | `PullProgress` widget is unreferenced anywhere else and uses legacy GitHub-dark hex colors. | Either integrate it into image pulling (`ImagesTab._do_pull`) with theme variables or remove dead code. |
| **Medium** | `contui/modals/container_create.py:31-127` | `is_host_port_in_use()` probes IPv4 (`AF_INET`) only, and `check_port_conflicts()` invokes `docker_client.client.containers.list(...)` synchronously on the UI thread. | Add IPv6 check (`AF_INET6`) and offload daemon queries to a worker/executor. |
| **Low** | `contui/widgets/log_viewer.py:322-323` | `_all_lines.pop(0)` is `O(n)` at the 5,000-line cap; `HelpDialog` still describes filtering as regex while code does case-insensitive substring matching. | Switch to `collections.deque(maxlen=self.MAX_BUFFER_LINES)` and align `HelpDialog` wording or add regex mode. |
| **Low** | `contui/modals/help_dialog.py` | `ContainersTab` binds `c` (`create_container`) and `ImagesTab` binds `e` (`edit_dockerfile`), but both are missing from `HelpDialog`. | Sync `HelpDialog` with actual `BINDINGS`. |
| **Low** | `contui/` (53 occurrences) | Broad `except Exception` handlers obscure root causes during debugging. | Narrow exceptions where possible and surface/log unexpected failures. |
| **Low** | `tests/` | `VolumesTab`, `NetworksTab`, `ComposeTab` actions, `SystemTab`, and `DockerClient` async methods have limited direct unit/mock coverage. | Add mocked unit tests for those tabs and `DockerClient`. |

## Code Review Quality Gate

Before approving a pull request, reviewers should confirm:
- [ ] Scope is focused and matches the PR description and Conventional Commit title.
- [ ] `ruff check .`, `pytest`, and build verification pass on all matrix OS/Python combinations.
- [ ] No new `except Exception: pass`, dead code, duplicated CSS, or hardcoded hex colors were added.
- [ ] Async Docker calls use `_run_sync` + `@_handle_errors`; `DataTable` selections use `RowKey`.
- [ ] Docs (`HelpDialog`, `README.md`, `SECURITY.md`) are updated when behavior or shortcuts change.
- [ ] Security checks in [`SECURITY.md`](SECURITY.md) are satisfied.
