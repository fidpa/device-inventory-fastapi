# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.5] - 2026-08-28: Two mode fixes no longer read as restorations

### Fixed
- **The v1.1.2 and v1.1.4 entries say what their fix enables, not what it restores.** Both
  headings and both bold lines used the word "again", which implies the executable bit had
  been present earlier and was lost. `setup/setup.sh` and `sysinfo/mac/RUN.command` were
  mode `100644` from the initial commit onwards, so neither direct call nor double-click
  ever worked before the release that fixed it. The word is gone from all four places

## [1.1.4] - 2026-08-28: The macOS double-click launcher works

v1.1.2 gave the executable bit to the three files that are documented for direct invocation.
Three more carry a shebang and were left at mode `100644`, among them the macOS launcher
whose entire purpose is being double-clicked. Checking every file in the tree against its
mode found these three and no others.

### Fixed
- **Double-clicking `RUN.command` starts the macOS collector.**
  `sysinfo/mac/RUN.command` is documented as the double-click launcher for end users
  (`sysinfo/mac/README.md`, "subsequent double-clicks work directly"), but shipped with mode
  `100644`. Finder does not launch a `.command` file that is not executable, so the
  documented right-click workaround for the Gatekeeper warning had nothing to fall back on.
  The file is `100755` now
- **`sysinfo/mac/collect-sysinfo.py` and `sysinfo/linux/collect-sysinfo.py` can be invoked
  directly.** Both carry `#!/usr/bin/env python3` and were mode `100644`, so calling them
  as `./collect-sysinfo.py` failed with "Permission denied". The call the documentation
  actually shows (`python3 collect-sysinfo.py`) was never affected. Both are `100755` now

## [1.1.3] - 2026-08-28: Release notes match the tags they are published under

Every release here was published by hand, and the titles said nothing the release list did
not already show: all four were the bare tag name. The bodies were assembled from the
changelog section with the line breaks dissolved, a `## What's Changed` heading in front and
a compare link appended, so no published body matched the section it came from. This release
makes the changelog the single source for both, and hands the assembly to CI.

Reviewing the older sections against the tags they describe turned up three statements the
code does not support. They are corrected below; every measured value, path and function
name is unchanged.

### Added
- **Tagging a version now publishes its release.** `.github/workflows/release.yml` cuts the
  section for the pushed tag out of `CHANGELOG.md`, uses it as the release body verbatim,
  and takes the title from the headline in the section heading. Where a heading carries no
  headline, the workflow logs a warning and falls back to the bare tag name instead of
  failing the run.

### Changed
- **Release titles name what a version changes.** The four published titles now read
  `vX.Y.Z: <headline>`; the headline is the one in the corresponding section heading, so
  title and body cannot drift apart.
- **Release bodies are the changelog section, unchanged.** The published bodies no longer
  carry a `## What's Changed` heading, rewrapped bullet points or an appended compare link.
- **The v1.1.0 release page links to a comparison that resolves.** The `v1.0.0` tag points
  at a commit that is not reachable from `main`, so `compare/v1.0.0...v1.1.0` showed
  "entirely different commit histories" rather than the changes. The link now names the
  commit on `main` that carries the same tree. The tag itself is untouched.
- **Every entry now opens with what changed for the operator**, with the cause in the
  paragraph below it, and entries about a code change name a file, function or
  configuration variable. The feature list of the initial release keeps its overview form.
- Section headings use a plain hyphen and carry a headline
  (`## [X.Y.Z] - YYYY-MM-DD: <headline>`). The file is plain ASCII.

### Fixed
- **The v1.0.0 entry named tests that do not exist.** It listed the suite as covering
  "auth, routes, PDF export". `tests/` holds `test_auth.py`, `test_health.py` and
  `test_security_headers.py`; there is no test touching the CRUD routes or `fpdf2`. The
  entry now names the three areas that are actually covered.
- **The v1.0.0 entry promised both export formats for every section.** Of the five sections
  (devices, printers, services, CTR, VPN) only devices and services offer PDF and CSV;
  `/export/printers/csv` has no PDF counterpart, `/export/ctr/pdf` no CSV one, and VPN has
  neither. The entry now says which section exports what.

## [1.1.2] - 2026-08-12: Three scripts can be invoked directly

### Fixed
- **`setup.sh` and the two import scripts run without a `bash` or `python3` prefix.**
  `setup/setup.sh`, `scripts/import_printers.py` and `scripts/import_sysinfo.py` carry a
  shebang and are documented for direct invocation (`./setup/setup.sh`, or from a cron
  entry), but were committed with mode `100644`. Without the executable bit a direct call
  failed with "Permission denied". All three are `100755` now; no content changed

