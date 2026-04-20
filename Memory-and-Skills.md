# Memory & Skills

Two adjacent sidebar items both deal with what Hermes knows. **Memory** is the per-conversation and per-user notes Hermes keeps about you. **Skills** are reusable capabilities you've installed.

## Memory

Live editor for Hermes's two memory files:

- `~/.hermes/memories/MEMORY.md` — project / topic memory.
- `~/.hermes/memories/USER.md` — user memory (preferences, role, recurring context).

**What you get:**

- Side-by-side edit + render with markdown preview.
- **Live refresh** — when Hermes (or you) updates the file from outside, the view reloads via `HermesFileWatcher`.
- **Profile awareness** — if you have multiple Hermes profiles, the picker switches between their memory files.
- **External provider awareness** — when `memory_provider` in `config.yaml` is set to a service like Honcho or Supermemory, the view tells you so and links to the provider's docs.

Edits are written through `ServerContext.writeText` — local: atomic temp + swap; remote: scp + remote `mv`. See [Transport Layer](Transport-Layer).

## Skills

Browse and manage Hermes skills:

- **Installed** — every skill under `~/.hermes/skills/`, grouped by category, with a file content viewer and required-config warnings (skill says it needs `OPENAI_API_KEY` in `.env`? It tells you).
- **Hub** — search the registry catalog (official, skills.sh, well-known, GitHub, ClawHub, LobeHub). Install, check for updates, uninstall.

Operations are wrappers around the `hermes skills` CLI invoked via `context.runHermes(...)`, so they work identically against local and remote servers.

## Related pages

- [Hermes Paths](Hermes-Paths) for the underlying file layout.
- [Personalities](Platforms-Personalities-QuickCommands) for `SOUL.md` editing — closely related to memory but tied to a personality, not a profile.
- [Settings — Memory tab](Gateway-Cron-Health-Logs) for `memory_enabled`, `memory_char_limit`, `memory_provider`.

---
_Last updated: 2026-04-20 — Scarf v2.0.1_
