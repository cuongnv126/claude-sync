# Claude Sync — Privacy Policy

_Last updated: 2026-05-16_

Claude Sync is a Visual Studio Code extension that mirrors your Claude
Code working state (memory, plans, skills, settings, sessions) between
machines through **your own** Google Drive account. This document
describes exactly what data Claude Sync touches, where it goes, and
where it does not.

## What Claude Sync handles

- **Files under `~/.claude/`** that you have explicitly opted in to sync
  (per-scope toggles in extension settings: memory, plans, skills,
  CLAUDE.md, settings, sessions, file-history). No other files are read.
- **A Google OAuth refresh token**, obtained when you click “Sign in to
  Google Drive”. The token is granted at the
  `https://www.googleapis.com/auth/drive.file` scope, which limits
  Claude Sync to **only files it has created**. It cannot read or modify
  anything else in your Drive.

## Where the data goes

- **Synced files** are uploaded to a folder named `ClaudeSync/` in
  **your own** Google Drive, owned by the Google account you signed in
  with. They are never sent to any third party.
- **The OAuth refresh token** is stored exclusively in your operating
  system’s secret store (Keychain on macOS, Credential Manager on
  Windows, libsecret on Linux), via VS Code’s
  [`SecretStorage` API](https://code.visualstudio.com/api/references/vscode-api#SecretStorage).
  It is never written to disk in plaintext and never transmitted outside
  of the standard Google OAuth refresh exchange to
  `https://oauth2.googleapis.com/token`.
- **Local cache + state** lives at `~/.claude-sync/` (zip cache, backup
  snapshots, sync state JSON). This stays on your machine; it is never
  transmitted anywhere.

## What Claude Sync does **not** do

- **No analytics, telemetry, or crash reporting** of any kind. There
  are no first-party servers; no requests are made to anything other
  than Google’s OAuth and Drive endpoints
  (`accounts.google.com`, `oauth2.googleapis.com`,
  `www.googleapis.com`, `drive.googleapis.com`).
- **No content inspection**. The extension uploads/downloads file bytes
  verbatim — it does not parse, transmit, summarise, or share your
  notes, conversations, or settings with anyone.
- **No third-party SDKs** for tracking, A/B testing, or ad delivery.

## Data retention and deletion

- To delete synced data: open Google Drive, locate the `ClaudeSync/`
  folder, and remove it. To revoke the extension’s access entirely:
  visit <https://myaccount.google.com/permissions> and remove Claude
  Sync (or your custom OAuth client) from the authorised list.
- To clean up local state: delete `~/.claude-sync/` after uninstalling
  the extension. (A `Claude Sync: Cleanup local data` command may ship
  in a future release.)

## OAuth client

By default Claude Sync uses a bundled "zero-setup" Google OAuth Desktop
client. You can replace it with your own Google Cloud OAuth client at
any time via extension settings (`claudeSync.oauth.useBuiltin`,
`claudeSync.oauth.clientId`, `claudeSync.oauth.clientSecret`) — useful
for organisations that prefer to own the credentials end-to-end.

## Contact

Questions or concerns: open an issue at
<https://github.com/cuongnv126/claude-sync/issues>.
