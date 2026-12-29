# Security Policy

## Supported Versions

Security fixes are applied only to the latest minor/patch release on `main`.

| Version | Supported |
| :--- | :--- |
| `1.0.0` (latest) | Yes |
| `< 1.0.0` | No (upgrade to `1.0.0`) |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues,
pull requests, or discussions.

1. Use **GitHub Private Vulnerability Reporting** on
   `https://github.com/Ketan-Chaudhary/contui/security/advisories/new`
   (Security tab → *Report a vulnerability*).
2. Include in your report:
   - Affected version / commit SHA and OS / Python version.
   - Component or file path involved.
   - Clear reproduction steps or a minimal proof of concept.
   - Potential impact (e.g., command execution, arbitrary file write, UI spoofing, supply chain).
3. You should receive an acknowledgment and initial triage update once the
   maintainer reviews the report. Coordinated disclosure timelines will be
   agreed upon before publishing any fix or advisory.

## Trust Boundary & Threat Model

ConTUI is a **local terminal client** that operates with the full privileges
of the user running it and communicates directly with the configured Docker
Engine daemon and local filesystem.

### Key Assets & Attack Surfaces

| Attack Surface | Location | Risk Profile |
| :--- | :--- | :--- |
| **Docker Engine API / socket** | `contui/docker_client.py` | Access to the Docker socket (e.g., `/var/run/docker.sock`) is effectively root-equivalent on the host. Any container creation, mount, or privileged flag carries host impact. |
| **Interactive shell attach & probes** | `contui/screens/containers.py`, `contui/modals/shell_picker.py` | Invokes local `docker exec` subprocesses with user-supplied shell commands and `-u` user/UID values. |
| **Docker Compose CLI execution** | `contui/docker_client.py`, `contui/screens/compose.py` | Spawns `docker compose` / `docker-compose` with project name, config file path, and working directory derived from container labels or CWD discovery. |
| **Dockerfile & Compose editor** | `contui/modals/dockerfile_editor.py` | Reads and writes arbitrary user-selected file paths and creates parent directories before triggering `docker build`. |
| **Log viewer & export** | `contui/widgets/log_viewer.py` | Streams untrusted container stdout/stderr and writes buffered logs to a local `.log` file in the current working directory. |
| **Container creation wizard** | `contui/modals/container_create.py` | Exposes host port bindings, host bind mounts, environment variables, and a **Privileged Mode** toggle. |
| **Theme configuration** | `contui/themes.py` | Reads and writes JSON preferences at `~/.config/contui/config.json`. |
| **Rich/Textual rendering** | `contui/screens/*.py`, `contui/widgets/*.py`, `contui/modals/*.py` | Displays Docker-controlled metadata (container names, images, env vars, mount paths, labels, commands). |
| **CI/CD & binary distribution** | `.github/workflows/ci.yml`, `.github/workflows/release.yml` | Builds and publishes standalone PyInstaller binaries and Python wheels via GitHub Actions. |

### Out of Scope
- Misconfigured or exposed remote Docker TCP sockets (`DOCKER_HOST`) without TLS client authentication on the user's host.
- Arbitrary code execution that already assumes local shell access as the same OS user.
- Vulnerabilities inside third-party container images pulled or built by the user.

## Security Controls Already in Place

1. **No `shell=True` subprocess calls**: All `subprocess.run()` and
   `asyncio.create_subprocess_exec()` invocations pass explicit argument lists
   (`containers.py`, `docker_client.py`).
2. **Shell probe quoting & validation**:
   - `ContainersTab._validate_and_attach` quotes custom executable names with
     `shlex.quote()` before invoking `sh -c "command -v ..."`.
   - `ShellPickerDialog` parses custom commands with `shlex.split()` and
     restricts `-u` values with `^[a-zA-Z0-9_.\-]+(?::[a-zA-Z0-9_.\-]+)?$`.
   - Pre-flight probes check that the container is still running, the requested
     user exists, and the custom executable is present before suspending the UI.
3. **Destructive action guardrails**: Deletions, prunes, and `compose down`
   require confirmation through `ConfirmDialog(..., danger=True)`. System
   networks (`bridge`, `host`, `none`) cannot be deleted from the UI.
4. **Input & port pre-flight validation**: `ContainerCreateDialog` validates
   image presence, port ranges (1–65535) and protocols (`tcp`/`udp`/`sctp`),
   duplicate/bound host ports (`check_port_conflicts`), volume specs/modes,
   non-empty env var keys, memory formats, and positive integer CPU counts.
   Image tagging rejects whitespace and colons in tags.
5. **Safe log body rendering**: `LogViewerScreen` configures
   `RichLog(markup=False)` and converts ANSI via `Text.from_ansi()`, preventing
   container log lines from being interpreted as Rich markup tags.
