# Changelog

[🇬🇧 English](CHANGELOG.md) | [🇳🇱 Nederlands](CHANGELOG.nl.md)

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.1]

### Changed

- Raised the minimum required `myskoda` version from 2.17.0 to 2.17.3 (the latest release as of
  this writing) to track upstream fixes. Note: `myskoda` itself carries an upstream end-of-life
  notice for Škoda's older, unofficial API — a future release of this integration will likely
  need to migrate to a client for the new official public API.

## [0.2.0]

### Added

- **Charging location sensors**: a new `sensor.charging_location_profile` shows the name of
  the saved charging location (e.g. "Home") the vehicle is currently matched to, and
  `binary_sensor.vehicle_in_saved_location` reports whether the vehicle is at a saved charging
  location at all. The sensor's value is tied to the binary sensor so it can't keep showing a
  stale location name after the vehicle has driven away.
- **Location address sensor**: `sensor.location_address` shows a human-readable address for
  the vehicle's last known position, built from the live position's address or, if that isn't
  available, the last known parking position — a plain-text complement to the existing
  `device_tracker.vehicle_location`, which continues to be the entity that puts the vehicle on
  the Map dashboard.
- **Rate limit handling**: the coordinator now explicitly detects HTTP 429/430 responses from
  the Škoda Connect API, honors the `Retry-After` header (falling back to a bounded 15
  minute–1 hour pause when it's absent), and backs off for exactly one cycle via Home
  Assistant's native retry mechanism instead of hammering the API again immediately. The same
  condition is now shown as a dedicated, translated "rate limited" error during login and
  reauthentication.

### Changed

- Lowered the minimum configurable polling interval from 1 minute to 15 minutes, and the
  default from 30 to 15 minutes. Fetching one vehicle's full state costs roughly 10–13 separate
  API requests, and the public API enforces a strict per-account quota — a 1-minute interval
  made it trivially easy to get rate limited or even locked out. See the "Notes on the API"
  section in the README for more detail if you have several vehicles on one account.

## [0.1.0] - 2026-08-28

Initial release: a Home Assistant integration for Škoda vehicles built on the official public
MySkoda API, via the [`myskoda`](https://github.com/skodaconnect/myskoda) Python client.

### Added

- UI-only config flow (email/password + optional S-PIN) with reauthentication support, and an
  options flow for the polling interval and a read-only mode.
- `sensor`: battery level, charging power, charging rate, remaining charging time,
  battery/total range, fuel level, AdBlue range, mileage, outside/target temperature, software
  version.
- `binary_sensor`: doors, windows, trunk, bonnet, lights, charging, charging cable plugged in.
- `lock`: central locking (requires S-PIN).
- `device_tracker`: last known vehicle GPS position.
- `climate`: remote air conditioning (on/off, ventilation, target temperature).
- `switch`: window heating, charging, battery care mode, reduced charging current.
- `button`: honk & flash, flash lights, wake up vehicle.
- `number`: AC charge limit.
- Diagnostics download with sensitive data redacted.
- Translations for the config flow, options flow, and entity names in English, Nederlands,
  Deutsch, Français, Čeština and Slovenčina.
