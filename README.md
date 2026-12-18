# Device Inventory: FastAPI-based IT asset tracking without agents

![CI](https://github.com/fidpa/device-inventory-fastapi/actions/workflows/lint.yml/badge.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009485.svg)
![Status](https://img.shields.io/badge/Status-Production-success.svg)

Device inventory for a single organization: end users run a collector script on their
own machine, the JSON lands in a WebDAV folder, and a systemd timer imports it into
SQLite. A FastAPI app serves the inventory, a printer view fed over SNMP, a container
and VM list, an IT services tracker, and PDF/CSV exports. No agent is installed on any
client.

## Why this exists

Small organizations track their IT inventory in spreadsheets, and the spreadsheets
drift. Hardware specs go stale the moment someone upgrades a laptop. Asset numbers
live in one file, VPN assignments in another, toner status nowhere at all. When the
data is finally needed, for an audit or a budget round or an end-of-life rollout, the
sheet is half wrong and nobody knows which copy is current.

The established alternatives (Snipe-IT, GLPI, OCS Inventory) solve that, but they
bring PHP, MySQL, Redis, agent rollout and a multi-tenant permission model with them.
For 50 to 200 devices in one organization, most of that machinery has nothing to do.
This project takes the other end: one Python module (`src/app.py`, about 2,100 lines),
one SQLite file, one uvicorn process, and collector scripts the end user starts by
double-clicking.

## Features

- **Cross-platform collection**: Windows (PowerShell + CIM), macOS (Python +
  `system_profiler`), Linux (Python + `/sys` DMI files, `lspci`, `dmidecode`)
- **Started by the user, not installed**: `RUN.bat` on Windows, `RUN.command` on
  macOS, both double-clickable, neither requiring admin rights
- **WebDAV as the transport**: the collector uploads JSON, the importer downloads it.
  Any WebDAV server does (Nextcloud, ownCloud, Seafile)
- **Printer data over SNMP**: `collect-printers.ps1` reads the print queues configured
  on a Windows Terminal Server via CIM, then queries each printer's IP over SNMPv2c
  for serial number, page counters and toner levels
- **Container and VM inventory**: physical hosts with the VMs and containers on them
- **IT services tracker**: contracts, providers, costs, notice periods
- **PDF and CSV exports**: devices, IT services and hosts as PDF; devices, IT services
  and printers as CSV
- **Login with bcrypt and an HMAC cookie**: bcrypt password hash, cookie signed with
  HMAC-SHA256, five failed logins per IP per minute before the sixth is refused
- **Security headers on every response**: `Content-Security-Policy`, `X-Frame-Options:
  DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy:
  strict-origin-when-cross-origin`
- **Deployment without a stack**: SQLite, uvicorn, nginx. No Redis, no message broker,
  no migration tool

## Known Limitations

> [!IMPORTANT]
> Read these next to the feature list, not after deciding to deploy.

- **One admin login, no roles, no tenants.** `AUTH_PASSWORD_HASH` holds a single
  password. Everyone who logs in sees and edits everything; the app has no notion of
  users, so it also has no audit trail of who changed what.
- **The session cookie cannot be revoked.** The token is a timestamp signed with
  `AUTH_SECRET` and valid for 90 days. Nothing server-side tracks issued tokens, so a
  copied cookie stays valid until it expires or `AUTH_SECRET` is rotated, and rotating
  it logs everyone out.
- **The CSP is not an XSS boundary.** `script-src` and `style-src` both allow
  `'unsafe-inline'`, because the templates carry inline scripts and styles. The header
  raises the bar for injected external resources; it does not stop injected inline
  script. Details in [`docs/explanation/security-headers.md`](docs/explanation/security-headers.md).
- **Rate limiting lives in the process.** Attempt counters are a dict in memory, so a
  restart clears them, and a second worker would count separately. Run one worker.
- **The rate limiter trusts `X-Real-IP`.** Behind the supplied nginx config that header
  is set by nginx and overwrites whatever the client sent. Expose uvicorn directly and
  any client can pick its own limit bucket.
- **SNMP is v2c with the community string `public`.** Queries go out unencrypted and
  unauthenticated over UDP 161. That is what most printers ship with; it is not a
  secret and should not cross an untrusted network.
- **Printers come from print queues, not from a scan.** Nothing sweeps the subnet. A
  printer appears only if a queue for it exists on the Terminal Server that runs
  `collect-printers.ps1`.
- **The Linux collector is fuller as root.** Without root, RAM slot detail and several
  serial numbers stay empty (`dmidecode` needs it), and Linux has no double-click
  launcher, only `python3 collect-sysinfo.py`.
- **Nothing pushes.** Collectors run when the user or a scheduled task starts them.
  A device that nobody collects keeps its last known state and does not report that it
  is stale.
- **One server.** SQLite plus in-process state means no second instance and no
  horizontal scaling. For the size this is built for, that is the point of it.
- **The signed macOS `.app` is Apple Silicon.** Build separately on Intel for an Intel
  binary; see [`sysinfo/mac/SIGNING-RUNBOOK.md`](sysinfo/mac/SIGNING-RUNBOOK.md).

## Comparison

| | This project | Snipe-IT / GLPI | Excel |
|---|---|---|---|
| Setup | one script (`setup/setup.sh`) | package, database, web server, agents | none |
| Runtime | one uvicorn process + one SQLite file | PHP-FPM, MySQL, Redis | none |
| Client side | scripts the user starts, nothing installed | installed agent, scheduled | manual typing |
| Multi-tenant / RBAC | no | yes | no |
| Audit trail of edits | no | yes | no |
| Best fit | 50 to 200 devices, one organization | 200+ devices, several teams | under 30 devices |

## Quick Start

```bash
# 1. Clone
git clone https://github.com/fidpa/device-inventory-fastapi
cd device-inventory-fastapi

# 2. Install
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. Configure
cp .env.example .env
# Generate AUTH_SECRET and AUTH_PASSWORD_HASH (commands inside .env.example)
# Set NEXTCLOUD_URL / NEXTCLOUD_USER / NEXTCLOUD_PASSWORD / NEXTCLOUD_PATH

# 4. Run
python3 -m uvicorn src.app:app --host 127.0.0.1 --port 8004

# 5. Open http://127.0.0.1:8004 and log in
```

The app refuses to start if `AUTH_SECRET` is missing or shorter than 32 characters, or
if `AUTH_PASSWORD_HASH` is empty (`src/app.py`, lines 108 to 111).

For a production deployment (systemd, nginx reverse proxy, Let's Encrypt), see
[`docs/how-to/deploy-systemd.md`](docs/how-to/deploy-systemd.md).

## Requirements

| Component | Minimum | Notes |
|-----------|---------|-------|
| Python | 3.10 | `requires-python = ">=3.10"` in `pyproject.toml`; the code uses PEP 604 unions |
| FastAPI | 0.133.0 | Pinned in `requirements.txt`, along with uvicorn, Jinja2, bcrypt, fpdf2 |
| SQLite | whatever ships with Python 3.10 | Only WAL mode and foreign keys are needed, both long-standing |
| nginx | any version that can `proxy_pass` and terminate TLS | Example config in `setup/nginx/` |
| systemd | any | App service plus two import timers |
| WebDAV server | any | Nextcloud, ownCloud, Seafile |

## Architecture

```
┌──────────────────────────┐         ┌──────────────────────────┐
│  Windows / macOS / Linux │         │  Windows Terminal Server │
│  (end-user clients)      │         │  (print queues + SNMP)   │
└────────────┬─────────────┘         └────────────┬─────────────┘
             │ collect-sysinfo.{ps1,py}           │ collect-printers.ps1
             │ writes JSON                        │ writes JSON
             ▼                                    ▼
┌──────────────────────────────────────────────────────────────┐
│              WebDAV server (Nextcloud / ownCloud)            │
│              $NEXTCLOUD_PATH/<files>.json                    │
└──────────────────────────┬───────────────────────────────────┘
                           │ scripts/import_sysinfo.py   (hourly, 06-18)
                           │ scripts/import_printers.py  (daily, 06:00)
                           │ systemd timers, see setup/systemd/
                           ▼
┌──────────────────────────────────────────────────────────────┐
│  FastAPI (src/app.py)                                        │
│  - HMAC cookie auth, bcrypt, per-IP login rate limit         │
│  - Security headers middleware                               │
│  - Jinja2 templates + vanilla JS                             │
│  - SQLite (WAL, foreign keys)                                │
└──────────────────────────┬───────────────────────────────────┘
                           │ HTTPS
                           ▼
                    nginx reverse proxy
                           │
                           ▼
                       Browser
```

The schema is created with `CREATE TABLE IF NOT EXISTS` at startup, and later columns
are added by an idempotent `ALTER TABLE ... ADD COLUMN` list in the same place. That is
the whole migration story; there is no Alembic and no version table, which also means
there is no path back from a schema change.

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXTCLOUD_URL` | yes | Base URL of the WebDAV server, e.g. `https://cloud.example.com`. Trailing slash is stripped |
| `NEXTCLOUD_USER` | yes | WebDAV account name, e.g. `sysinfo` |
| `NEXTCLOUD_PASSWORD` | yes | App password, not the login password |
| `NEXTCLOUD_PATH` | in practice yes | Folder the collectors upload into, appended to `NEXTCLOUD_URL` verbatim. The code default `/remote.php/dav/files/sysinfo` is the parent of the folder the collectors actually write to, so leaving it unset finds no files; `.env.example` sets the `/inbox` subfolder |
| `AUTH_PASSWORD_HASH` | yes | bcrypt hash of the login password. Startup fails if empty |
| `AUTH_SECRET` | yes | Secret for HMAC cookie signing. Startup fails below 32 characters; `.env.example` generates 64 hex characters |

The same six variables are listed with generator commands in
[`.env.example`](.env.example) and explained one by one in
[`docs/reference/env-vars.md`](docs/reference/env-vars.md).

## Project Structure

```
device-inventory-fastapi/
├── src/
│   └── app.py                    # FastAPI application, single module
├── scripts/
│   ├── import_sysinfo.py         # WebDAV to SQLite import (devices)
│   └── import_printers.py        # WebDAV to SQLite import (printers)
├── sysinfo/
│   ├── win/                      # Windows PowerShell collector + RUN.bat
│   ├── mac/                      # macOS Python collector, RUN.command, .app build
│   ├── linux/                    # Linux Python collector
│   └── wts/                      # Terminal Server printer collector
├── templates/                    # Jinja2 HTML templates
├── static/                       # CSS + vanilla JS
├── setup/
│   ├── setup.sh                  # One-shot installer
│   ├── systemd/                  # Service + two import timers
│   └── nginx/                    # nginx reverse-proxy example
├── tests/                        # pytest: auth, health, security headers
├── docs/                         # DIATAXIS-organized documentation
└── .github/workflows/            # CI: ruff lint, pytest, release
```

## Documentation

- 📖 **Tutorial**: [`docs/tutorial/01-quickstart.md`](docs/tutorial/01-quickstart.md), first-time setup walk-through
- 🔧 **How-to guides**: [`docs/how-to/`](docs/how-to/), task-oriented recipes (deploy, configure WebDAV, build the macOS app)
- 📚 **Reference**: [`docs/reference/`](docs/reference/), API endpoints, database schema, environment variables
- 💡 **Explanation**: [`docs/explanation/`](docs/explanation/), design rationale (why a single-file monolith, auth design, security headers)

Released versions and what changed in each are in [`CHANGELOG.md`](CHANGELOG.md).

## Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before
opening an issue or a pull request, and report security issues privately as described
in [`SECURITY.md`](SECURITY.md).

## Author

**Marc Allgeier** ([@fidpa](https://github.com/fidpa))

The starting point was a client with 80 devices in three Excel files, each a different
version and each partly wrong. What decided the shape of this was watching what end
users actually do: they run a script once if it is a `.bat` file they can double-click,
and never if it asks them to install something first. Everything else, the WebDAV
folder in the middle and the timer that empties it, follows from that one constraint.

## License

MIT, see [`LICENSE`](LICENSE).
