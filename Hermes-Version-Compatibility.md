# Hermes Version Compatibility

Scarf reads Hermes's SQLite database directly and parses CLI output from `hermes status`, `hermes doctor`, `hermes tools`, `hermes sessions`, `hermes gateway`, and `hermes pairing`. It also speaks ACP (`hermes acp`) for chat. Compatibility comes from automatic schema detection plus tolerant parsing.

## Currently targeted

**Scarf 2.0.x targets Hermes v0.10.0** for the ACP `session/fork` / `session/list` / `session/resume` capabilities used by remote chat. The `CLAUDE.md` in the repo declares this as `Targets Hermes v0.9.0 (v2026.4.13)` for the broader feature set; v0.10.0 is the recommended minimum to get every chat capability working.

## Verified versions

| Hermes | Date | Status |
|---|---|---|
| v0.6.0 | 2026-03-30 | Verified |
| v0.7.0 | 2026-04-03 | Verified |
| v0.8.0 | 2026-04-08 | Verified |
| v0.9.0 | 2026-04-13 | Verified |
| v0.10.0 | 2026-04-18 | Verified (recommended for full 2.0 feature support) |

## How compatibility is maintained

**SQLite schema detection.** [`HermesDataService`](Core-Services) probes for v0.7+ columns (`reasoning_tokens`, `actual_cost_usd`, `cost_status`, `billing_provider`) at open time. When absent, the model fields stay nil and the views render placeholders. Older databases keep working; newer columns light up automatically once the database has them.

**Log line format.** Hermes log lines may carry an optional `[session_id]` tag between the level and the logger name. [`HermesLogService.parseLine`](Core-Services) treats the tag as an optional capture group, so older untagged lines still parse.

**ACP capability gates.** Rich Chat checks for `session/list` and `session/resume` support; if Hermes doesn't advertise them, the resume / picker UI degrades gracefully (you can still chat, just with reduced session navigation).

**CLI output parsing.** Where Scarf parses `hermes` CLI output (Health, Tools, Pairing), the parsers tolerate field reordering and unknown lines.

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
_Last updated: 2026-04-20 — Scarf v2.0.1_
