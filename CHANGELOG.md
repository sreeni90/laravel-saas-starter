# Changelog

All notable changes are listed here by version. The starter version is in `STARTER_VERSION`.

## Unreleased

- Publishing a release now builds the install ZIP and its SHA-256 file and attaches both to the release (`.github/workflows/release.yml`). The README explains how to install v0.1.0, which has no ZIP.

## 0.1.0 (2026-12-22)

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
- Browser pass for check S-T08 in GitHub Actions: headless Chrome at 360 px with long names, keyboard only, plus screenshots at 360 px and 1280 px.

### Fixed

- A field with help text kept only its error message for screen readers; it now announces both.
- A wrong current password in the change-password form also showed beside the profile form's password field; each form now keeps its own errors.
- When one form on a page with several forms failed, every field with the same name was refilled with the sent text. Only the form that was sent is refilled now.

### Known limitations

- English only. The workspace locale is stored for later use.
- No avatar upload yet; image re-encoding is left to apps that need images.
- The upgrade check (S-T10) has no earlier release to upgrade from.
- The keyboard pass is scripted in headless Chrome; it has not been tried with a screen reader or on a real phone.
