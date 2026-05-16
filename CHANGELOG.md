# Changelog

All notable changes to **Claude Sync** are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] — 2026-05-16

Initial public release on the Visual Studio Marketplace.

### Added
- **Hot lane sync** — per-file 3-way merge for `~/.claude/memory/`,
  `~/.claude/plans/`, `~/.claude/skills/`, `~/.claude/CLAUDE.md`, and
  (opt-in) `~/.claude/settings.json`. Pushed within ~1.5 s of a write,
  pulled every 45 s. Conflicts surface inline with git-style merge markers.
- **Cold lane sync** — per-project Claude session transcripts
  (`*.jsonl` + subagent runs) backed up to Drive as a zipped snapshot
  once the session has been idle for `coldLane.idleMinutes` minutes.
  Pull always saves the previous local state under `~/.claude-sync/backups/`
  (7-day TTL) before extracting.
- **Onboarding flow** in the sidebar: OAuth client → Sign in → pick what
  to sync → “Let’s go”. Choices persist; subsequent sign-ins skip straight
  to the app view.
- **Conflicts editor tab** — opens from the sidebar badge. Lists every
  conflicted file across project + global scopes, side-by-side per hunk,
  with “Take local / Take remote / open in editor” actions, bulk apply,
  and one-click Save & Push.
- **Bundled OAuth client** so first-time setup is zero-config. Users
  can override with their own Google Cloud OAuth client via Settings.
- **Settings opt-out** — `claudeSync.scope.settings` defaults to off so
  install-time machine-specific settings don’t leak between machines until
  the user explicitly enables it.
- Status-bar item, activity log, account switcher, manual “Sync now”,
  and a “Rebuild sync state from Drive” recovery command.

### Security
- Refresh tokens stored in the OS keychain via VS Code SecretStorage.
- OAuth scope limited to `https://www.googleapis.com/auth/drive.file` —
  the extension can only see files it has created.
- No telemetry; no third-party network calls outside Google API endpoints.

[0.1.0]: https://github.com/cuongnv126/claude-sync/releases/tag/v0.1.0
