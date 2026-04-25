# Memory & Skills

Two adjacent sidebar items both deal with what Hermes knows. **Memory** is the per-conversation and per-user notes Hermes keeps about you. **Skills** are reusable capabilities you've installed.

## Memory

Live editor for Hermes's two memory files:

- `~/.hermes/memories/MEMORY.md` — project / topic memory.
- `~/.hermes/memories/USER.md` — user memory (preferences, role, recurring context).

**What you get:**

- Side-by-side edit + render with markdown preview (Mac); single-pane editor with a "Saved" pill that survives keyboard dismissal + a Revert button (iOS).
- **Live refresh** — when Hermes (or you) updates the file from outside, the view reloads via `HermesFileWatcher`.
- **Profile awareness** — if you have multiple Hermes profiles, the picker switches between their memory files.
- **External provider awareness** — when `memory_provider` in `config.yaml` is set to a service like Honcho or Supermemory, the view tells you so and links to the provider's docs.
- **Reset memory** _(v2.5+)_ — toolbar button on Mac + iOS Memory views that runs `hermes memory reset --yes` and refreshes the on-screen content. Destructive-confirmation dialog before the call lands. Surfaces stderr in an alert on failure.

Edits are written through `ServerContext.writeText` — local: atomic temp + swap; remote (Mac): `scp` + remote `mv`; remote (iOS): SFTP write via Citadel. See [Transport Layer](Transport-Layer).

## Skills

Browse and manage Hermes skills:

- **Installed** — every skill under `~/.hermes/skills/`, grouped by category, with a file content viewer and required-config warnings (skill says it needs `OPENAI_API_KEY` in `.env`? It tells you).
- **Hub** — search the registry catalog (official, skills.sh, well-known, GitHub, ClawHub, LobeHub). Install, check for updates, uninstall.

Operations are wrappers around the `hermes skills` CLI invoked via `context.runHermes(...)`, so they work identically against local and remote servers.

### v2.5 additions

- **SKILL.md frontmatter chips.** Hermes v0.11 SKILL.md files carry richer YAML frontmatter (`allowed_tools`, `related_skills`, `dependencies`). Scarf parses it on both platforms and renders chip rows in the skill detail view. Old skills without these fields stay nil and the rows hide themselves.
- **"What's New" pill.** Per-server snapshot of `[skillId: signature]` (file count + sorted file names). When the snapshot changes between visits, both Skills views render a tinted pill at the top: "2 new, 4 updated since you last looked." Tap **Mark as seen** to update the snapshot. First-time loads silently prime so users don't see "everything is new!" noise on a fresh install. Backed by [`SkillSnapshotService`](Core-Services).
- **`design-md` skill prereq banner.** The `design-md` skill needs `npx` (Node.js 18+) on the host. New `SkillPrereqService.probe(binary:)` runs `which npx` over the transport when you open the skill detail; on miss, both Mac and iOS render a yellow banner with a per-OS install hint.
- **Spotify OAuth sheet.** The `spotify` skill needs OAuth via `hermes auth spotify`. Mac ships a dedicated Sign-in sheet (mirroring the v2.3 Nous Portal pattern): runs the subprocess, regex-detects the `accounts.spotify.com/authorize?...` URL, auto-opens it in your browser, polls `~/.hermes/auth.json` after subprocess exit to confirm the token landed. Five-state machine (starting → waiting → verifying → success / failure) with retry. iOS surfaces a documentation row noting OAuth needs to happen from Mac or a shell — phone OAuth flows are their own UX problem.

## Related pages

- [Hermes Paths](Hermes-Paths) for the underlying file layout.
- [Personalities](Platforms-Personalities-QuickCommands) for `SOUL.md` editing — closely related to memory but tied to a personality, not a profile.
- [Settings — Memory tab](Gateway-Cron-Health-Logs) for `memory_enabled`, `memory_char_limit`, `memory_provider`.

---
_Last updated: 2026-04-25 — Scarf v2.5.0 (memory reset, frontmatter chips, "What's New" pill, design-md/spotify prereqs)_
