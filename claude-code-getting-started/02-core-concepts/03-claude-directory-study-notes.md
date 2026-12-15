# Explore the .claude Directory — Study Notes

> **Source:** [Explore the .claude directory – Claude Code Docs](https://code.claude.com/docs/en/claude-directory)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What `.claude` is
`.claude` is the folder for Claude Code configuration: instructions, settings, skills, subagents and more. The page has an interactive file-tree explorer (not captured in text) plus reference tables.

### Not shown in the explorer
- `managed-settings.json`: an OS-specific system path. Enterprise settings you can't override (with narrow exceptions).
- `CLAUDE.local.md`: private project preferences at the repo root. You create it yourself and gitignore it.
- `AGENTS.md`: cross-agent instructions that can load instead of CLAUDE.md.
- `~/.claude/plugins`: marketplaces, installed versions, `installed_plugins.json`, and synced plugins (`synced/`). Link-mode command sources need v2.1.229+.

### Locations
A project `.claude/` applies to one repo; commit most of it. `~/.claude` (`%USERPROFILE%\.claude` on Windows) applies to all projects. An environment variable (`CLAUDE_CONFIG_DIR`, named later on the page) can relocate personal config.

### Choose the right file
Context → `CLAUDE.md`. Allow/block tools → `settings.json` permissions or hooks. Env vars → `settings.json` `env`. Personal overrides → `settings.local.json`. `/name` capability → `skills/<name>/SKILL.md`. Subagent → `agents/*.md`. Orchestration → `workflows/*.js`. MCP → `.mcp.json` (project only). Response format → `output-styles/*.md`.

### File reference highlights
Also: `rules/*.md` (path-gated), `.worktreeinclude` (gitignored files copied into new worktrees), `commands/*.md` (single-file skills), `agent-memory/<name>/` (subagent memory), `~/.claude.json` (app state, account, personal MCP; created on first session, not by `--version`/`--help`), `projects/<project>/memory/` (auto memory), `keybindings.json`, `themes/*.json`. Overrides: managed settings > CLI flags (e.g. `--permission-mode`, `--settings`) > settings files. Some env vars win over their matching setting.

### Frontmatter
Skills have the most fields (e.g. `description`, `when_to_use`, `disable-model-invocation`, `allowed-tools`, `context`, `paths`). Commands use the skill fields except `name` and `paths`. Agents have fields such as `tools`, `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `isolation`, `omitClaudeMd`. Output styles: `name`, `description`, `keep-coding-instructions`, `force-for-plugin`. Rules: only `paths`.

### Application data
`~/.claude` also stores runtime data as **plaintext**. Transcripts can include file contents, command output, pastes, the system prompt, tool definitions and loaded CLAUDE.md.

**Auto-cleaned** after `cleanupPeriodDays` (default 30, minimum 1): transcripts and their set-aside copies, subagent transcripts, spilled tool results, MCP task state, `file-history/` (last 100 checkpoints), `plans/`, `debug/`, `child-logs/`, `paste-cache/`, the legacy `image-cache/`, `uploads/`, `dev-mods/`, `session-env/`, `tasks/`, `shell-snapshots/` (also removed on clean exit), `backups/` (5 newest), feedback bundles and drafts, `usage-data/`, `.trash/` folders, plugin set-asides, `plugins/mcpb/`, and the legacy `todos/ statsig/ logs/`.

**Special rules:** `sessions/` is removed on exit. Auto memory files are never swept (the folder goes only if it stays empty for the whole period; there was a bug before v2.1.228). Desktop/Cowork transcripts are kept at any age unless `desktopSessionCleanupPeriodDays` is set (v2.1.248+). The sweep is skipped in `--bare` mode or when settings can't be read.

**Scratchpad:** a per-session temp folder Claude can use without prompts (`/tmp/claude-<uid>/`, `%TEMP%\claude\`, etc.). It needs a claude.ai login on the Anthropic API with artifacts enabled. The OS may clear it.

**Kept until you delete:** `history.jsonl`, `stats-cache.json`, `remote-settings.json`, `cache/changelog.md`, `policy-limits.json`, and so on. Keep `.credentials.json`, `agent-memory/`, `jobs/`, `daemon/`.

### Privacy and clearing
There is no encryption at rest. To reduce exposure: lower `cleanupPeriodDays`, set `CLAUDE_CODE_SKIP_PROMPT_HISTORY`, use `--no-session-persistence` with `-p`, and deny reads of credential files. `claude purge <path>` deletes one project's transcripts, memory, tasks, debug logs, file history, history lines and its `~/.claude.json` entry. Options: `--dry-run`, `--yes`, `--all`, `-i`. It used to be `claude project purge` (before v2.1.288). It doesn't touch `shell-snapshots/`, `backups/`, temp images or heap snapshots. Never delete `~/.claude.json`, `~/.claude/settings.json` or `~/.claude/plugins/`.

> ⚠️ **Source notes:** the environment variable for relocating config is left blank in the "Directory locations" section but named `CLAUDE_CONFIG_DIR` elsewhere. Several retention-setting names are blank in the captured text (e.g. "older than ,", "setting  fails"). Path lists run together (e.g. `CLAUDE.md.mcp.json`). The note on failed purges mentions v2.1.339, a later version than the other references.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `.claude/` (project) | Repo-level config folder, mostly committed | The class toy box |
| 2 | `~/.claude` (global) | User-level config for all projects | Your own toy box at home |
| 3 | `CLAUDE_CONFIG_DIR` | Env var to relocate personal config | Moving your toy box |
| 4 | `managed-settings.json` | Org-enforced settings at a system path | The principal's rulebook |
| 5 | `CLAUDE.local.md` | Private, gitignored project notes | A secret diary page |
| 6 | `AGENTS.md` | Agent-neutral instructions | A note for any helper |
| 7 | `settings.json` | Permissions, hooks, env, model defaults | The control panel |
| 8 | `settings.local.json` | Personal, gitignored overrides | Your own settings sticker |
| 9 | `.mcp.json` | Team-shared MCP servers (project only) | The class phone book |
| 10 | `.worktreeinclude` | Gitignored files copied to new worktrees | Pack these in every new bag |
| 11 | `skills/<name>/SKILL.md` | Skill definition | A recipe card in its own folder |
| 12 | `commands/*.md` | Single-file skills | A recipe on one sheet |
| 13 | `agents/*.md` | Subagent definitions | Helper job descriptions |
| 14 | `workflows/*.js` | Saved dynamic workflow scripts | A play the team can rerun |
| 15 | `output-styles/*.md` | Custom response styles | Costume closet |
| 16 | `rules/*.md` | Topic rules, `paths`-gated | Room-specific rules |
| 17 | `agent-memory/` | Persistent subagent memory | Helpers' diaries |
| 18 | `~/.claude.json` | App state, account, personal MCP | Your ID card and preferences |
| 19 | Auto memory dir | `projects/<project>/memory/` | Claude's per-project diary |
| 20 | Override order | Managed > CLI flags > settings files | Principal > teacher > you |
| 21 | Frontmatter | YAML header configuring a file | The label on the jar |
| 22 | Application data | Runtime files Claude writes | Leftover crumbs from playtime |
| 23 | Plaintext transcripts | Unencrypted session logs | A diary without a lock |
| 24 | `cleanupPeriodDays` | Retention age for the sweep (default 30) | When old crumbs get swept |
| 25 | Retention sweep | Automatic age-based deletion | The cleaning robot |
| 26 | `file-history/` | Pre-edit snapshots for checkpoints | Photos before changes |
| 27 | `desktopSessionCleanupPeriodDays` | Age limit for Desktop/Cowork transcripts | A separate timer for the desktop toys |
| 28 | Bare mode | `-p --bare` skips the sweep | Robot day off |
| 29 | Scratchpad | Per-session temp folder, no prompts | A scribble pad by the desk |
| 30 | `history.jsonl` | Typed prompts for up-arrow and Ctrl+R | Your list of things you said |
| 31 | `.credentials.json` | Login credentials, keep it | Your house key |
| 32 | `CLAUDE_CODE_SKIP_PROMPT_HISTORY` | Don't write transcripts/history | Turn off the tape recorder |
| 33 | `claude purge` | Delete one project's local state | Empty one toy box |
| 34 | `--dry-run` | Preview a purge | Look before you throw |

## Frameworks and mental models

**1. Two scopes**
```
~/.claude/      → me, every project
<repo>/.claude/ → this project, shared via git
CLAUDE.local.md / settings.local.json → me, this project, not committed
```

**2. "I want to…" → file**

| Goal | File |
|---|---|
| Teach conventions | CLAUDE.md |
| Allow/deny tools | settings.json |
| New `/command` | skills/<name>/SKILL.md |
| Specialist helper | agents/*.md |
| External tools | .mcp.json |
| Answer format | output-styles/*.md |

**3. Override stack (top wins)**
```
Managed settings
  └ CLI flags (--settings, --permission-mode)
      └ settings.local.json / settings.json (project) / user settings
```
(Some env vars beat their matching setting; check each one.)

**4. Data lifecycle buckets**

| Bucket | Examples |
|---|---|
| Swept by age | transcripts, file-history, plans, debug |
| Own rule | sessions/, auto memory, Desktop transcripts |
| Kept until deleted | history.jsonl, stats-cache.json |
| Must keep | .credentials.json, agent-memory/, jobs/, daemon/ |
| Never delete | ~/.claude.json, settings.json, plugins/ |

**5. Privacy hardening checklist**: lower `cleanupPeriodDays` → set Desktop retention → `CLAUDE_CODE_SKIP_PROMPT_HISTORY` / `--no-session-persistence` → deny credential reads → `claude purge`.

**6. Purge flow**: `claude purge <path> --dry-run` → review plan → `claude purge <path>` → answer `y` (or `--yes` in scripts).

## Short quotes
1. "Transcripts and history are not encrypted at rest." — *Plaintext storage*
2. "OS file permissions are the only protection." — *Plaintext storage*
3. "The default is 30 days and the minimum is 1" — *Cleaned up automatically*

## Q&A
1. **Where do global settings live on Windows?** `%USERPROFILE%\.claude`.
2. **How do you keep personal project prefs out of git?** `CLAUDE.local.md` and `settings.local.json`.
3. **Which scope can `.mcp.json` have?** Project only.
4. **What beats everything in settings?** Managed settings from your org.
5. **What does `.worktreeinclude` do?** Copies gitignored files into new worktrees.
6. **Commands vs skills?** Same mechanism. Commands are single files without `name`/`paths`.
7. **Which frontmatter does a rule take?** Only `paths`.
8. **When is `~/.claude.json` created?** On a session or subcommand, but not for `--version`/`--help`.
9. **Default retention?** 30 days, minimum 1.
10. **Is auto memory swept?** No. Only an empty memory folder is removed.
11. **How many checkpoints does file-history retain?** The 100 most recent.
12. **When is the sweep skipped?** In bare mode, or when retention can't be determined safely.
13. **What does the scratchpad need?** A claude.ai login on the Anthropic API with artifacts enabled.
14. **Why does plaintext storage matter?** Secrets read by tools end up in transcripts.
15. **What does `claude purge` skip?** `shell-snapshots/`, `backups/`, temp images and heap snapshots.
16. **What should you never delete?** `~/.claude.json`, `~/.claude/settings.json`, `~/.claude/plugins/`.
17. **What do you lose if you delete `~/.claude/projects/`?** Resume, continue, rewind and auto memory.

## Flashcards

| Front | Back |
|---|---|
| Global config dir | `~/.claude` |
| Relocate config | `CLAUDE_CONFIG_DIR` |
| Private project notes | `CLAUDE.local.md` |
| Personal settings override | `settings.local.json` |
| Team MCP servers | `.mcp.json` |
| Skill path | `skills/<name>/SKILL.md` |
| Subagent path | `agents/*.md` |
| Workflow scripts | `workflows/*.js` |
| Custom themes | `themes/*.json` |
| Shortcuts file | `keybindings.json` |
| Auto memory path | `projects/<project>/memory/` |
| Retention key | `cleanupPeriodDays` |
| Retention default | 30 days |
| Checkpoint store | `file-history/` |
| Prompt recall file | `history.jsonl` |
| `/usage` data | `stats-cache.json` |
| Skip history writes | `CLAUDE_CODE_SKIP_PROMPT_HISTORY` |
| Non-interactive no-save | `-p --no-session-persistence` |
| Purge preview | `claude purge <path> --dry-run` |
| Purge all projects | `claude purge --all` |
| Old purge command | `claude project purge` (before v2.1.288) |
| Keep these state files | `.credentials.json`, `agent-memory/`, `jobs/`, `daemon/` |
| Backups kept | 5 newest copies of `~/.claude.json` |
