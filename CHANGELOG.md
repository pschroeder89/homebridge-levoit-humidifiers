## [1.23.4] - 2026-Dec-03

### Added

- #121: Superior Studio 450S (`LEH-S451S`) support. Mist is set on the device's own 1-34 scale (`virtualLevel`), so the
  HomeKit slider has full resolution. Child lock and a 30-80% target humidity range are supported, and the device's
  fan-only mode shows as Idle rather than Humidifying.
- Auto Dry switch to turn automatic filter drying on or off (Superior 6000S, Superior Studio 450S, Sprout Humidifier).
  Hide it with `accessories.auto_drying: false`.
- #124: Water Tank Empty contact sensor (all models) and Replace Filter contact sensor (Superior 6000S, Superior Studio
  450S, Sprout Humidifier). Both show Open when they need attention, so they can trigger Home app automations. Hide
  them with `accessories.water_empty: false` and `accessories.filter_replacement: false`. Set the filter threshold
  with `options.filterWarningLevel` (default 10%).

### Changed

- Background polling now pushes updated state to HomeKit, instead of waiting for HomeKit to read it.
- The humidifier's Humidifying / Idle status is now pushed using the same rules HomeKit sees when it reads the status
  (Idle when off, in Manual mode, or once the target humidity is reached). Before, any change made from HomeKit
  pushed Humidifying whenever the device was on.

### Fixed

- Mist and warm mist speeds sent to HomeKit are now limited to 0-100%, preventing "characteristic was supplied illegal
  value" warnings.

## [1.23.3] - 2026-Oct-30

### Fixed

- #120: VeSync login failing with "login temporary auth code expired". VeSync now rejects logins that don't use the
  official VeSync app ID; the plugin was sending a random one on every start. The terminal ID is also now stable across
  restarts, so VeSync no longer treats each restart as a new device login.

## [1.23.2] - 2026-Aug-17

### Fixed

- #119: Plugin failing to start on Homebridge 2.4.0+, which removed `getItemSync()` from HAP storage.

## [1.23.1] - 2026-Jul-17

### Added

- `accessories.child_lock` config toggle to hide the child lock control introduced in 1.23.0. Every other optional
  feature (`mist`, `warm_mist`, `sleep_mode`, `display`, `night_light`, `auto_pro`, `humidity_sensor`) already had
  this; child lock was missing it.

## [1.23.0] - 2026-Jul-17

### Fixed

- AutoPro-off on Superior 6000S was returning to Manual mode instead of Humidity (Smart) mode, inconsistent with how Sleep-off already worked.

### Added

- Sprout Humidifier (`LEH-B381S-*`) device support: power, mode (AutoPro/Sleep/Manual), mist level, target humidity, and display.
- Child lock support for Superior 6000S and Sprout Humidifier, exposed via the Humidifier tile's Lock Physical Controls setting in the Home app.

## [1.22.0] - 2026-Jul-12

### Fixed

- #104: Warm mist wasn't syncing on new-format devices (e.g. LUH-A603S) - both the command payload shape and the background-polling read path were wrong for these devices.
- #102: Target humidity flashed 0% on power-on instead of showing the last known value.
- LV600S mode-string bug: only the newer LUH-A603S uses `"humidity"` as its Auto-equivalent mode; the older LUH-A602S uses plain `"auto"`. Both were incorrectly sent `"humidity"`.
- `yarn lint` was silently skipping most of `src/` (everything under `api/`, `characteristics/`, `utils/`) due to a non-recursive glob.
- CodeQL push/PR scanning was silently disabled - the workflow targeted the nonexistent `master` branch instead of `main`.

### Added

- #106: `options.pollingInterval` config to reduce VeSync polling frequency.
- #99: Superior 6000S's target humidity slider can now reach Humidity (Smart) mode instead of always forcing AutoPro.
- `LEH-S602S-WUS` device support (Superior 6000S variant).
- NeoClassic 450S added to the supported-devices table in the README.

### Changed

- Upgraded `axios` from `0.24.0` to `1.18.1`.
- Enabled `noImplicitAny` and bumped the TypeScript build target to ES2022 (matching the `node >=20.19.0` engine requirement).

## [1.21.0] - 2026-Jul-11

### Added

- #109: NeoClassic 450S (`LUH-N451S-*`) device support: auto mode, 9 mist levels, night light, sleep mode, 30-80% target humidity.

## [1.20.0] - 2026-May-05

Consolidates an extended development cycle (published betas from 1.18.0 through 1.20.0-beta.21 aren't individually
reconstructable from git history).

### Fixed

- #100: Token expiration errors ("the user is not logged in") that made devices unresponsive or caused them to be
  silently removed from HomeKit - tokens are now proactively validated and refreshed before every API call, with
  automatic retry on 401 responses.
- #75: Mist and warm mist sliders showing invalid `validValues` warnings in HomeKit.

### Added

- Auth sessions are cached to disk and restored on restart, reducing unnecessary logins.
- Graceful handling when VeSync's daily API quota is exceeded, instead of failing outright.

### Changed

- All characteristic changes now push to HomeKit immediately instead of waiting for the next poll.
- Turning off the humidifier now resets sleep mode, warm mist, display, night light, and mist level, matching
  physical device behavior.
- Rapid HomeKit slider changes are now debounced (300ms) instead of flooding the VeSync API with requests.
- Sub-services now display proper names ("Humidifier", "Mist", "Sleep Mode", etc.) instead of generic "Fan"/"Switch",
  and user-customized names persist across restarts.
- Substantial internal refactor: split `VeSyncAccessory`'s constructor into focused per-service setup methods, split
  `LV600S` device matching into old/new-format prefixes, extracted shared auth and device-matching helpers.

## [1.17.2] - 2026-Jan-10

### Fixed

- #96: LV600S mode-switching logic now matches by device prefix instead of a hardcoded model string.

## [1.17.1] - 2026-Jan-06

### Added

- #78: Homebridge 2.0 support.

### Changed

- Node 18 is no longer supported (dropped by Homebridge itself as of April 2025) - Node 20 or 22 is required.

## [1.16.0] - 2025-Dec-29

### Fixed

- #89: Login failures for newer VeSync accounts and non-US accounts, caused by upstream VeSync API changes. Country
  Code no longer needs to be configured manually - the correct region is now detected from the API response and the
  login automatically retried with it.

### Added

- Debug mode exposed as a UI config option.
- Auth tokens are now cached across restarts instead of logging in again on every reboot.

### Changed

- Device model matching refactored to use hardware ID prefixes instead of hardcoded full model names, broadening
  support to regional variants without needing to add each one individually.

## [1.15.0] - 2025-Sept-23

### Fixed

- #89: Users outside the US were unable to log in.

### Added

- #86: `LEH-S601S-WUSR` device support.
- #87: `LUH-M101S-WEUR` device support.
