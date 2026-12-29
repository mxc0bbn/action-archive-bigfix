# Changelog

All notable changes to Action Archive for BigFix Platform are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/).

For full release notes (upgrade instructions, assets, checksums) see the
[Releases page](https://github.com/mxc0bbn/action-archive-bigfix/releases).

## [v1.7.3] - 2026-12-28

### Changed
- A Multi-Action Group or baseline is listed as one action, as in the BigFix Console. Its member actions are left out of the Actions list and the exports unless you choose to show them. A search still finds them.
- A member action is labelled "Member", not "Single". The Type filter has a matching choice.
- On the Dashboard, Total Actions and Single Actions no longer include member actions. Their number is shown under Multi-Action Groups. The summary email counts the same way.
- In a group's window, the Member Actions table shows for each member how many computers completed, failed, are pending a restart, or were not relevant. A failure count is highlighted in red. The Status column, which only repeated the group's status, is gone.
- The action window is wider, so long member names fit.
- A member action's window shows when its group was stopped and by whom. BigFix records a stop on the group only.
- Nothing stored changes: member actions and their results stay in the archive and open from their group.

## [v1.7.2] - 2026-12-28

### Added
- An action's window shows who stopped the action and when, the date it ends, and the Fixlet, Task or Baseline it was created from. The action export has the same columns.
- Every collection reads these details for all archived actions that are still in the BigFix Console, so the first collection after the upgrade fills them in.
- A Logs tab for auditors, with the audit log, the collection, application and server logs, Performance, and Troubleshooting. Read and export only.

### Changed
- Security hardening.
- A failed sign-in always answers "Invalid username or password". The number of attempts left is no longer shown.
- One email at the first failed sign-in and one when the account is locked, in place of one for each attempt.
- Password reset requests are limited: five in 15 minutes from one address, three emails in 15 minutes for one account.
- Collection history, logs, schedule status, pruning history and certificate details are for administrators and auditors. The Dashboard stays for every role; viewers no longer see who started a collection.
- `/api/dashboard` and `/api/collections/progress` serve every signed-in user. The earlier paths under `/api/admin` need the administrator or auditor role.
- The Prune Now window and the Retention Period setting say that a pruned action which is still in the BigFix Console is archived again by the next collection.

### Fixed
- The guide and the FAQ described scopes wrongly: a viewer without scopes sees no actions, and site and issuer scopes must both match. The application is unchanged.

## [v1.7.1] - 2026-12-27

### Added
- Pending Restart count in an action's Target Summary.
- An explanation under every setting on the System Settings pages.
- The sign-in page hides "Forgot Password?" when "Password Reset Requests" is set to Disabled.

### Fixed
- A result showed "Pending Restart" after the computer had restarted, where the BigFix Console showed the final result. This affected actions that returned exit code 3010 in versions 1.4.0 through 1.7.0. The status now comes only from what BigFix reports.
- For a Multi-Action Group, each computer's result is now the group's own result from BigFix.
- On a new installation, some settings showed an empty box or the wrong choice although the application used its defaults. Every setting now shows the value in use.
- On a new installation, emails for account lockouts, failed collections, and changed passwords were not sent until the Notifications page had been saved once.
- The progress box no longer shows "Completed" for a moment when a collection starts.
- Address fields on the settings pages are wide enough to read. A long address in the Web Port section stays inside its panel. Collection hour boxes stay readable under the pointer in the dark theme.

### Changed
- The upgrade corrects the affected results in an existing archive and recalculates the counts. It needs no connection to BigFix. Backups from earlier versions are corrected when they are restored.
- The first collection after the upgrade checks every archived action that is still in the Console against BigFix and updates whatever differs. It takes about as long as a first full collection; let it run off-peak or overnight. The installer says so before it proceeds.
- The help text for automatic Console cleanup says that it removes every archived action still in the Console.

## [v1.7.0] - 2026-12-17

### Added
- Two-step verification with an authenticator app: recovery codes, trusted browsers, a setting to require it for all users, an administrator reset, and a server command for recovery.
- Automatic backups, daily or weekly, with a limit on how many are kept and an email when one fails.
- Summary email: daily, weekly, or monthly.
- Check for Update on the About page. The automatic check every 30 days is off by default.
- Troubleshooting page under Administration > Logs, with server checks, recent collection problems, and a support bundle download.
- Web port setting, during installation and in System Settings.
- Parallel Fetches setting, to choose how many actions are read from BigFix at the same time.
- Request limit for each API key.
- CSV export for the messages of a single collection run.
- Memory and Result storage checks in the Server Status light.

### Changed
- Actions are saved as they are read. An interrupted collection keeps its progress, says why it stopped, and the next one continues with the rest.
- Backups are compressed (.sql.gz), have no time limit, and show their progress.
- A restore checks the backup and builds a new database before it replaces the current one. Backups from earlier versions are brought up to date.
- Changing a password signs out that account's other sessions. A user who must change the password cannot do anything else first.
- Changing the BigFix, database, or mail server asks for its password again. Exporting a migration file asks for the account password.
- Migration files are compressed. Files made by this version need version 1.7.0 or later to import; older files still work.
- PDF exports hold up to 5,000 rows and say when there are more. CSV exports have no limit.
- The Application Log has a date range, hides routine web requests by default, and searches the whole period.
- The Collection Log can be filtered by "Completed with Errors" and "Cancelled".
- The installer waits for Ubuntu's own updates to finish, and warns when the server has less than 4 GB of memory.

### Fixed
- Collections no longer run out of memory on very large Multi-Action Groups.
- Monthly database storage is now prepared automatically. Before, only the installer did this, so a server not upgraded for about a year would have stopped saving results.
- Actions that cannot be read are named in the log, and the run shows "Completed with errors".
- Service crashes appear under "Errors Only" in the Application Log.
- PDF exports no longer fail when a name contains characters such as `<`.
- Certificates with EC keys can be uploaded.
- The Server Status light follows the Verify SSL setting.
- A custom database user name works with every feature.
- The installer no longer stops when the `bigfixapp` group exists without the user, and no longer shows a false 502 warning while the application is starting.

### Security
- Security hardening for sign-in, sessions, stored credentials, backup and restore, certificates, and file permissions.

## [v1.6.0] - 2026-11-19

### Added
- Filters sidebar on the Actions page. It can be collapsed to give the table more room, and the choice is remembered.
- Columns menu to show, hide, and reorder the Actions table columns, with a one-click reset.
- Server Status light in the header, showing the database, BigFix server, and disk space checks.
- The address bar remembers the current tab, filters, sort order, and page, so refresh, bookmarks, and Back return to the same view.
- Active filters are shown as chips above the table and can be removed with one click.

### Changed
- Paging has First and Last buttons and a "Showing 1 to 50 of 2,300" count.
- User Management highlights your own account and shows a Created column.
- The side menu on long pages such as System Settings stays in view while scrolling.
- Esc closes dialogs and menus.
- Empty tables explain why and offer to clear the filters.
- Administrators can no longer remove their own admin role or deactivate their own account.

### Fixed
- The idle timeout starts immediately after sign-in, applies to every user, and a changed value reaches sessions that are already open.
- Password expiry warnings appear for every user.
- Exports respect the Console filter.
- New installations start correctly with current library versions.
- CSV export of the Nginx and PostgreSQL logs no longer fails.
- An invalid filter value in a request returns a clear error.
- Large migration files (up to 500 MB) are no longer rejected on upload.
- Removed two options that had no effect: "Max Concurrent Sessions Per User" and the personal "Password Reset Requests" email preference.

## [v1.5.0] - 2026-06-26

### Added
- Stop Collection button. An administrator can gracefully cancel a collection that is in progress from the dashboard. Work already collected is kept, and the next collection resumes the remainder.
- The About page now reports filesystem usage for the database and web server locations in addition to the application directory.
- Hovering a per-computer action status shows a short description of what that status means.

### Changed
- Collections complete faster while capturing the same data.
- The installer no longer depends on sudo for its database setup, so it runs on hardened hosts where root cannot use sudo or where sudo is restricted.
- Upgrades now apply any pending database updates automatically.

### Fixed
- A collection that captured data but encountered a per-action error is now reported as "Completed with errors" rather than "Failed". A collection stopped by an administrator is reported as "Cancelled".
- A collection left running by an unexpected service stop is now cleared automatically when the service restarts, so it no longer blocks the next collection or requires manual database cleanup.

## [v1.4.0] - 2026-06-14

### Added
- Server Migration exports are now digitally signed and verified on import. A new "Allow unsigned (legacy) migration imports" setting, disabled by default, lets you import older unsigned bundles when needed.
- API keys can be permanently deleted from Administration > System Settings > API Keys, in addition to revoke and reactivate.
- The installer reports when dependency versions differ from the set this release was tested with and lets you install the tested versions, continue with the latest, or cancel.

### Changed
- The web interface now uses self-hosted fonts for fully offline operation and consistent rendering.
- Action tables size their columns to their contents instead of wrapping or overflowing.
- The installer stops the service before updating files and waits for a clean startup, removing a spurious failure message during upgrades.

### Security
- Strengthened the web interface Content Security Policy.

## [v1.3.0] - 2026-06-12

### Security
- Hardened the web interface against cross-site scripting by escaping dynamic values before they are rendered.

### Changed
- The Windows Audit Agent now stores its API key encrypted with Windows DPAPI, bound to the machine, instead of plain text in config.ini. An existing cleartext key is migrated automatically on first run, and the agent installer reminds you to save your API key before upgrading since it can no longer be read from config.ini afterward.
- Times throughout the interface are shown in the server's timezone with a zone label, so the collection schedule and run history agree regardless of the viewer's browser timezone.

## [v1.2.2] - 2026-06-01

### Security
- The login form submits over POST and is bound to its client-side handler, so account credentials are never placed in a URL even if the page's scripts fail to load.
- HTTP access logs record the request path without its query string.

### Changed
- Email test and send failures now include the mail server's own response text, making a misconfigured SMTP account far easier to diagnose.

### Fixed
- The "Password Reset Requests" toggle under Administration > System Settings > Notifications now controls whether the self-service password reset email is sent. When disabled, users who request a reset receive the same generic confirmation, no email is sent, and the request is recorded in the audit log. With the toggle disabled, self-service reset is effectively turned off and an administrator resets passwords from User Management. The toggle defaults to Enabled.
- Computers waiting on a restart to finish an action now show a "Pending Restart" status in the action detail view, matching the BigFix Console, instead of a generic "Waiting" status.

## [v1.2.1] - 2026-05-28

### Added
- New `APP_BASE_URL` setting in `.env`. Populated automatically by the installer from the server's primary IP address. Used to build outbound password reset email links so they point at the canonical server URL even when the inbound HTTP request carries a forged `Host` header. Edit this in `/opt/bigfix-archive/config/.env` if the server is normally accessed at a different hostname.
- New `/api/admin/health` endpoint that returns the detailed health view (BigFix server URL, hostname, OS, Python version, database size, memory). Requires administrator authentication.
- Archived Actions list: click anywhere on a row to open the action; filters and the text search apply automatically as you change them.
- Page layout caps content width on wide displays for more comfortable reading and consistent column alignment.
- BigFix Server Trust section under Administration > System Settings > Connections. Captures the BigFix server's TLS certificate, shows its subject, issuer, validity, and SHA-256 fingerprint for review, and adds it to the system trust store on confirmation. Removes the need to run `openssl` and `update-ca-certificates` by hand when enabling "Verify SSL Certificate = Yes" against a BigFix server with an internal CA.
- Password Changed notification: the user receives an email whenever their password is changed, regardless of the path (self-service reset via emailed link, logged-in password change, forced change after admin reset, or administrator-initiated reset from User Management). Includes time, source IP, and method. Toggle under Administration > System Settings > Notifications; users can also opt out for their own account from My Account > Notification Preferences.

### Changed
- `/api/health` (unauthenticated) now returns only the overall status indicator, application version, and build date. The detailed system information that was previously included on this endpoint is available on the new `/api/admin/health` endpoint.
- The cert-management helper used by the SSL Certificate upload feature is installed at `/usr/local/sbin/bigfix-archive-install-cert`, owned by root, with the application user only able to invoke it via the existing sudoers rule. Upgrades from v1.2.0 remove the prior `/opt/bigfix-archive/scripts/install-cert.sh` automatically.

### Fixed
- Password reset email links are built from `APP_BASE_URL` instead of the inbound `Host` and `X-Forwarded-Proto` headers.
- CSV and Excel exports of actions, targets, audit log, application log, collection log, and PostgreSQL log sanitize cell values that would otherwise be interpreted as spreadsheet formulas when opened in Excel or LibreOffice Calc.
- Constant-time comparison is used for the provenance verification token check.
- Outbound HTTPS to the BigFix server now honors CAs added to the system trust store via `update-ca-certificates`, so "Verify SSL Certificate = Yes" works against BigFix servers using an internal CA.
- "Verify SSL Certificate = Yes" works against BigFix servers that present only a leaf certificate (the common configuration), on both Ubuntu 24.04 and 26.04. Previously, only 26.04 accepted leaf-only chains by default.
- Save BigFix Settings refuses an empty or scheme-less Server URL and returns a clear error, preventing a corrupted setting that would make every subsequent Test Connection report a misleading protocol error.

## [v1.2.0] - 2026-05-26

### Added
- Server Migration: export the application database, encrypted BigFix and SMTP credentials, and configuration to a single passphrase-protected file (.aa-mig), and import it on a different Action Archive server. Supports moving a deployment to new hardware or to a newer Ubuntu release without losing data or having to rebuild configuration by hand.
- Ubuntu Server 26.04 LTS support. The same installer package works on both supported releases; it detects the host's Python version and selects the matching compiled modules automatically.

### Changed
- Minimum supported Ubuntu version is now 24.04 LTS. Support for 22.04 has been removed.

### Fixed
- Web UI Backup download and Restore actions no longer fail silently. They previously returned an authentication error caused by a token-key mismatch.

## [v1.1.4] - 2026-05-18

### Added
- Pre-install prerequisite check: the installer verifies the tools it needs and its network access, lists every missing item and connectivity problem at once, and offers to install the missing packages before continuing.
- BigFix connection is verified during installation (reachability and authentication) before the install proceeds, with an option to re-enter the details, continue anyway, or abort.

### Changed
- Web admin and BigFix operator password prompts now show masked feedback and require confirmation.
- Admin email is optional at installation and can be set later in the web interface.

### Fixed
- Passwords containing special characters, including a single quote, are handled correctly during installation.

## [v1.1.3] - 2026-05-15

### Added
- Performance page under Administration > Logs: at-a-glance health gauges for the system, web server, database, and collection pipeline, with detail panels, a network throughput chart, and an in-place explanation of every metric.
- Application version shown on the login screen and in the header.
- Guided PostgreSQL tuning during install, sized to the server's detected memory, CPU count, and storage type. Optional and declinable; existing tuning is preserved on upgrade.

### Fixed
- Installer now places the bundled BigFix Audit Agent package, so the download card appears on a fresh install (regressed in v1.1.2).
- Installer now installs the certificate helper and its sudoers rule, so SSL certificate upload works on a fresh install (regressed in v1.1.2).
- Installer upgrade mode restored: re-running over an existing install preserves configuration, credentials, database, SSL certificate, and the admin account, and reports the installed version before you choose (present in v1.1.0, lost in v1.1.2).
- Database health score recalibrated for Action Archive's normal query patterns.

## [v1.1.2] - 2026-04-21

### Added
- OpenAPI 3.x specification (`docs/openapi.json`) bundled with the install and published in the repository, for programmatic API discovery and client generation.
- Installer prompt for BigFix authentication method (password or API token).

### Fixed
- Installer now correctly deploys the `docs/` directory so integrity verification succeeds on first run.
- Installer banner displays the current release version.
- Admin Guide Appendix A rewritten as a pointer to the OpenAPI specification; authentication mechanisms described accurately.

## [v1.1.1] - 2026-04-16

### Added
- Targeted email notifications: event emails go to the initiating user, not all recipients.
- Console state reconciliation: each collection flags archived actions no longer present in the BigFix Console.
- Console filter dropdown on the Actions list (Any / Still in Console / Removed from Console).
- Multi-Action Group child handling: child actions cannot be individually deleted; delete the parent group instead.

### Fixed
- Completed collections now send an email notification (previously only failures did).
- Single-column Session Relevance responses parsed correctly when `<Tuple>` wrappers are absent.

## [v1.1.0] - 2026-04-16

### Added
- BigFix API token authentication as an alternative to operator username/password.
- Installer upgrade mode that preserves `.env`, database, SSL certificate, admin users, and settings on re-run.
- Bundled BigFix Audit Agent installer, downloadable from Administration → System Settings → API Keys. No internet access required post-install.

## [v1.0.2] - 2026-04-14

### Fixed
- Certificate upload: helper script and sudoers rule were missing from the tarball on fresh installs, preventing `POST /api/admin/certificate/upload` from completing.

## [v1.0.1] - 2026-04-13

### Fixed
- Collection could fail with `InFailedSqlTransaction` on target rows with missing computer names. Substitutes a stable placeholder, rolls back per-action errors, and relaxes the `NOT NULL` constraint.

### Added
- CSV export on Collection, Application, Nginx, and PostgreSQL log views.

## [v1.0.0] - 2026-04-13

Initial public release.

[v1.2.2]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.2.2
[v1.2.1]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.2.1
[v1.2.0]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.2.0
[v1.1.4]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.1.4
[v1.1.3]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.1.3
[v1.1.2]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.1.2
[v1.1.1]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.1.1
[v1.1.0]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.1.0
[v1.0.2]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.0.2
[v1.0.1]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.0.1
[v1.0.0]: https://github.com/mxc0bbn/action-archive-bigfix/releases/tag/v1.0.0
