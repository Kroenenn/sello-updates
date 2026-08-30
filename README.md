# notarydesk-updates

Update manifest for [NotaryDesk](https://github.com/Kroenenn/notarydesk) — a
local-first desktop app for a notary practice. See that repo's `ROADMAP.md`
(section 6) for the full design.

This repo holds exactly one file that matters: `version.json`. It's public
and unauthenticated on purpose — checking for a new version must never
depend on the licensing backend's uptime (a separate, private service; see
`notarydesk-licenses` and `notarydesk-license-server`).

## `version.json`

```json
{
  "version": "1.0.0",
  "released_at": "2026-08-30",
  "notes": "Initial release.",
  "download_url": "https://github.com/Kroenenn/notarydesk/releases/latest"
}
```

- `version` — semantic version (`MAJOR.MINOR.PATCH`), compared against the
  running app's own version.
- `released_at` — ISO date, informational only.
- `notes` — one line shown alongside the "new version available" prompt.
- `download_url` — where the installer for that version can be downloaded.

## Releasing a new version

1. Build the new installer (`desktop/build.py` in the main repo) and attach
   it to a GitHub Release on `notarydesk` (or wherever it's actually hosted).
2. Bump `version` here, update `released_at`/`notes`/`download_url`, and
   commit directly to `main`.
3. Nothing else to do — the app polls this file's raw content on every
   launch and prompts the user if its version is newer than the one
   installed.
