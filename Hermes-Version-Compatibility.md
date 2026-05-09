# Hermes Version Compatibility

Scarf reads Hermes's SQLite database directly and parses CLI output from `hermes status`, `hermes doctor`, `hermes tools`, `hermes sessions`, `hermes gateway`, and `hermes pairing`. It also speaks ACP (`hermes acp`) for chat. Compatibility comes from automatic schema detection plus tolerant parsing.

## Currently targeted

**Scarf 2.8+ targets Hermes v0.13.0 (v2026.5.7)**, bumped from Scarf 2.7.5's v0.12.0 target. v0.13.0 ("The Tenacity Release") is the recommended minimum to get every v2.8+ feature lit up: **Persistent Goals** (`/goal <text>` — locks the agent on a target across turns; surfaced as a chat-header pill) need v0.13's checkpoints v2 single-store rewrite, **ACP `/queue`** needs the new slash command added to the ACP adapter, **Kanban v0.13 diagnostics + recovery UX** (hallucination-gate verify/reject for worker-created cards, generic diagnostics engine, per-task `max_retries`, multiline title input, auto-block reasons, darwin zombie detection) needs the new fields on `kanban show --json`, **Curator archive + prune** needs the new `archive` / `prune` / `list-archived` subcommands plus the synchronous `run` blocking behavior, **Google Chat as the 20th gateway platform** needs Hermes's platform-plugin migration plus the `gateway.platforms.google-chat.*` config namespace, **cross-platform allowlists** (`allowed_channels` / `allowed_chats` / `allowed_rooms`) need the v0.13 gateway YAML schema additions, **MCP SSE transport** needs the new `transport: sse` discriminator + `sse_read_timeout`, **Cron `--no-agent` watchdog mode** needs the new flag on `hermes cron create/update`, **Web Tools per-capability backends** (search vs extract split, SearXNG joining as search-only) need the v0.13 split keys, **Profiles `--no-skills`** needs the new flag on `hermes profile create`, the **5 new models** (deepseek-v4-pro, grok-4.3, owl-alpha, hy3-preview, arcee/trinity-large-thinking) need their entries in `models_dev_cache.json` plus the v0.13 catalog refresh, `image_gen.model` needs Hermes to actually honor the key (pre-v0.13 advertised it but ignored), `display.language` static-message translation (zh / ja / de / es / fr / uk / tr) needs the v0.13 i18n surface, and **xAI Custom Voices** needs the new voice-cloning support in the xAI TTS provider. Every one of these surfaces is **capability-gated** through `HermesCapabilities` — 22 new flags on v0.13 plus the `isV013OrLater` convenience predicate. On a v0.12 host, Scarf 2.8.x renders the v2.7.5 surface byte-identical, and the v0.13 affordances are hidden.

The v0.12.0 baseline still applies: autonomous Curator, multimodal ACP image content blocks, 5 v0.12-era providers (GMI Cloud / Azure AI Foundry / LM Studio first-class / MiniMax OAuth / Tencent TokenHub), Microsoft Teams + Yuanbao gateways, Kanban CLI, Skills URL install / reload / OFF pill, cron `--workdir`, `auxiliary.curator`, prompt-cache TTL, redaction toggle, runtime metadata footer, Piper TTS, Vercel terminal. The v0.11 / v0.10 baselines still apply too — `/steer`, `messages.reasoning_content` / `sessions.api_call_count` columns, SKILL.md frontmatter chips, `hermes memory reset`, Tool Gateway / Nous Portal subscription routing all continue to work.

## Verified versions

| Hermes | Date | Status |
|---|---|---|
| v0.6.0 | 2026-03-30 | Verified |
| v0.7.0 | 2026-04-03 | Verified |
| v0.8.0 | 2026-04-08 | Verified |
| v0.9.0 | 2026-04-13 | Verified |
| v0.10.0 | 2026-04-16 | Verified (Tool Gateway introduced) |
| v0.11.0 | 2026-04-23 | Verified |
| v0.12.0 | 2026-04-30 | Verified (Curator, multimodal ACP, 5 new providers, Teams + Yuanbao, Kanban — read-only list in v2.6, full read/write board with per-project tenants in v2.7.5, Skills URL install / disable / curator pin, cron --workdir, auxiliary.curator, prompt_caching.cache_ttl, redaction toggle, runtime metadata footer, Piper TTS, Vercel terminal) |
| v0.13.0 | 2026-05-07 | **Verified — current target** (Persistent Goals + `/goal` slash command, ACP `/queue`, Kanban hallucination gate + diagnostics engine + per-task max_retries + multiline title + auto-block reasons + darwin zombie detection, Curator archive + prune + list-archived + synchronous `run`, Google Chat as 20th platform, cross-platform allowlists + busy_ack_enabled + gateway_restart_notification + slash-command auto-delete TTL, `hermes gateway list` cross-profile digest, MCP SSE transport, Cron --no-agent watchdog mode, Web Tools per-capability backends, Profiles --no-skills, 5 new models, image_gen.model, OpenRouter response caching, context compression count, /new \<name\>, display.language i18n, xAI Custom Voices) |

## How compatibility is maintained

**SQLite schema detection.** [`HermesDataService`](Core-Services) probes for v0.7+ columns (`reasoning_tokens`, `actual_cost_usd`, `cost_status`, `billing_provider`) and v0.11+ columns (`sessions.api_call_count`, `messages.reasoning_content`) at open time. The v0.11 flag (`hasV011Schema`) only flips true when both new columns are present — partial-migration DBs (sessions migrated, messages not yet) stay on the v0.7 path to avoid runtime "no such column" errors. When absent, model fields stay nil/0 and the views render placeholders. Older databases keep working; newer columns light up automatically once the database has them.

