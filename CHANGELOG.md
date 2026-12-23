# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The repository has no GitHub releases. Version 1.0.0 is the license change recorded in
[CITATION.cff](CITATION.cff). Earlier sections are dated from commit history.

## [Unreleased]

README and documentation brought in line with the other public Airuxn repos: centered
project page, docs index, and this changelog.

### Added

- README demo: `docs/images/ui_walkthrough.webp` / `ui_walkthrough.mp4`, a recording of the
  tkinter window (preflight tiles, paths, build log). No APK was built during the recording.

### Fixed

- Preflight results and build-log updates are applied on the Tk main thread. Worker threads
  only enqueue the callback, so Node / Android / EAS results reach the tiles.

## [1.0.0] - 2026-12-15

### Changed

- License: [Apache-2.0](LICENSE) with [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff).
  Commercial use and forks allowed; keep attribution when redistributing.

## [2026-11-09]

### Changed

- Ruff requirement raised from `>=0.16.1` to `>=0.16.10`.

## [2026-10-07]

### Fixed

- Preflight tiles call `builder_core` checks instead of missing Tk methods.
- Choosing `apps/` or a monorepo root resolves `apps/mobile` or `mobile` when that folder
  contains `eas.json`.
- Node, Android, and EAS checks run off the UI thread so the window stays responsive.

## [2026-08-10]

### Changed

- GitHub Actions and Ruff dependency updates.

## [2026-08-08]

### Added

- Codecov, helper tests, and a coverage scope that excludes the tkinter window.

## [2026-08-07]

### Added

- Initial public release: tkinter GUI, local EAS preview builds, preflight tiles, and
  named APK plus log export.