## [1.1.1] - 2026-08-08: The API reports the version you installed

### Fixed
- **`/openapi.json` reports the released version instead of `0.1.0`.** The app was created
  without a `version=` argument, so FastAPI supplied its own default: every authenticated
  client reading `/openapi.json` saw `0.1.0` while the published tags said `1.0.0` and
  `1.1.0`. `_project_version()` in `src/app.py` reads the number from `pyproject.toml`,
  which remains the single source of truth, so there is no second copy to keep in sync.
  Where `pyproject.toml` is missing or unreadable the function returns `0.0.0` rather than
  stopping the app from starting. `/health` was never affected; it returns a plain `OK`

## [1.1.0] - 2026-07-04: Imports stop freezing the app and locking everyone out

### Fixed
- **The whole application stopped answering for the length of an import.** `/api/import`
  and `/api/import/printers` called `subprocess.run()` directly on the event loop, so every
  other request waited until the import finished or reached the 120 s timeout configured on
  that call. Both endpoints now dispatch the subprocess through `asyncio.to_thread()`
- **Five failed logins from anyone locked out every user behind the reverse proxy.** With
  nginx in front, `request.client.host` is always `127.0.0.1`, so the in-memory limiter
  (`_RL_MAX = 5` over `_RL_WINDOW = 60`) counted all clients into one bucket and the audit
  log recorded the proxy instead of the caller. `_client_ip()` reads `X-Real-IP`, which
  nginx overwrites and a client therefore cannot forge, and falls back to
  `request.client.host` where the header is absent
- **One-time costs no longer inflate the annual total in the services PDF.**
  `_build_services_pdf()` resolved the interval through `MULTIPLIERS.get(ivl, 1)`, so
  `once` and any unrecognised interval were billed as a yearly charge. Only `monthly`,
  `quarterly`, `semi-annual` and `yearly` count towards the total now; every other interval
  is listed without an annual figure
- **Import log entries show the time the import actually ran.** `import_sysinfo.py` and
  `import_printers.py` stored `datetime.now(timezone.utc)` without an offset while the UI
  rendered the value as local time, putting every entry 1 to 2 hours off in Central
  European time. Both scripts write `datetime.now().astimezone().isoformat()` now

### Changed
- **Concurrent writes wait briefly instead of failing outright.** The import timer and the
  web app write to the same SQLite file. `PRAGMA busy_timeout = 5000` in `get_db()` of
  `src/app.py` and of both import scripts makes a blocked writer wait up to 5 seconds
  instead of raising "database is locked" on the first collision

## [1.0.0] - 2026-05-10: Agentless device inventory for 50 to 200 devices

### Added
- Initial public release
- **The inventory runs as one FastAPI application with no service dependencies.**
  `src/app.py` holds the whole application in a single file (~2k LOC) on top of SQLite
- **End users report their hardware without installing anything.** Cross-platform sysinfo
  collectors:
  - Windows (PowerShell + CIM queries, no admin rights needed)
  - macOS (Python + `system_profiler`, optional signed `.app` bundle)
  - Linux (Python + `lshw` / `dmidecode`)
  - Windows Terminal Server printer collector (CIM + SNMP)
- **Collected data reaches the server over an existing WebDAV share**, so no agent, daemon
  or inbound firewall rule is required. Works with Nextcloud, ownCloud and Seafile
- **Networked printers appear in the inventory on their own**, discovered over SNMP
  together with their toner levels
- Container / VM (CTR) inventory: physical hosts and the guests running on them
- IT services tracker (contracts, providers, costs, notice periods)
- **Sections export to PDF or CSV** for audits and budget rounds: devices and services in
  both formats, printers as CSV, CTR as PDF
- Authentication: bcrypt password hashing + HMAC-signed session cookies
- In-memory login rate limiting (5 attempts / 60 seconds per IP)
- Security headers middleware: CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- systemd service + timer units for the FastAPI app and import jobs
- nginx reverse-proxy example configuration
- pytest test suite covering authentication, `/health` and the security headers
- Ruff linting + GitHub Actions CI (lint + tests)
- DIATAXIS-organized documentation (tutorial / how-to / reference / explanation)

### Architecture
- SQLite backend with WAL mode and foreign-key enforcement
- Jinja2 templates + vanilla JavaScript (no frontend build step)
- WebDAV import via `requests` + ElementTree XML parsing
- PDF generation via `fpdf2`
