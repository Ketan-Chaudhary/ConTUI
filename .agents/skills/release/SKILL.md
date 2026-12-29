---
name: release
description: >-
  Prepares and publishes a SemVer release of ConTUI, including version bumps,
  release PR creation, verification, and v* tag push to trigger GitHub Releases.
  Use when the user asks to bump the version, cut a release, or prepare a
  release tag.
---

# Release Workflow (ConTUI)

Releases are published by `.github/workflows/release.yml` when a `v*` tag is
pushed. The workflow runs lint/tests and verifies the tag matches
`contui.__version__`, builds native PyInstaller binaries (Linux x86_64, Windows
amd64, macOS arm64) and Python sdist/wheel packages, generates `SHA256SUMS.txt`,
and publishes the GitHub Release with generated release notes.

## 1. Confirm Base State & Version

```bash
git fetch origin --tags && git status -s && git tag --sort=-v:refname | head -n 5 && git log "$(git describe --tags --abbrev=0)"..HEAD --oneline
```

- Determine the next Semantic Version (`MAJOR.MINOR.PATCH`) from commits since the last tag:
  - Breaking change → bump `MAJOR`
  - `feat` commits → bump `MINOR`
  - `fix` / `perf` / `chore` / `security` only → bump `PATCH`
- Confirm the target version with the user before tagging or pushing.

## 2. Create Release Branch

```bash
git checkout -b "release/v<X.Y.Z>" origin/main
```

## 3. Update Version

Update **both** version locations (keep them strictly identical):
1. `pyproject.toml` → `version = "<X.Y.Z>"`
2. `contui/__init__.py` → `__version__ = "<X.Y.Z>"`

## 4. Verify Release Quality

```bash
ruff check . && pytest && python -m build
```

## 5. Commit, Open Release PR, and Merge

```bash
git add pyproject.toml contui/__init__.py
git commit -m "chore: bump version to v<X.Y.Z>"
```

- Use [`.agents/skills/pull-request/SKILL.md`](../pull-request/SKILL.md) to push `release/v<X.Y.Z>` and open a PR into `main`.
- Wait for `.github/workflows/ci.yml` to pass across Linux, macOS, and Windows, then merge the PR.

## 6. Tag & Trigger Release (After Merge & User Confirmation)

```bash
git checkout main && git pull origin main
git tag -a "v<X.Y.Z>" -m "Release v<X.Y.Z>"
git push origin "v<X.Y.Z>"
```

Never force-push or move an already published release tag. Monitor `.github/workflows/release.yml` until all binaries, wheel/sdist, `SHA256SUMS.txt`, and release notes are published.
