# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.8] - 2026-12-28: Six dependencies with lower-rated vulnerabilities raised

### Changed
- **A fresh install gets fixed releases of six more dependencies.** `requirements.txt`
  moves `jinja2` from 3.1.5 to 3.1.6, `python-dotenv` from 1.0.1 to 1.2.2, `requests`
  from 2.32.3 to 2.33.0, `python-multipart` from 0.0.30 to 0.0.31 and `fpdf2` from 2.8.7
  to 2.8.8, and sets the lower bound `idna>=3.15`. Existing installations pick this up
  with `pip install -r requirements.txt` and a restart of the service. Pillow stays open
  on Python 3.10, as described under 1.1.7

### Fixed
- **The 1.1.7 entry claimed more than that release did.** It said a fresh install no
  longer pulls in libraries with known vulnerabilities. It closed those rated CVSS 7.0
  or higher except Pillow on Python 3.10, and left lower-rated ones open
- **The README badge names the FastAPI version that is actually installed**, 0.133
  instead of 0.115

## [1.1.7] - 2026-12-19: Patched dependencies and PDF exports without deprecated calls

### Changed
- **A fresh install no longer pulls in libraries with known vulnerabilities.**
  `requirements.txt` moves `fastapi` from 0.115.5 to 0.133.0, `jinja2` from 3.1.4 to
  3.1.5 (CVSS 8.8) and `python-multipart` from 0.0.20 to 0.0.30 (CVSS 8.6). Four
  transitive packages get lower bounds, so pip can no longer resolve them to an
  affected release: `starlette>=1.3.1` (7.5), `anyio>=4.14.2` (9.3), `h11>=0.16.0`
  (9.1) and `certifi>=2026.10.18` (9.1). Existing installations pick this up with
  `pip install -r requirements.txt` and a restart of the service

### Fixed
- **The PDF exports no longer use fpdf2's deprecated `ln=` parameter.** Seven `cell()`
  calls in `src/app.py` now pass `new_x`/`new_y` instead (`ln=True` becomes
  `new_x=XPos.LMARGIN, new_y=YPos.NEXT`, `ln=False` becomes `new_x=XPos.RIGHT,
  new_y=YPos.TOP`), which fpdf2 has asked for since 2.5.2. The layout is unchanged

### Known limitations
- **Pillow stays open on Python 3.10.** It arrives through fpdf2 and has a known
  vulnerability (CVSS 9.8). The fix is Pillow 13.0.0, which requires Python 3.11 or
  newer, while this project still supports 3.10. Installations on Python 3.11 or
  newer get the fixed release; on 3.10 the version cannot be raised without dropping
  that Python version
- **The test run prints one deprecation warning with Starlette 1.x.** Its test client
  reports `Using httpx with starlette.testclient is deprecated; install httpx2
  instead`. The tests pass; the CI still installs `httpx`

## [1.1.6] - 2026-08-29: The README says what the code does, and where it stops

Every claim in the README was measured against the source. Four were wrong, four were
numbers nobody could reproduce, and the limits a reader needs before deploying were
either missing or parked at the bottom of the page. This release corrects the claims,
drops the unbacked figures, and moves the limitations next to the features they qualify.

### Fixed
- **The README no longer promises printer auto-discovery, because there is none.**
  It read "SNMP printer discovery: auto-detects networked printers". Nothing scans a
  subnet: `sysinfo/wts/collect-printers.ps1` enumerates the print queues configured on
  the Windows Terminal Server via CIM and only then queries each printer's IP over
  SNMPv2c for serial number, page counters and toner. An operator who expected a device
  to appear by itself would have waited forever
- **The documented import schedule matches the timers.** "every 1h or daily" was a
  guess at both. `setup/systemd/device-inventory-import.timer` runs
  `OnCalendar=*-*-* 06..18:00:00` and the printer timer `OnCalendar=*-*-* 06:00:00`,
  so devices import hourly between 06:00 and 18:00 and printers once at 06:00
- **The Linux collector uses `lspci`, not `lshw`.** `sysinfo/linux/collect-sysinfo.py`
  reads `/sys/class/dmi/id`, calls `lspci -mm` for the GPU and `dmidecode` for RAM
  slots. `lshw` appears nowhere in the tree; installing it did nothing
- **"No migrations" was wrong.** `src/app.py:382` carries a list of idempotent
  `ALTER TABLE ... ADD COLUMN` statements that runs at startup next to seven
  `CREATE TABLE IF NOT EXISTS`. There is no migration tool, which is a different
  statement, and the README now makes it along with its consequence: no way back
  from a schema change
- **The minimum versions for SQLite and nginx are gone.** The README demanded SQLite
  3.35 and nginx 1.18. Nothing in the code needs either: no `RETURNING`, no
  `DROP COLUMN`, and `setup/nginx/` uses `proxy_pass` and standard TLS directives.
  Both entries now name the actual requirement instead of an invented floor
- **Unmeasured figures removed.** "< 100 MB RAM", "Setup time < 30 min" and the
  hardware footprint row had no measurement behind them and no way to reproduce one.
  The comparison table now names what runs (one uvicorn process, one SQLite file)
  rather than what it costs

### Changed
- **The limits an operator needs before deploying now stand next to the features.**
  The Known Limitations block moved up from the end of the page and gained what the
  old four bullets left out: the session cookie is a timestamp signed with
  `AUTH_SECRET`, valid 90 days and revocable only by rotating the secret, which logs
  everyone out; the CSP allows `'unsafe-inline'` for both scripts and styles and is
  therefore no XSS boundary; the login rate limit is five attempts per IP per minute
  held in process memory, cleared by a restart, and it trusts the `X-Real-IP` header
  that only the supplied nginx config guarantees; SNMP is v2c with the community
  string `public`; the Linux collector returns less without root and has no
  double-click launcher; there is one login and no record of who changed what
- **`NEXTCLOUD_PATH` documents the trap in its own default.** The code default
  `/remote.php/dav/files/sysinfo` is the parent of the `/inbox` folder the collectors
  upload into, and the path is appended to `NEXTCLOUD_URL` verbatim, so an unset
  variable points the importer at a folder with no files in it. The table now says so
- **The prose reads like prose.** Removed the "The Problem" template heading, the
  "**Why I Built This**" label, the eleven check-mark bullets and thirteen em dashes,
  per `README_QUALITY_STANDARDS.md` rules 6 and 8. The single-module claim carries its
  counting rule (`src/app.py`, about 2,100 lines) instead of a bare "~2k LOC"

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
