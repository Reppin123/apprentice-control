# apprentice-control

Remote control file for the Apprentice macOS app. The app polls
`control.json` once an hour and reads:

- `default.enabled` — global on/off
- `default.min_version` — semver floor; below this, app locks
- `default.message` — broadcast banner string (or `null`)
- `default.check_interval_seconds` — poll cadence (min 60)
- `installs[<install_id>]` — per-install overrides (partial, inherit from `default`)

To revoke a specific install: add their install_id (visible in the
app's About panel via ⌘⌥I) under `installs` with `enabled: false`.

This file is read publicly by every Apprentice install. No secrets here.