6. **Least-privilege CI/CD & release integrity**:
   - `ci.yml` and `release.yml` default to `permissions: contents: read`; only
     `publish-release` grants `contents: write`.
   - `release.yml` gates binary/package builds on lint, pytest, and tag-to-version
     verification, and publishes `SHA256SUMS.txt` alongside all release assets.
7. **Dependency hygiene**: `.github/dependabot.yml` checks both `pip` and
   `github-actions` monthly.

## Known Hardening Opportunities

The following items are tracked as prioritized security improvements:

| Priority | Area | Finding | Recommended Fix |
| :--- | :--- | :--- | :--- |
| **High** | Rich markup injection (`contui/screens/*.py`, `contui/widgets/container_detail.py`, `contui/widgets/log_viewer.py` header) | Docker-controlled values (container names, env vars, image tags, mount paths, compose labels, filter query) are interpolated directly into Rich markup strings without `rich.markup.escape()`. Malformed or crafted `[...]` text can trigger `MarkupError` or spoof UI text. | Escape untrusted values with `rich.markup.escape()` or construct `rich.text.Text` objects. |
| **Medium** | Action commit SHA pinning (`.github/workflows/ci.yml`, `.github/workflows/release.yml`) | Workflows use mutable major version tags (`@v4`, `@v5`, `@v7`, `@v8`, `@v2`) rather than pinned commit SHAs, and releases are not yet signed with Sigstore/SLSA provenance. | Pin Actions to full commit SHAs and consider adding artifact attestation. |
| **Medium** | Compose action & label trust (`contui/docker_client.py`, `contui/screens/compose.py`) | `run_compose_action()` passes arbitrary `action` values through an `else: cmd.append(action)` fallback. Compose `config_file` / `working_dir` come from container labels or CWD auto-discovery. | Allowlist valid actions (`up`, `down`, `start`, `stop`, `restart`, `pull`) and show the resolved `config_file` / `working_dir` in the `compose down` confirmation dialog. |
| **Medium** | Local file writes (`contui/modals/dockerfile_editor.py`, `contui/widgets/log_viewer.py`) | `DockerfileEditorDialog` saves/builds any entered path without overwrite confirmation and creates parent directories. `LogViewerScreen.action_save_log()` writes to `os.getcwd()` and its regex `[^\w\-_\.]` permits consecutive dots (`..`). | Warn before overwriting unrelated files, collapse `..` / strip leading dots in exported log names, and allow choosing an export directory. |
| **Medium** | Dependency & static security scanning (`pyproject.toml`, `.github/workflows/ci.yml`) | No lockfile is committed (lower-bound `>=` specs only), and CI does not run `pip-audit` or `bandit`. | Add `pip-audit` and `bandit` jobs (or Ruff `S` rules) to `ci.yml` and consider lockfiles for reproducible builds. |
| **Low** | Container privilege UX (`contui/modals/container_create.py`) | `Privileged Mode` and host bind-mount inputs show no warning explaining host-escape implications. | Display a warning hint when `Privileged Mode` is checked or when `/` or `/var/run/docker.sock` is mounted. |
| **Low** | Config file & secrets hygiene (`contui/themes.py`) | `CONFIG_DIR` is hardcoded to `~/.config/contui` with default permissions and ignores `XDG_CONFIG_HOME` / `%APPDATA%`. | Respect platform config directories, keep storing only non-sensitive UI preferences, and set `0o600` if sensitive settings are ever added. |
| **Low** | Secret exposure in `ContainerDetail` (`contui/widgets/container_detail.py`) | Displays up to 20 raw container environment variables in plain text. | Mask values for common secret-like keys (`*SECRET*`, `*TOKEN*`, `*PASSWORD*`, `*KEY*`) by default with a reveal toggle. |

## Safe Usage Guidance

- **Protect the Docker socket**: Prefer **rootless Docker** where possible, and only add trusted local users to the `docker` group.
- **Avoid privileged containers**: Only enable `Privileged Mode` or bind-mount `/var/run/docker.sock` when strictly required.
- **Inspect before executing**: Review unfamiliar `Dockerfile` and `docker-compose.yml` files before saving, building, or running `compose up`.
- **Do not store secrets in ConTUI config**: `~/.config/contui/config.json` is intended solely for UI theme preferences.
- **Verify binaries**: Download standalone releases only from official GitHub Releases of `Ketan-Chaudhary/contui` and verify against `SHA256SUMS.txt`.
- **Review exported logs**: Exported `.log` files may contain sensitive application output; store or delete them accordingly.

## Contributor Security Guidelines

When submitting changes, verify that:
- Subprocess commands always pass argument lists without `shell=True`; shell fragments use `shlex.quote()`.
- All user- or Docker-supplied text placed inside Rich markup strings is escaped with `rich.markup.escape()`.
- Destructive operations require `ConfirmDialog(..., danger=True)` and respect built-in network protections.
- No secrets, tokens, or personal environment files are logged or committed.
- New dependencies and GitHub Actions are justified, minimal, and kept updated via Dependabot.
