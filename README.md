# Action Archive for BigFix Platform

![Total downloads](https://img.shields.io/github/downloads/mxc0bbn/action-archive-bigfix/total)

A self-hosted web application that collects, archives, and displays expired and stopped actions from a BigFix endpoint management server. Provides a searchable historical record with full action metadata, target details, scripts, relevance, and compliance reporting.

> **Compatibility:** Support includes BigFix Platform version 11.0.6.137 and newer.

> **Have questions before you download or try it?** The **[Frequently Asked Questions](FAQ.md)** answer the most common ones about what Action Archive does, how it works with BigFix, and how to run it.

> **Prefer to watch first?** The **[Getting Started video series](https://www.youtube.com/playlist?list=PLC99fKJ7hlcY)** shows Action Archive at work in seven short videos: what it does, installation, the first collection, the Actions tab, user management, Console cleanup, and upgrades.

![Dashboard](docs/screenshots/01-dashboard-dark.png)

---

## Why Action Archive

BigFix Root Server accumulates thousands of expired actions over time. As the action history grows, the BigFix console becomes slower and harder to navigate, and historical action data is eventually pruned. **Action Archive** captures every expired or stopped action along with its targets, components, scripts, and relevance into a dedicated PostgreSQL database, giving you a permanent, searchable, exportable record of everything BigFix has ever run in your environment.

It is designed to run alongside your BigFix infrastructure as a self-hosted appliance on a single Ubuntu server. There are no external dependencies, no cloud services, and no telemetry. (Check for Update contacts GitHub only when an administrator asks for it, and sends nothing about your installation.) The application speaks to your BigFix Root Server's REST API, archives what it finds, and presents it through a web interface.

---

## Key Features

- **Automated Collection:** Scheduled archiving of expired and stopped BigFix actions with complete metadata, built for environments with very large Multi-Action Groups
- **Action Browser:** Search, filter, sort, and export archived actions with full target details; collapsible filters sidebar and a column picker
- **Dashboard:** Real-time statistics with counters and collection status
- **Two-Step Verification:** Authenticator app codes with recovery codes and trusted browsers, optional or required for all users
- **Role-Based Access Control:** Multiple roles with configurable scopes
- **Session Management:** Configurable session timeouts and idle detection with a warning before sign-out
- **Security Hardening:** Password policies, account lockout, rate limits for sign-ins and API keys, login banners, encrypted credential storage
- **Audit Log:** Full audit trail of administrative actions with CSV and PDF export
- **Backup & Restore:** Automatic daily or weekly backups, one-click backup, and a restore that checks the backup before it replaces anything
- **Email Notifications:** Per-user notification preferences for security and collection events, and an optional daily, weekly, or monthly summary
- **BigFix Console Cleanup:** Optional automatic deletion of archived actions from the BigFix console
- **Health Monitoring:** Server Status light in the header, plus a system health endpoint with database, BigFix, disk, and memory status
- **Troubleshooting:** One page with server checks, recent collection problems and their reasons, and a support bundle download
- **Check for Update:** Compares your version with the latest release and shows what is new, on request
- **API Key Management:** SHA-256 hashed API keys for programmatic access
- **Dark and Light Themes:** Dark and Light theme toggle
- **Windows Audit Agent:** Optional companion agent for endpoint audit data collection

---

## Screenshots

### Dashboard
![Dashboard, dark theme](docs/screenshots/01-dashboard-dark.png)

### Action Browser
![Action Browser](docs/screenshots/03-action-browser.png)

### Action Detail
<p align="center">
  <img src="docs/screenshots/04-action-detail.png" alt="Action Detail" width="500">
</p>

### Administration
![Admin Settings](docs/screenshots/05-admin-settings.png)

### Audit Log
![Audit Log](docs/screenshots/06-audit-log.png)

### Performance
![Performance](docs/screenshots/06a-performance.png)

### Light Theme
![Dashboard, light theme](docs/screenshots/07-dashboard-light.png)

### Login
![Login](docs/screenshots/02-login.png)

---

## Documentation

Both guides are included as PDFs in this repository and inside the release tarball:

- **[Installation Guide](docs/ActionArchive-Installation-Guide.pdf)**: Step-by-step installation, prerequisites, BigFix operator setup, SSL certificates, and post-install verification
- **[Administrator Guide](docs/ActionArchive-Admin-Guide.pdf)**: Day-to-day operations, user management, settings reference, backup and restore, troubleshooting, and security guidance

See [CHANGELOG.md](CHANGELOG.md) for a release history summary and [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the contributors who have helped shape the project.

---

## Quick Start

Not ready to install yet? The **[FAQ](FAQ.md)** answers common questions about requirements, collections, backups, and day-to-day operation.

### Prerequisites
- Ubuntu Server 24.04 LTS or 26.04 LTS (amd64)
- Root or sudo access on the target server
- Network access from the server to your BigFix Root Server's REST API
- A dedicated BigFix **Master Operator** account for the collector
- 4 GB RAM minimum, 8 GB recommended
- 20 GB free disk space (minimum)
- Port 443, or another web port of your choice, reachable from your users' browsers
- 2 vCPU minimum, 4 vCPU recommended, x86-64 (amd64)

### Install

```bash
# Download the latest release
wget https://github.com/mxc0bbn/action-archive-bigfix/releases/latest/download/action-archive-latest.tar.gz

# Extract
tar -xzf action-archive-latest.tar.gz
cd action-archive-bigfix-v1.7.3

# Run the installer
sudo bash install.sh
```

The installer will prompt for the admin account, BigFix connection details, web port, and SSL certificate options. Everything else (PostgreSQL, Nginx, systemd service, sudoers, application user, database schema) is configured automatically. Total install time is typically under five minutes on a clean Ubuntu host.

After installation, browse to `https://<your-server-ip>` (add `:port` if you chose a port other than 443) and sign in with the admin credentials you provided during install. Then set up two-step verification in My Account and choose an automatic backup schedule.

### Upgrade

Take a snapshot of the server, extract the new release, and run `sudo bash install.sh`. The installer finds the existing installation and offers to upgrade it. Version 1.7.3 can be installed directly over version 1.5.0 or later. Data, settings, credentials, and the web port are kept.

For full step-by-step instructions, prerequisites, and troubleshooting, see the **[Installation Guide PDF](docs/ActionArchive-Installation-Guide.pdf)**.

---

## Architecture

| Layer | Technology |
|---|---|
| Backend | Python 3.12 / 3.14, FastAPI, SQLAlchemy |
| Database | PostgreSQL 16 (Ubuntu 24.04) or 18 (Ubuntu 26.04) |
| Frontend | Vanilla HTML, CSS, JavaScript (no framework) |
| Reverse Proxy | Nginx with TLS 1.2+ |
| Application Server | Uvicorn (single worker, bound to localhost) |
| Process Management | systemd |
| Operating System | Ubuntu Server 24.04 / 26.04 LTS |

The application binaries are compiled to native shared libraries (Cython) for performance and to protect against casual modification. The frontend is minified for production. A SHA-256 manifest verifies the integrity of all distributed files at startup.

---

## Security

Action Archive ships with security as a default posture, not an afterthought:

- **Two-step verification**
- **Encrypted credential storage**
- **HTTPS by default**
- **Hardened file permissions:** the service cannot change its own program files
- **Process isolation:** the application has no superuser rights in the database
- **Audit logging**

---

## Releases

The latest release is available on the [Releases page](https://github.com/mxc0bbn/action-archive-bigfix/releases). Each release provides:

- **Application tarball** containing the installer, the compiled application, the bundled Windows Audit Agent installer, the OpenAPI specification, and the Installation and Administrator guide PDFs. A stable `action-archive-latest.tar.gz` asset is published alongside the versioned tarball so download links never change.

The Installation Guide and Administrator Guide (PDF) are also maintained in [`docs/`](docs/) in this repository for browsing without extracting the tarball.

---

## Compatibility

| Component | Tested With |
|---|---|
| BigFix Platform | Support includes version 11.0.6.137 and newer (Root Server REST API) |
| Ubuntu Server | 24.04 LTS, 26.04 LTS |
| PostgreSQL | 16 on Ubuntu 24.04, 18 on Ubuntu 26.04 (installed automatically from the Ubuntu repositories) |
| Browsers | Chrome, Edge, Firefox |

A dedicated BigFix **Master Operator** account is required for complete action collection. See the Installation Guide for the rationale and setup details.

### PostgreSQL and Nginx updates

The installer does not bundle PostgreSQL or Nginx. It installs the packages provided by your Ubuntu release, so a new installation receives the current, security-patched versions. On an existing installation, apply Ubuntu updates regularly to receive PostgreSQL and Nginx security fixes:

```bash
sudo apt update && sudo apt upgrade
```

---

## License

This software is **free to use and freely distributable** in its original, unmodified form. Modification for commercial sale or distribution is not permitted. See the [LICENSE](LICENSE) file for the complete terms.

Upstream attribution for open-source components is in [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).

---

## Support

For questions, bug reports, or feature requests, please open an issue:
[https://github.com/mxc0bbn/action-archive-bigfix/issues](https://github.com/mxc0bbn/action-archive-bigfix/issues)
