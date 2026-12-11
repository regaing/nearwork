# Changelog

All notable, user-facing changes to the **NearWork desktop app** (and the engine it bundles, published to npm as `@lingxi-agent/core`) are documented in this file. The web console and the hosted services are not covered here.

These entries mirror the release notes shown by the in-app updater, so this file
and the app always tell the same story. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Installers are attached to [Releases](https://github.com/regaing/nearwork/releases).
The app's built-in updater does **not** use this repository — it polls
`nearwork.regaing.com` — so a new version must be published to both places.
A release tag only covers the platforms whose installers are attached to it —
each entry below names them explicitly.

## [Unreleased]

## [1.4.102] - 2026-12-11

Windows build. macOS and Linux are still on 1.4.101.

### Changed

- Balance cards are now always visible, with one-click top-up and upgrade.
- Tool cards now show real execution time — confirmation waits are no longer counted.
- Distill mode is now the default session mode.
- Activated skills stay effective throughout the session.

### Added

- Multi-repository switcher in the source control panel.
- 9 new models added to the model list.

### Fixed

- Layout and typography inheritance in design mockups.
- Sign-in and sign-out now sync instantly to the desktop app.

## [1.4.101] - 2026-12-09

macOS and Linux builds.

### Changed

- Quotas now reset monthly instead of 5-hour / 7-day windows.
- Browser is now its own window.
- Terminal moved to the main window, collapsible.

### Added

- Buy add-on packs right from chat when quota runs out.
- Auto-preview of diagrams, mockups and math in chat.
- Full Git panel in the resource viewer.
- Point at elements in a mockup to have AI edit them.
