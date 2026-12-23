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
## [1.4.302] - 2026-12-24

Windows, macOS and Linux builds.

### Added

- **New NW-Flash model from NearWork**: 0.5M context window, aimed at everyday conversations and document summaries — a shorter context per turn means fewer credits for the same task, and lighter on quota than DeepSeek Flash. Longer documents can still use the other 1M models.
- **New model presets from several providers**: `claude-opus-5-6` and `claude-sonnet-5-6` (Anthropic, 1M / 128K), `kimi-k3.2-flash` (Moonshot, 1M), `gpt-6.2-cyber` (OpenAI, 1.05M / 128K) and `qwen3.7-text-embedding` (Alibaba Cloud Model Studio embeddings).

### Fixed

- Enterprise sessions that pick the Automatic (Recommended) model are no longer wrongly told that their plan quota has run out. Long-context sessions request a large output limit, and the server used to reserve quota based on that limit — whenever the estimate exceeded the enterprise balance the request was rejected with "plan quota used up, top up or renew in the provider console". The server now reserves against a capped value without changing the actual output length, and when the enterprise balance is short the desktop app says "Your enterprise balance is insufficient, please ask your enterprise admin to top up" instead of pointing you to the personal console for boost packs.
- Digest mode now hands the warning together with the full tool result to the AI when it detects repeated re-reads, and only stops the turn if the AI keeps re-reading without progress after receiving that warning. Reviewed pages, normal re-checks after edits and new user instructions are no longer cut short by an old warning.
- Fixed digest mode sometimes dropping tool results of the same turn when leaving the mode; when context space runs short only the tool result sent to the model is shortened, while the on-screen history and the original text used for re-reading stay intact.

### Changed

