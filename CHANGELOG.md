# Changelog

All notable changes are listed here by version. The starter version is in `STARTER_VERSION`.

## 0.1.0 (unreleased)

### Added

- Laravel 13.48 baseline for PHP 8.3 and 8.4 with Blade, Livewire 4 and Tailwind 4 through Vite. No Redis, queue worker, daemon or Docker needed.
- Accounts: registration modes (open, invite-only, closed), email verification confirmed by POST, sign-in throttling, password reset with the token moved out of the address bar, password confirmation and sign-out.
- Workspaces: create, switch, settings, member roles (member, manager, owner), invitations accepted once with the matching verified address, member removal, ownership transfer under a row lock with recent password confirmation, and deletion.
- Operator settings for registration and workspace creation, an SMTP test, scheduler status and version information. Operators get no implicit access to workspace records.
- Private file uploads with an extension and content allowlist, random storage names and policy-checked downloads.
- Activity log with CSV export that neutralizes spreadsheet formulas.
- Email outbox: deliveries are recorded with the business change, sent after commit, retried by cron or by hand, and never undo saved work.
- Browser installer gated by a one-time setup secret, with read-only preflight, atomic private configuration, a resumable step journal and a permanent close.
- `starter:install`, `starter:backup` and `starter:restore` commands; portable, optionally AES-encrypted backups verified by record counts.
- Release packaging script and lean CI for PHP 8.3 with MySQL 8.4 and PHP 8.4 with MariaDB 10.11.

### Known limitations

- English only. The workspace locale is stored for later use.
- No avatar upload yet; image re-encoding is left to apps that need images.
- The upgrade check (S-T10) has no earlier release to upgrade from.
