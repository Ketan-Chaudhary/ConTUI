<h1 align="center">ConTUI</h1>

<p align="center">
  <strong>A fast, keyboard-driven Docker management dashboard for the terminal.</strong>
</p>

<p align="center">
  <a href="https://github.com/Ketan-Chaudhary/contui/releases"><img src="https://img.shields.io/github/v/release/Ketan-Chaudhary/contui?style=flat-square&color=blue" alt="Latest Release"></a>
  <a href="https://github.com/Ketan-Chaudhary/contui/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Ketan-Chaudhary/contui/ci.yml?branch=main&style=flat-square&label=CI" alt="CI Status"></a>
  <a href="https://github.com/Ketan-Chaudhary/contui/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+">
  <a href="https://github.com/Ketan-Chaudhary/contui/stargazers"><img src="https://img.shields.io/github/stars/Ketan-Chaudhary/contui?style=flat-square&color=yellow" alt="GitHub Stars"></a>
  <a href="https://github.com/Ketan-Chaudhary/contui/issues"><img src="https://img.shields.io/github/issues/Ketan-Chaudhary/contui?style=flat-square" alt="Issues"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#keyboard-shortcuts">Shortcuts</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#development--testing">Development</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

---

## Overview

Managing Docker through repeated `docker ps`, `docker logs`, `docker inspect`,
and `docker compose` commands gets tedious quickly. **ConTUI** brings full
container, image, volume, network, Compose stack, and system management into a
single keyboard-first terminal dashboard built with
[Textual](https://textual.textualize.io/) — no browser, daemon, or web UI
required.

```bash
git clone https://github.com/Ketan-Chaudhary/contui.git
cd contui && pip install -e . && contui
```

---

## Features

| Area | Capabilities |
| :--- | :--- |
| **Containers (`1`)** | Create, start, stop, restart, pause/unpause, rename, force-remove (with confirmation), JSON inspect, detail side panel, and live CPU/RAM/Net/Disk/PID stats |
| **Log Viewer** | Real-time `tail -f` streaming for containers and Compose stacks, live case-insensitive filter (`/`), match counter, auto-scroll (`a`), timestamps (`t`), line wrap (`w`), clear (`c`), and `.log` export (`s`) |
| **Terminal Attach** | Interactive `docker exec -it` shell picker (auto-detect / `bash` / `sh` / `zsh` / `ash` / custom command), optional `-u user/uid`, and pre-flight validation before suspending the TUI |
| **Images (`2`)** | Pull (including private registries with ports), tag/rename, delete, inspect JSON, filter (`All` / `Dangling` / `Unused`), prune dangling images, build via built-in Dockerfile editor, and inspect layers with size proportion bars |
| **Volumes (`3`) & Networks (`4`)** | Create, inspect, and remove volumes and networks, with deletion protection for built-in system networks (`bridge`, `host`, `none`) |
| **Compose Stacks (`5`)** | Auto-discovery via Compose project labels or local compose files (`docker-compose.yml`, `docker-compose.yaml`, `compose.yml`, `compose.yaml`); `up`, `down`, `start`, `stop`, `restart`, `pull`, combined log streaming, and file editor |
| **System & Cleanup (`6`)** | Docker Engine attributes, disk usage breakdown (images, containers, volumes, build cache), granular pruning, and full system prune |
| **Themes & UX** | 9 curated themes with real-time live preview and persistent settings (`Cyber Slate`, `Tokyo Night`, `Dracula`, `Nord`, `Catppuccin Mocha`, `Monokai Pro`, `Gruvbox Dark`, `Synthwave '84`, `Solarized Dark`), universal `/` table filtering, and command palette (`Ctrl+P`) |

---

## Prerequisites

| Requirement | Version / Notes |
| :--- | :--- |
| **Python** | `>= 3.10` (only needed when installing from source) |
| **Docker Engine** | Running locally or via Docker Desktop |
| **Docker Compose** | Optional — `docker compose` plugin or `docker-compose` binary for the Compose tab |
| **OS** | Linux, macOS, or Windows |

---

## Installation

### From Source

```bash
git clone https://github.com/Ketan-Chaudhary/contui.git
cd contui

python -m venv .venv
source .venv/bin/activate    # Windows (PowerShell): .venv\Scripts\Activate.ps1

pip install -e .
contui
```

To install optional Textual tree-sitter syntax highlighting extras:

```bash
pip install -e ".[syntax]"
```

### Standalone Binaries

Pre-built executables requiring **no Python installation** are published on the
[GitHub Releases](https://github.com/Ketan-Chaudhary/contui/releases) page
alongside `SHA256SUMS.txt`.

| Platform | Command |
| :--- | :--- |
| **Linux (x86_64)** | `tar -xzvf contui-linux-x86_64-<version>.tar.gz && ./contui` |
| **macOS (arm64)** | `tar -xzvf contui-macos-arm64-<version>.tar.gz && ./contui` |
| **Windows (amd64)** | Expand `contui-windows-amd64-<version>.zip`, then run `.\contui.exe` in PowerShell |

Verify your download checksum (Linux/macOS):

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Usage

1. Start Docker Engine (e.g., `sudo systemctl start docker` on Linux or launch Docker Desktop).
2. Run `contui` from your terminal.
3. Jump between views with keys `1`–`6`, press `/` to filter any table, and press `?` or `F1` to open the built-in shortcut reference.

### Configuration

ConTUI stores theme preferences locally at:

```text
~/.config/contui/config.json
```

Press `t` (or choose **Theme Settings** from the `q` exit dialog or `Ctrl+P`
command palette) to preview themes live with `↑`/`↓` and save with `Enter`.
Press `Esc` to revert without saving.

> Do not store credentials or secrets in `config.json`.

---

## Keyboard Shortcuts

### Global

| Key | Action |
| :---: | :--- |
| `1` – `6` | Switch tabs (`Containers` / `Images` / `Volumes` / `Networks` / `Compose` / `System`) |
| `t` / `T` | Open color templates & theme settings |
| `r` / `F5` | Refresh current tab |
| `/` | Open live search & filter bar |
| `?` / `F1` | Open keyboard shortcuts help |
| `Ctrl+P` | Open command palette (`Quit` exits immediately) |
| `q` / `Ctrl+C` | Open exit dialog (`Quit` / `Theme Settings` / `Esc`) |
| `Esc` | Close active dialog, filter bar, or side panel |
| `↑` `↓` / `j` `k` | Navigate table rows |

### Containers (`1`)

| Key | Action |
| :---: | :--- |
| `c` | Create container (wizard with port conflict pre-flight check) |
| `s` | Start container |
| `S` | Stop container |
| `R` | Restart container |
| `p` | Pause / Unpause container |
| `n` | Rename container |
| `d` | Force-delete container (with confirmation) |
| `l` | Open live log viewer |
| `a` | Toggle live stats panel |
| `i` | Inspect container (JSON) |
| `t` | Attach interactive terminal (shell picker) |
| `Enter` | Toggle detail side panel |

### Images (`2`)

| Key | Action |
| :---: | :--- |
| `p` | Pull image (`repo`, `repo:tag`, or `registry:port/repo:tag`) |
| `t` | Tag / rename image |
| `c` | Create container from selected image |
| `e` | Open Dockerfile editor & builder |
| `l` / `h` | Open visual image layer inspector (`o` toggle order, `c` copy command) |
| `u` | Cycle filter (`All` → `Dangling` → `Unused`) |
| `P` | Prune dangling images (with confirmation) |
| `i` | Inspect image (JSON) |
| `d` | Delete image (with confirmation) |

### Volumes (`3`) & Networks (`4`)

| Key | Action |
| :---: | :--- |
| `c` | Create volume / network |
| `i` | Inspect details (JSON) |
| `d` | Delete (built-in networks `bridge`, `host`, `none` are protected) |

### Compose Stacks (`5`)

| Key | Action |
| :---: | :--- |
| `u` | `docker compose up -d` |
| `d` | `docker compose down` (with confirmation) |
| `s` / `S` | Start / Stop stack containers |
| `R` | Restart stack containers |
| `p` | Pull stack images |
| `l` | Open combined stack log viewer |
| `e` | Edit compose file |
| `Enter` | Toggle stack services side panel |

### System & Cleanup (`6`)

| Key | Action |
| :---: | :--- |
| `c` | Prune stopped containers |
| `i` | Prune dangling images |
| `v` | Prune unused volumes |
| `n` | Prune unused networks |
| `x` | Full system prune |
| `←` `→` `↑` `↓` | Traverse cleanup buttons (`Enter` runs selected action) |

### Log Viewer (`l`)

| Key | Action |
| :---: | :--- |
| `f` | Toggle live follow (`tail -f`) |
| `a` | Toggle auto-scroll |
| `/` | Open case-insensitive live filter bar |
| `t` | Toggle timestamps |
| `w` | Toggle line wrapping |
| `c` | Clear log buffer |
| `s` | Export buffered logs to a local `.log` file |
| `Esc` / `q` | Dismiss filter bar or close viewer |

---

## Architecture

```text
contui/
├── pyproject.toml                   # Package metadata (v1.0.0), deps, entry point, pytest & ruff config
├── LICENSE                          # MIT License
├── README.md                        # Project documentation
├── SECURITY.md                      # Threat model, controls & hardening backlog
├── CODE_QUALITY.md                  # Quality standards, metrics & tech-debt log
│
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                   # Lint → OS/Python test matrix → build verification
│   │   └── release.yml              # Verify gate → binaries + wheel → SHA256SUMS → release
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml
│
├── .agents/skills/                  # Agent workflow skills (contui, commit-message, pull-request, code-review, release)
│
├── contui/                          # Core package
│   ├── __init__.py                  # __version__ ("1.0.0"), __app_name__ ("ConTUI")
│   ├── app.py                       # ConTUIApp, routing, global bindings, PyInstaller CSS_PATH
│   ├── docker_client.py             # Singleton async Docker SDK & Compose CLI wrapper
│   ├── themes.py                    # 9 themes, live preview, config persistence
│   ├── styles.tcss                  # Variable-driven TCSS stylesheet
│   ├── screens/                     # containers, images, volumes, networks, compose, system
│   ├── widgets/                     # container_detail, log_viewer, pull_progress (unused), search_bar, stats_display
│   └── modals/                      # confirm_dialog, container_create, dockerfile_editor, exit_dialog,
│                                    # help_dialog, image_layers, input_dialog, inspect_dialog, shell_picker, theme_dialog
│
└── tests/                           # 8 pytest modules (62 tests, asyncio_mode = "auto")
    ├── test_app.py
    ├── test_container_create.py
    ├── test_docker_client.py
    ├── test_forms_validation.py
    ├── test_image_layers.py
    ├── test_input_dialog.py
    ├── test_log_viewer.py
    └── test_shell_picker.py
```

### Key Patterns
- **Non-blocking concurrency**: `DockerClient` dispatches synchronous `docker-py` calls through `loop.run_in_executor` (`_run_sync`) and wraps errors in `DockerClientError`; tabs use Textual `@work(exclusive=True)` workers.
- **Flicker-free updates & safe selection**: Tables update inside `app.batch_update()` with `update_cell` diffing, and resolve selected resources by `RowKey` rather than raw row index.
- **Pre-flight validation**: Forms validate syntax client-side with `-invalid` styling and probe both running Docker containers and local host sockets before creating containers.
- **Dynamic theming**: `contui/styles.tcss` uses Textual theme tokens (`$background`, `$surface`, `$primary`, etc.) with live preview and revert on cancel.

### Tech Stack

| Layer | Technology |
| :--- | :--- |
| **TUI Framework** | [Textual](https://textual.textualize.io/) `>= 1.0.0` |
| **Docker SDK** | [docker-py](https://docker-py.readthedocs.io/) `>= 7.0.0` |
| **Rich Rendering** | [Rich](https://rich.readthedocs.io/) `>= 13.0.0` |
| **Linting** | [Ruff](https://docs.astral.sh/ruff/) |
| **Testing** | [pytest](https://docs.pytest.org/) + [pytest-asyncio](https://pytest-asyncio.readthedocs.io/) |
| **Packaging** | `setuptools>=77.0` + [PyInstaller](https://pyinstaller.org/) |
| **CI/CD** | GitHub Actions |

---

## Development & Testing

### Setup

```bash
pip install -e ".[dev]"
```

### Lint & Test

```bash
# Lint check (matches CI)
ruff check .

# Full test suite (headless; no Docker daemon required)
python -m pytest

# Run a single test module
python -m pytest tests/test_forms_validation.py -v
```

### Local Builds

```bash
# Source distribution and wheel
python -m build

# Standalone binary (Linux / macOS)
pyinstaller --onefile --name contui --collect-all textual \
  --add-data "contui/styles.tcss:contui" contui/app.py

# Standalone binary (Windows PowerShell)
pyinstaller --onefile --name contui --collect-all textual `
  --add-data "contui/styles.tcss;contui" contui/app.py
```

---

## CI/CD & Releases

| Workflow | Trigger | Pipeline |
| :--- | :--- | :--- |
| **CI** (`.github/workflows/ci.yml`) | Push / PR to `main` | `ruff check .` → `pytest` (Ubuntu, Windows, macOS × Python `3.10`–`3.13`) → PyInstaller & `python -m build` check |
| **Release** (`.github/workflows/release.yml`) | Tag push `v*` | `verify` (lint, tests, tag matches `contui.__version__`) → native binaries (`linux-x86_64`, `windows-amd64`, `macos-arm64`) + sdist/wheel → `SHA256SUMS.txt` → GitHub Release |

Both workflows run with top-level `permissions: contents: read`; only the
`publish-release` job grants `contents: write`.

---

## Documentation & Security

- **[`SECURITY.md`](SECURITY.md)** — Vulnerability reporting, threat model, existing safeguards, and hardening backlog.
- **[`CODE_QUALITY.md`](CODE_QUALITY.md)** — Quality baseline, coding/testing standards, and tracked technical debt.
- **[`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md)** — Pull request checklist.
- **`.agents/skills/`** — Development and workflow runbooks (`contui`, `commit-message`, `pull-request`, `code-review`, `release`).

> **Security note**: Access to the Docker socket grants root-equivalent control
> on the host. Prefer rootless Docker where possible and avoid enabling
> `Privileged Mode` unless strictly required.

---

## Contributing

Contributions are welcome. Before opening a PR, read [`CODE_QUALITY.md`](CODE_QUALITY.md) and [`SECURITY.md`](SECURITY.md).

1. Fork the repository and create a branch (`feat/<topic>`, `fix/<topic>`, `docs/<topic>`).
2. Install dev dependencies: `pip install -e ".[dev]"`.
3. Make focused changes and verify:
   ```bash
   ruff check . && python -m pytest
   ```
4. Commit using [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat(forms): ...`, `fix: ...`).
5. Push your branch and open a Pull Request using the repository template.

### Issue Templates
- [Bug Report](https://github.com/Ketan-Chaudhary/contui/issues/new?template=bug_report.md)
- [Feature Request](https://github.com/Ketan-Chaudhary/contui/issues/new?template=feature_request.md)

---

## Roadmap

- [x] Curated themes & color template settings (9 themes with live preview)
- [x] Mouse interaction support
- [ ] Remote Docker host connection support
- [ ] Container file browser & file transfer
- [ ] Image vulnerability scanning integration
- [ ] Plugin / extension system

Have an idea? [Open a feature request](https://github.com/Ketan-Chaudhary/contui/issues/new?template=feature_request.md).

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

Copyright © 2026 **ConTUI**
