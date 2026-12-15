# Settings files and precedence — Study Notes

> **Source:** [Settings files and precedence – Claude Code Docs](https://code.claude.com/docs/en/settings)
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

### What settings are
Settings are JSON keys that shape Claude Code: starting model, what runs without asking, which files are off-limits, how the terminal UI looks, and what an organization enforces. The CLI, VS Code/JetBrains extensions and desktop app all read the same files. Cloud sessions read only some of them.

### Settings files and who they affect
Four files plus managed sources, each with a *scope*:
- **User** — `~/.claude/settings.json`: you, every project on this machine (theme, editor mode, default model, personal rules).
- **Shared project** — `.claude/settings.json`: everyone in that folder once committed (team permissions, hooks, plugins, env).
- **Project local** — `.claude/settings.local.json`: you, one project only; kept out of git.
- **Managed** — `managed-settings.json`, MDM/OS policy, or server-managed settings from the claude.ai console: everyone the org deploys to. Only server-managed settings reach cloud sessions.

### Finding / creating the files
Installing creates no settings file. Claude Code writes the user file when you save a user preference (e.g. theme), and the local file when you pick "Yes, and don't ask again" on a prompt. On Windows `~/.claude` is `%USERPROFILE%\.claude`. `CLAUDE_CONFIG_DIR` moves the home-directory files elsewhere. A fifth file, `~/.claude.json`, is Claude Code's own state (account, trust decisions, global config) — not meant for hand editing.

### Sharing vs keeping personal
Commit `.claude/settings.json` for the team; override personally in `.claude/settings.local.json`. When Claude Code first writes the local file in a repo, it adds `**/.claude/settings.local.json` to your *global* git excludes. Untracked local allow rules skip the workspace-trust step. In a git repo the local file lives at the **repository root** (main checkout root for worktrees), except outside git, when the root is your home directory, on Windows, or when ownership doesn't match. Since v2.1.211 (earlier versions used the starting directory).

### Organization enforcement
`/status` → *Setting sources* names the managed source applying to you. Managed values come from server-managed settings, MDM/OS policies or system files, or an embedding host via the SDK `managedSettings` option.

### Changing a setting
- **`/config`** — Config tab with a short list of personal options; most save to the user file, output style to the local file, global options to `~/.claude.json`. `/config key=value` sets one directly. Terminal only.
- **Edit the file** — strict JSON (no comments, no trailing commas). Add `$schema` for editor autocomplete; the schema may lag new releases.
- **One session only** — `--settings` (inline JSON or a file path; sits above files, below managed), a key-specific flag (`--model`, `--effort`), or a paired env var (`ANTHROPIC_MODEL`).
- The system prompt isn't published; use CLAUDE.md or `--append-system-prompt` for standing instructions.

### When edits take effect
Files are watched and hot-reloaded (including permissions and `apiKeyHelper`). Managed updates from MDM/console arrive on a schedule. Some keys are read only at startup — e.g. `model` (use `/model`), `effortLevel`/`modelSettings` (use `/effort`).

### Confirm and fix
`/status` lists active sources (empty files skipped; `--settings` shows as *Command line arguments*). Failure types: **Settings Error** (whole file invalid → dialog to fix/exit/continue), **Settings Warning** (single entries skipped), managed files (rest still enforced, some keys fall back stricter), and **Configuration error** for a broken `~/.claude.json` (backed up to `~/.claude/backups/`). In `-p` runs there's no dialog: broken parts are skipped and listed on stderr. `claude doctor` gives details.

### Precedence
Highest first: **Managed → Command line (`--settings`) → Project local → Shared project → User**. Environment variables are *not* a level; each var/key pair has its own rule (e.g. exported `ANTHROPIC_MODEL` beats any file's `model`, while `ANTHROPIC_DEFAULT_MODEL` only applies if no file sets it). An `env` block in a file is just a normal key.

### Lists merge
Array keys like `permissions.allow` concatenate across files. Exceptions: `fallbackModel` (whole chain from highest file), `modelPicker` (whole value from managed/`--settings`/user only; ignored in project/local), `availableModels` (managed list wins as-is), `modelSettings` (resolved per model with `effortLevel`).

### Precedence examples
Using `spinnerTipsEnabled`: team file overrides your user file (fix via local file); managed overrides everything (ask admin); `--settings` overrides files for one session; flags/env vars can override per key.

### Troubleshooting
Ignored value → higher level sets it, a security key keeps its strict value, the file isn't allowed to set that value (e.g. `defaultMode` `auto`/`bypassPermissions` ignored from project/local since v2.1.257), or the file is broken. Lost changes → the user file isn't writable. Managed change missing → restart. Committed key not reaching teammates → key has a non-project scope, or it waits for workspace trust (`permissions.allow`, `additionalDirectories`, `extraKnownMarketplaces`, most `env`; deny/ask apply at once). A local "don't ask again" allow can't outrank a project/managed ask.

### Exceptions to managed precedence
Restrictive values win from lower scopes for keys such as `disableClaudeAiConnectors`, `disableRemoteControl`, `enableArtifact:false`, `isolatePeerMachines`, `permissions.blockReads/WritesOutsideWorkingDirectories`, `permissions.denyInsteadOfPrompting`, `autoMode.classifyAllShell`, `crossSessionInbound` (accept < hold < refuse), `syncClaudeAiSkills/Plugins:false`, and `maxEffortLevel` (lowest cap wins). An embedding app's model configuration can also override managed model keys.

### Cloud sessions
Fresh clone: shared project file read for single-repo sessions; multi-repo sessions read only `enabledPlugins` and `extraKnownMarketplaces`; cloud threads in a project ignore repo permission rules/hooks/env; user and local files aren't present; only server-managed settings arrive. `/config` on claude.ai/code opens Settings > Code; use environment variables on the environment instead.

> ⚠️ **Source inconsistencies noted:** a few sentences on the fetched page had missing link text (e.g. "covers what Claude Code can run without asking and how to write allow, and rules"), so some cross-references were unreadable. Example model IDs (`claude-opus-5-5`, `claude-sonnet-5`) are as shown on the page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Setting | A JSON key that changes Claude Code behavior | A switch on Claude's control panel |
| 2 | Scope | Who/which projects a settings file applies to | How far your rule reaches: you, your team, or the whole school |
| 3 | User settings | `~/.claude/settings.json`, you in all projects | Your own backpack rules |
| 4 | Shared project settings | `.claude/settings.json`, committed for the team | Classroom rules on the wall |
| 5 | Project local settings | `.claude/settings.local.json`, you in one project | A sticky note only on your desk |
| 6 | Managed settings | Org-deployed policy that users can't override | The principal's rules |
| 7 | Server-managed settings | Policy fetched from the claude.ai admin console | Rules sent from head office by mail |
| 8 | `~/.claude.json` | Claude Code's internal state & global config | Claude's own diary — don't scribble in it |
| 9 | `CLAUDE_CONFIG_DIR` | Env var that relocates home config files | Moving your backpack to another hook |
| 10 | Global git excludes | User-wide ignore file Claude adds the local file to | A "don't pack this" list for every trip |
| 11 | Repository-root local file | Local settings stored at git root (v2.1.211+) | One sticky note for the whole house, not each room |
| 12 | `/config` | In-terminal menu for common personal options | A settings button inside the game |
| 13 | `$schema` | JSON Schema URL for autocomplete/validation | A spell-checker for your settings |
| 14 | Strict JSON | No comments or trailing commas allowed | Exact grammar, no doodles |
| 15 | `--settings` | One-session JSON override above files | A one-day permission slip |
| 16 | Paired env var | Variable tied to a key, e.g. `ANTHROPIC_MODEL` | A secret shortcut for one switch |
| 17 | Hot reload | Running session picks up saved edits | Changes happen without restarting the game |
| 18 | Startup-only keys | Keys like `model` read only at launch | Things you choose before the race starts |
| 19 | `/status` Setting sources | Shows which settings sources loaded | A list of who's giving Claude orders |
| 20 | Settings Error vs Warning | Whole file rejected vs single entries skipped | Throwing out the whole page vs crossing out one line |
| 21 | `claude doctor` | Diagnoses what failed to load | Visiting the doctor for a checkup |
| 22 | Precedence stack | Managed > CLI > local > project > user | A ladder: higher step wins |
| 23 | List merging | Arrays combine across files | Everyone adds toys to the same box |
| 24 | `fallbackModel` exception | Whole chain from top file, no merge | One team picks the whole batting order |
| 25 | Workspace trust | Approval before project allow rules apply | Checking a stranger's note before you follow it |
| 26 | Security exceptions | Restrictive values win even over managed | A "safer" vote always counts |
| 27 | Cloud session settings | Only some files reach cloud runs | A babysitter who only gets part of the rule book |
| 28 | Embedding host | App hosting Claude Code that passes policy | A bigger toy that runs the smaller toy |

## Frameworks and mental models

**1. The precedence ladder**
```
 Managed (org)            ← always wins (bar security exceptions)
 Command line --settings  ← this session only
 Project local            ← me, this repo
 Shared project           ← team, committed
 User                     ← me, everywhere
```

**2. Where should this key go?**

| Want | File |
|---|---|
| Personal everywhere | `~/.claude/settings.json` |
| Team standard | `.claude/settings.json` (commit) |
| Personal exception in one repo | `.claude/settings.local.json` |
| Org policy | Managed |
| Try once | `--settings` / flag / env var |

**3. Merge vs override**

| Key type | Behavior |
|---|---|
| Scalars (`model`, `theme`) | Highest level wins |
| Arrays (`permissions.allow`) | Merge across files |
| `fallbackModel`, `modelPicker` | Whole value from one source |
| `availableModels` (managed) | Managed list used as-is |

**4. "My setting is ignored" checklist**
```
/status → file loaded? ─ no → broken JSON? → fix / claude doctor
            │ yes
            ├─ higher level sets it?        → override lower / ask admin
            ├─ security key strict value?   → expected
            ├─ key not allowed in this file? → move to user/managed
            └─ waiting on workspace trust?   → trust the folder
```

**5. Lifecycle of a change**

| Method | Persists? | Takes effect |
|---|---|---|
| `/config` | Yes (file) | Immediately |
| Edit file | Yes | Hot reload (most keys) |
| `--settings` | No | That session |
| `/model` | Yes as default | Now |

**6. Cloud session reach**

| Source | Reaches cloud? |
|---|---|
| User / local files | No |
| Shared project (single repo) | Yes |
| Multi-repo | Only plugin/marketplace keys |
| Device MDM / file | No |
| Server-managed | Yes |

## Short quotes
1. "Installing Claude Code doesn't create any settings file." — *Find or create your settings files*
2. "Settings files are strict JSON" — *Edit a settings file*
3. "Environment variables aren't a level in this stack." — *Settings precedence*
4. "Claude Code combines the lists instead of picking one" — *Lists merge instead of overriding*
5. "deny and ask rules apply right away." — *A committed key doesn't reach teammates*

## Q&A
1. **Which four files does Claude Code read?** User, shared project, project local, plus managed sources.
2. **Who does `.claude/settings.json` affect?** Everyone working in that folder once it's committed.
3. **How does the local file stay out of commits?** Claude Code adds it to your global git excludes the first time it writes it; hand-made files need `.gitignore` yourself.
4. **Where is the local file kept in a git repo?** At the repository root (main checkout for worktrees), with exceptions such as Windows or outside git.
5. **What's the precedence order?** Managed, command line, project local, shared project, user.
6. **Are env vars a precedence level?** No — each var/key pair has its own rule.
7. **What happens when two files set `permissions.allow`?** The lists merge.
8. **Name a list key that does not merge.** `fallbackModel` (also `modelPicker`).
9. **How do you try a setting for one session?** `--settings`, a key flag like `--model`, or a paired env var.
10. **Which keys need a restart / special command?** `model` (`/model`), `effortLevel`/`modelSettings` (`/effort`), plus admin keys like `requiredMinimumVersion`.
11. **How do you see which sources loaded?** `/status` → Setting sources.
12. **Difference between Settings Error and Warning?** Error rejects the whole file; Warning skips only bad entries.
13. **Why might `defaultMode: auto` be ignored?** It doesn't take effect from project or local files; use user/managed or `--permission-mode`.
14. **Why might a committed allow rule not work for a teammate?** It waits until they trust the workspace.
15. **Can a user value ever beat a managed one?** Yes, for listed restrictive security keys like `disableRemoteControl: true`.
16. **What happens to a broken `~/.claude.json`?** Backed up to `~/.claude/backups/` and you can fix or reset.
17. **Do user settings reach cloud sessions?** No; only shared project files and server-managed settings do.

## Flashcards

| Front | Back |
|---|---|
| User settings path | `~/.claude/settings.json` |
| Shared project path | `.claude/settings.json` |
| Local project path | `.claude/settings.local.json` |
| Claude's own state file | `~/.claude.json` |
| Relocate home config | `CLAUDE_CONFIG_DIR` |
| Windows `~/.claude` | `%USERPROFILE%\.claude` |
| Top of precedence | Managed settings |
| One-session override flag | `--settings` |
| See active sources | `/status` |
| Diagnose load errors | `claude doctor` |
| Arrays across files | Merge |
| `fallbackModel` across files | Highest file supplies whole chain |
| Settings menu | `/config` (terminal only) |
| Set one option inline | `/config key=value` |
| Autocomplete helper | `$schema` line |
| Comments allowed in settings JSON? | No |
| Writes local file | "Yes, and don't ask again" |
| Keys waiting for trust | `permissions.allow`, `additionalDirectories`, `extraKnownMarketplaces`, most `env` |
| Apply immediately without trust | deny and ask rules |
| Lowest effort cap | `maxEffortLevel` — lowest wins |
| Managed reaching cloud | Server-managed only |
| Standing instructions | CLAUDE.md or `--append-system-prompt` |
