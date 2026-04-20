# Hermes Paths

Canonical layout of `~/.hermes/`. Scarf reads these paths through `HermesPathSet` (`Core/Models/HermesPathSet.swift`). Updates here should also be mirrored to the **Key Paths** block in `CLAUDE.md` in the main repo.

| Path | What lives here | Scarf access |
|---|---|---|
| `~/.hermes/` | Hermes home | read-only base |
| `~/.hermes/state.db` | SQLite (WAL mode) — sessions, messages, activity, costs | **read-only**, never written |
| `~/.hermes/config.yaml` | Hermes runtime config (platforms, models, LLM settings, ~60 fields) | read + write (via Settings) |
| `~/.hermes/.env` | Secrets and env vars referenced by `config.yaml` | read + write (preserves comments + blanks) |
| `~/.hermes/memories/MEMORY.md` | Hermes's project/topic memory | read + write |
| `~/.hermes/memories/USER.md` | Hermes's user memory | read + write |
| `~/.hermes/sessions/session_*.json` | Session metadata files | read-only |
| `~/.hermes/cron/jobs.json` | Scheduled job definitions | read + write |
| `~/.hermes/logs/agent.log` | Agent log (per-session tagged) | read-only, tail |
| `~/.hermes/logs/errors.log` | Error log | read-only, tail |
| `~/.hermes/logs/gateway.log` | Messaging-gateway log | read-only, tail |
| `~/.hermes/skills/` | Installed skills | read + write (install/update/uninstall) |
| `~/.hermes/plugins/` | Installed plugins (cloned from Git URLs) | read + write |
| `~/.hermes/personalities/` | Personalities + their `SOUL.md` | read + write |
| `~/.hermes/profiles/` | Isolated Hermes instances | read + write |

## ACP

Chat does not go through the filesystem. It is a subprocess: `hermes acp` (local) or `ssh -T host -- hermes acp` (remote), with JSON-RPC over stdio. See [ACP Subprocess](ACP-Subprocess).

## Mac-side caches

| Path | What lives here |
|---|---|
| `~/Library/Caches/scarf/snapshots/<server-id>/` | Atomic `state.db` snapshots pulled from remote servers via `sqlite3 .backup` |
| `/tmp/scarf-ssh-<uid>/` | SSH ControlMaster sockets (per-host `%C` hash). Mode 0700; per-uid suffix isolates between local users. Lives under `/tmp` to stay within macOS' 104-byte Unix domain socket path limit. |
| `~/Library/Preferences/com.scarf.app.plist` | App preferences + the server registry |

## Log line format

Hermes log lines may carry an optional `[session_id]` tag between the level and the logger name. `HermesLogService.parseLine` treats the session tag as an optional capture group, so older untagged lines still parse correctly.

---
_Last updated: 2026-04-20 — Scarf v2.0.2_