**Log line format.** Hermes log lines may carry an optional `[session_id]` tag between the level and the logger name. [`HermesLogService.parseLine`](Core-Services) treats the tag as an optional capture group, so older untagged lines still parse.

**ACP capability gates.** Rich Chat checks for `session/list` and `session/resume` support; if Hermes doesn't advertise them, the resume / picker UI degrades gracefully (you can still chat, just with reduced session navigation).

**CLI output parsing.** Where Scarf parses `hermes` CLI output (Health, Tools, Pairing), the parsers tolerate field reordering and unknown lines.

**HERMES_OVERLAYS mirror.** [`ModelCatalogService.overlayOnlyProviders`](Core-Services) mirrors the 6 overlay-only entries from `hermes-agent/hermes_cli/providers.py` (Nous Portal, OpenAI Codex, Qwen OAuth, Google Gemini CLI, GitHub Copilot ACP, Arcee). When Hermes adds a new overlay-only provider, Scarf needs a release to surface it in the picker — but existing overlays silently pick up base-URL and auth-type refinements without a Scarf release, because only the identity is mirrored, not the full overlay struct.

**Device-code OAuth flow (v0.10.0+).** Nous Portal sign-in goes through `hermes auth add nous --no-browser` as a subprocess (see [`NousAuthFlow`](Core-Services)). Scarf regex-extracts the device-code block from stdout and auto-opens the verification URL via `NSWorkspace`. On success, it re-reads `~/.hermes/auth.json` to confirm `providers.nous.access_token` landed. Any change to Hermes's `To continue: / 1. Open: / 2. If prompted, enter code:` output shape would break the parser — low-risk because it's been stable across v0.9 and v0.10, but worth a smoke test on future Hermes releases.

**iOS exec channel — non-interactive PATH (v2.5+).** `CitadelServerTransport` runs commands over Citadel's raw exec channel which doesn't source the user's shell rc files, so non-interactive sessions land with a stripped PATH (typically `/usr/bin:/bin`). pipx installs `hermes` at `~/.local/bin/hermes`, and many sub-tools (git, curl, python) live in homebrew prefixes that the remote sshd would otherwise add via login-shell init. Mac's OpenSSH sshd handles this transparently; Citadel does not. v2.5 inline-prepends `PATH="$HOME/.local/bin:/opt/homebrew/bin:/usr/local/bin:$PATH"` on every iOS-routed `runProcess` so bare `hermes` resolves AND any subprocess it spawns can still find its tools. If you install `hermes` at an unusual path on a remote host (custom virtualenv, system-managed install dir), set the **Hermes binary hint** field when adding the server to point at the absolute path.

**iOS exec output capture (v2.5+).** Citadel's `executeCommand` API throws `CommandFailed` on any non-zero exit and *discards* the captured stdout buffer in the throw path. `hermes skills browse` happens to print its full table and *then* exit non-zero on some hosts — pre-2.5 iOS got nothing while Mac (Foundation `Process`) got the full table with `exitCode=1`. v2.5 drives `executeCommandStream` directly, drains stdout + stderr regardless of outcome, and recovers the exit code from the `CommandFailed` catch — feature parity with Mac for any Hermes command that emits useful output before exiting non-zero.

## v0.11 CLIs not yet adopted

Hermes v0.11 added a handful of new top-level CLIs Scarf doesn't yet drive directly: `hermes plugins`, `hermes webhook`, `hermes insights`, `hermes logs`, `hermes dashboard`, `hermes completion`. Scarf still reads the underlying files (`~/.hermes/plugins/`, `~/.hermes/webhooks/`, etc.) directly today, which keeps working. Switching to the canonical CLIs is forward-compatible work for v2.6+.

**`hermes memory reset`** is surfaced as the **Reset memory…** toolbar action on Memory views (Mac + iOS) with a destructive-confirmation dialog.

**`hermes profile`** is half-adopted as of v2.5.1. Scarf doesn't yet drive `hermes profile create / use / delete` from in-app UI (still file-based, still local for now), BUT Scarf v2.5.1+ **respects the active profile** by reading `~/.hermes/active_profile` at path-resolution time via [`HermesProfileResolver`](Core-Services). So `hermes profile use coder` on the host followed by a Scarf relaunch correctly reads `~/.hermes/profiles/coder/state.db`, `config.yaml`, sessions, memory, cron, etc. See [Projects & Profiles](Projects-and-Profiles) for the full profile model. In-app profile switching (writing `active_profile` from a UI control) is a separate v2.6+ feature — handling running ACP processes through a profile switch is more involved than just flipping a file.

## What breaks across major Hermes versions

If Hermes ships a major release that changes:

- **Database schema** — columns dropped, table renames — Scarf may need a release. Expected to be infrequent and called out in Hermes release notes.
- **ACP method names or message shapes** — chat would break. Scarf would ship an update with the new methods supported alongside the old.
- **CLI output format** — Health / Tools / Pairing would degrade. Often Scarf can ship a parser update independently.

When in doubt, check the [Health](Gateway-Cron-Health-Logs) view for compatibility warnings (Scarf surfaces the Hermes version it sees and flags mismatches with what it was tested against).

## Reporting a compatibility issue

If a new Hermes release breaks something in Scarf, please file an issue including:

- Output of `hermes --version`.
- Scarf version (Settings → General → About).
- The specific view that's broken and what's wrong.
- The relevant log snippet from `~/.hermes/logs/errors.log` (filter sensitive content first).

---
_Last updated: 2026-04-27 — Scarf v2.5.1 + Hermes v0.11.0 (active_profile awareness)_
