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

## [1.4.202] - 2026-12-14

Windows, macOS and Linux builds.

### Added

- Citation numbers are now unique for the whole conversation: `[K1]`, `[M1]` and `[W1]` from an earlier turn still open the right source, and numbering continues after a restart instead of starting over.

### Fixed

- Memory search and web page results now carry a source line, so their `[M1]` / `[W1]` chips open the original entry or page.
- Official providers now actually save the rerank model, so reranking runs instead of being silently skipped.
- Reranking is no longer cut off after 1.5 seconds; the wait limit is 60 seconds, and genuine failures are reported in the memory overview.

## [1.4.201] - 2026-12-13

Windows, macOS and Linux builds.

### Changed

- Tasks, skills and plugins moved into a "⋯" menu on the primary sidebar, and the session sidebar is now a search box plus a round new-session button.
- Session list can switch between six layouts (classic, chat-list, Telegram, IDE-compact, document, cards) and groups sessions into Today / Yesterday / Earlier.
- Sub-teams are called departments everywhere, both in the UI and in tool parameters.
- Digest mode compresses deeper (35% of the trigger line), so long sessions last longer.
- Checkboxes are drawn in-house, and status messages use high-contrast foreground text.
- Citation chips are plain text again, with a hover preview and a single-row header in the reference panel.

### Added

- **Identity profile (`USER.md`)**: tell the AI who you are once in Settings, and it is injected into every turn — separate from memory, which is retrieved on demand.
- **AI can manage AI teams (`team_manage`)**: 26 actions covering members, roles, models, skills, plugins, departments, approvals and path rules.
- **15 built-in skills**: memory, knowledge base, scheduled tasks, plugins, team orchestration, research, images and audio, SSH and computer use.
- **Knowledge base imports**: PPTX/PPTM, images, audio, video, CSV and saved web pages; imported files keep a local copy, and re-import updates a document in place without changing its ID.
- **Clickable citations**: `[K1]`, `[M1]` and `[W1]` chips open the source in the side panel, and hovering previews the matched passage.
- **Deep search (`lingxi_deep_search`)**: splits a broad question into several queries across the knowledge base, memory and the web, then deduplicates and reranks the results.
- **Rerank model slot**, with the last rerun result shown in the memory overview.
- **New models**: GPT-6.3 Astra, plus embedding, rerank, Whisper and Orpheus models from several providers.
- **MCP resources** are listed on the plugin detail page and readable through `mcp_read_resource`.
- **Commit-message language** setting for AI-generated commit messages.

### Fixed

- Team owner handover now really transfers the role, and a department can no longer be left without an owner by accident.
- `lingxi_ui` no longer reports success for parameters the target does not support.
- Signing in while the app was closed no longer leaves the app on the login page.
- Knowledge-base re-import now overwrites the document in place instead of creating a duplicate.
- Long audio imports no longer fail with `400 upstream rejected request`; segments follow each model's declared limit.
- Plugins that expose URI-named resources no longer break the whole conversation.
- The commit-message box no longer collapses when the side panel is hidden.
- Stopping a large import now kills the transcoder and cancels further billed recognition calls.
- Compression no longer truncates the digest notes when the system prompt is long.
- Rerank failures are logged instead of silently skipped, including DashScope-native deployments.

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