- Digest mode is now action-first: once the information is enough it finishes the next step you already authorised (or reports back when you only asked for research or a plan), and tidying notes is no longer treated as a prerequisite. The tidy-up reminder appears at most 3 times for the same checklist, and a note rejected for being over capacity is not pushed again in the same turn.
- Digest mode's note capacity and tidy-up reminder threshold are now derived from the context window and the output reservation (bigger windows keep more key facts, smaller ones scale down), with a token-level guard so notes never crowd out the input. Copies produced by re-reading tool results can now also be omitted when needed, without touching the original tool results, the on-screen history or re-reading the original text.
- Digest mode compaction keeps more recent verbatim text, and widens the kept space further when the note is empty or near capacity; when an output-truncation retry happens, compaction accounts for the new output reservation and no longer trims saved notes to make room.
- **Plain-language tool confirmation dialogs**: the window now opens with a one-line "What the AI wants to do" (taken from the purpose the AI filled in for the action, otherwise the last paragraph of the turn's reply), followed by the raw command and the expandable full arguments. Risk hints are no longer all red but graded by what the operation does — hard-to-undo operations such as deletes and forced overwrites are marked High risk with the concrete consequence, file rewrites and program runs are marked Medium risk with a reminder to check the content, and purely read-only commands such as `ls`, `git status` and `cat` now run without a dialog under the Normal (ask) mode; commands with pipes, chaining or redirection still ask.

## [1.4.301] - 2026-12-21

Windows, macOS and Linux builds.

### Added

- **Enterprise shared quota now covers more capabilities**: enterprise sessions can now use speech synthesis, speech recognition, embeddings, rerank, image generation / editing, web search, web fetching and OCR (video excluded), routed to the matching personal or enterprise endpoint for the session's account. Enterprise model lists also offer the Automatic token for each slot (fast / thinking / vision / image edit / TTS / ASR).
- **Memory and knowledge base in enterprise sessions**: enterprise sessions are no longer blocked from memory / knowledge base and embedding models; the embedding dropdown in Memory → Settings marks enterprise entries and uses the chosen organization's embedding model directly.

### Fixed

- The transfer progress bar no longer flickers when several remote files are transferred in parallel.
- An empty session can now switch between personal and enterprise model groups in place.
- Desktop links to the web personal center now land on the right page for boost packs and plan upgrades.

## [1.4.203] - 2026-12-19

Windows, macOS and Linux builds.

### Added

- **Enterprise shared quota in the desktop app**: once you are added to an organization, Settings → Model Providers shows an entry named after it, tagged with an Organization badge. Its model list comes from the chat models the admin authorised for members (fast / thinking / vision / image slots and the Automatic token are filled in for you), so you spend the shared quota right away. Only chat is covered for now — speech, embeddings and rerank say so explicitly instead of quietly falling back to your personal quota.
- **Several model setups per organization**: add as many separately named provider entries for the same organization as you like (e.g. a cheap one for daily use and a reasoning one for planning); each keeps its own slot models and all draw on the shared quota. Personal subscription entries can also be created from the same place.
- **Turn off model thinking right in the chat input**: for OpenAI-compatible models that are not known to always / never think, a "Off" checkbox appears next to the reasoning depth slider. The choice is remembered per session and saved before sending; switching providers or models temporarily disables it and rolls back with a hint if syncing fails.
- **Sub-tasks can resume and summarise partial results**: when a sub-task runs out of turns or nears its deadline, it gets a limited continuation within budget, and the summary keeps whatever was already produced (discarding invalid results such as non-zero exits and dry runs) instead of losing the whole result.
- **New model presets for several providers**: deepseek-v4.1-flash-1214 (relay only), gpt-6-cyber, qwen4-35b-a3b, glm-5.3-flashx-legal, doubao-seed-2-2-turbo and more.

### Fixed

- Notifications from the previous account no longer pop back into the UI after signing in again or switching accounts.
- Models such as MiniMax-M4 now match their preset context and thinking rules regardless of letter case.
- Official model requests always go to the matching personal or organization endpoint; a custom base URL or redirect can no longer change where official credentials are sent.
- A reply interrupted mid-stream (e.g. a gateway `stream_read_error`) is retried automatically, and the retried text is no longer duplicated.
- Organization entries you can no longer use (removed from the organization, or signed in as someone else) stay in the list marked as unavailable instead of being deleted, and are restored automatically when access comes back.
- Organization model authorisation is tracked per provider, so identically named models on two upstreams are no longer mixed up.
- A digest context note that exceeds the limit is rejected as a whole instead of being silently truncated — the note and `covers` stay untouched.
- A message you wrote that starts with "[Context Note]" is no longer swallowed as an internal note.
- Leaving digest mode restores placeholder tool results from the history and carries the note over as a handover summary, from the mode switcher, slash command or the model itself alike.
- Old sessions are no longer restored or sent under a different account or organization: each session pins its account and scope, and sessions from another account are hidden and isolated on disk.
- Signing in as another account while the app is running clears the previous account's sessions from the window and reloads the new account's sessions from disk.
- Requests and background updates started under a previous sign-in (history restore, transcription, team runs, queue continuation) are dropped when the account generation has changed.
- If writing the final message fails, the streamed draft is kept instead of being cleared.
- Sending is blocked the instant an account switch begins, and in-flight requests are settled before old tasks are cancelled.
- Queued messages no longer continue into a new account after a switch.
- Sessions created before this upgrade are claimed once for the current account on startup, so their history is visible again.
- A brand-new empty session survives an immediate restart, and IM channel sessions can be continued normally.
- Sub-tasks with a soft turn target no longer waste the last turn on the summary step.
- Explicitly turning thinking off no longer silently reverts to the default when the server's candidate pool changes.
- Rapidly switching models in the input box is now serialised, and a failed provider config save is reported instead of treated as success.

### Changed

- **Drag files straight into the attachment bar and send files-only**: dropping files on the chat area attaches them right away and focuses the input, with no popup interrupting you; messages can also be sent with attachments and no text.
- **Digest mode is cheaper**: `context_note` now submits only new facts since the last note and the engine appends them, instead of resending the whole note every time.
- Digest mode no longer trims what was written earlier in the same turn, and notes are no longer counted twice during compression.
- The Invite Friends button was removed from the title bar; it stays available in the user menu at the bottom left.
- The left sidebar's top search bar now lines up with the toolbar and right panel headers.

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
