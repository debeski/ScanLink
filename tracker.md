# ScanLink tracker

This file is public. It holds product facts only: no names of people, projects, customers or
servers, no logins, no paths of a computer, nothing about who runs what. Keep it under 100 lines.

## Part 1: Project-specific
### Current Snapshot
- **0.8.1 stable** (2026-11-28) pairs with DjangoLux 1.17.0 or later: finished scans are posted to linked websites only, and only over public HTTPS. **0.8.0** (2026-11-16) needs DjangoLux 1.16.0 or later: no website can scan until the operator allows it once. Older releases: `CHANGELOG.md`.
- Windows tray app over TWAIN (`pytwain`). Each scan runs in a child process: `main.py --scan-worker-dir` and `scan_runtime.py`.
- Startup serves HTTP on port 5000 at once and prepares trusted localhost HTTPS on port 5443 in the background. A failed setup offers Retry in a window and in the tray menu.
- `certificates.py`: a localhost-only server identity for each Windows user, an encrypted key, hourly checks, renewal 30 days before expiry.

### Adopted Standards & Rules
- One piece of work per release-line branch. `VERSION` is the version source. Published versions never change; a fix gets a new version. A beta comes before every stable.
- App data, settings and logs live under `%LOCALAPPDATA%\ScanLink`. `https/active.json` points to the identity in use, `https/<id>/` holds each one, replaced ones move to `.xclude/https/<id>/`.
- The certificate covers only `localhost`, `127.0.0.1` and `::1` and cannot sign others. No shared or downloaded authority, no machine-wide trust. Existing mkcert files are left alone.
- HTTP stays supported. The browser's local-network permission, CSP, an organization's trust rules and a site without HTTPS are separate limits.
- The approval window and the rest of the interface are in English only.
- The build must match the TWAIN driver: a 32-bit driver needs the x86 build.

### Known Bugs & Unsolved Issues
- Not verified on physical scanner hardware: driver behaviour, picture quality, the defaults (feeder, front side, 200 DPI, color, paper protection off).
- Browser permissions and an organization's trust rules were not tried on a managed Windows computer. Where trust is refused, setup is reported as failed and tried again with the same identity, without opening the window again and again.
- Scanning only the back side and dropping blank pages are not supported.
- There is no way for a website to cancel a running scan.

### Active & Pending Tasks
- [ ] Accept the installed app with a physical scanner and a real Windows browser.
- [ ] Give the operator a way to update ScanLink from the site that offers its installer.
- [ ] Show details of what the TWAIN driver supports in the diagnostics.
- [ ] The `Build` workflow (code analysis) is disabled: it needs a self-hosted runner and the repository variable `SONAR_PROJECT_KEY`.

### Validation & Docs Log
- 2026-12-27, neutral wording: unit tests on macOS, 130 run, 1 for Windows only skipped. Installers not built.
- 2026-11-28, 0.8.1: GitHub's Windows gates for x64 and x86 (unit tests, build, installed-app test with verified HTTPS).
- Docs last edited 2026-12-27: `architecture.md` without test evidence of past releases.

## Part 2: Global & Handoff
### Global Helpers & Rules
- Unit tests: `python -m unittest discover -s tests -t . -v`. Installer test: `tests/windows_install_smoke.ps1` on Windows.
- Never delete workspace files; move them under `.xclude/` with their relative path.
### Agent Handoff
- A change to the protocol goes with its DjangoLux client in the same cycle: see `AGENTS.md`, "Keep in step with DjangoLux".
- Test evidence belongs in `.xclude/validation/`, not in the docs or here.
