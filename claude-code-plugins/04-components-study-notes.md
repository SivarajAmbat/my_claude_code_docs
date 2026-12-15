# Add components to a plugin — Study Notes

> **Source:** [Add components to a plugin – Claude Code Docs](https://code.claude.com/docs/en/plugins/components)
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

### Overview
A plugin is made of components: skills, commands, agents, hooks, MCP servers, LSP servers, executables, themes, output styles, channels and monitors. Each component has a default folder, an optional key in `.claude-plugin/plugin.json` that changes or adds to that folder, and a name users see. After adding something, run `/reload-plugins` (or start a new session). To check files first, run `claude plugin validate .` from the plugin folder. The page assumes your plugin already loads; first-time building, installing others' plugins and claude.ai/Cowork support live on other pages.

### Explore the plugin directory
An example plugin, `my-plugin`, holds the smallest valid example of each format: a `review` skill, an `about` command, a `security-review` subagent, a formatting hook plus `scripts/`, a log monitor, an output style and theme, a `route-audit` workflow, a `hello-plugin` executable, a local MCP server and a Go language server. The files show shape, not real usefulness. None of the components is required.

### Skills
A skill is `skills/<dir>/SKILL.md` with a `description` in frontmatter so Claude knows when to use it. It runs as `/<plugin>:<directory>` (e.g. `/my-plugin:review`); a frontmatter `name` replaces only the last segment. Frontmatter also controls whether Claude, the user or both can invoke it. The `skills` manifest key *adds* directories rather than replacing the scan. A lone `SKILL.md` at the plugin root loads as one skill if there is no `skills/` folder or key — set `name`, or a marketplace install names it after its cache folder. A root `CLAUDE.md` is **not** loaded (validate warns); put instructions in a skill, and always-on rules in a hook.

### Commands
Commands are the older single-file format; skills replace them for new work. `commands/<file>.md` becomes `/<plugin>:<file>`, and subfolders add segments (`commands/db/migrate.md` → `/my-plugin:db:migrate`). The `commands` manifest key *replaces* the folder scan and accepts a path, list of paths, or an object mapping names to a source file or inline `content`.

### Agents
A subagent is a Markdown file in `agents/` with its own instructions and context window. Its name is `<plugin>:<name>` (from frontmatter `name`, else filename), and users can @-mention it. Subfolders join with colons (`agents/review/security.md` → `my-plugin:review:security`); frontmatter `name` replaces only the file part, while listing the file in the `agents` manifest key drops subfolder segments. Supported frontmatter includes `name`, `description`, `model`, `effort`, `maxTurns`, `tools`, `disallowedTools`, `skills`, `memory`, `background`, `isolation` (only `"worktree"`), `color` and more. Ignored: `permissionMode`, `hooks`, `mcpServers`, `initialPrompt`. Names over 256 characters are ignored; unparseable frontmatter still loads with defaults.

### Hooks
Hooks run automatically at lifecycle points (shell command, HTTP call, MCP tool, model prompt or subagent). They live in `hooks/hooks.json` under a top-level `"hooks"` key, same shape as in `settings.json`. A `PostToolUse` hook with matcher `Write|Edit` can run a bundled script. Successful hooks are silent in the transcript. Both the file and the `hooks` manifest key load. Hooks register as soon as the plugin loads — not when a skill is used — so narrow the matcher to limit them. Hooks get `CLAUDE_PLUGIN_ROOT`, `CLAUDE_PLUGIN_DATA` and `CLAUDE_PLUGIN_OPTION_<KEY>` env vars. Quote `${CLAUDE_PLUGIN_ROOT}` in shell-form commands; `args` form needs no quoting. To match your own MCP tools, use the full `mcp__plugin_<plugin>_<server>__<tool>` name. A `modules` key can list JavaScript hook modules (a plugin with one is a "mod"). If two enabled plugins share a name, only one's `hooks.json` registers.

### MCP servers
Declared in `.mcp.json` (with or without the `mcpServers` wrapper). Shows in `/mcp` as `plugin:<plugin>:<server>`; tools are `mcp__plugin_<plugin>_<server>__<tool>`. Path variables substitute in `command`, `args`, `env`. Validate reports dropped entries as errors (v2.1.281+). Manifest servers with the same name replace `.mcp.json` ones. On `/reload-plugins`, unchanged servers keep connections, changed ones reconnect, removed ones disconnect. Local stdio servers don't reach claude.ai; use a remote `https://` server to appear there as a connector. Packaged `.mcpb` (or older `.dxt`) bundles are supported; a bundle with a required, unset `user_config` value won't start — configure via `/plugin` or `claude plugin install --config <server>.<key>=<value>` (v2.1.285+).

### LSP servers
Declared in `.lsp.json` as a direct map of server name → config (no wrapper) with `command`, `args` and `extensionToLanguage`. Validation does **not** catch bad `.lsp.json`; check the `/plugin` Errors tab. The plugin doesn't install the binary — it must be on PATH. One server per extension; first registered wins. Log to stderr only; stdout is protocol (headers ≤64 KiB, body ≤32 MiB). For slow servers, omit `startupTimeout` and raise `requestTimeout` (default 60000 ms); with `startupTimeout` set, timeouts stop and restart the server up to `maxRestarts` (default 3).

### Executables
Files in `bin/` join the Bash tool's PATH while the plugin is enabled, *after* the user's own entries, so they can't shadow system commands. Make them executable (`chmod +x`). claude.ai and Cowork won't install a plugin with a top-level `bin/`.

### Themes and output styles
Themes: `themes/<slug>.json`, shown in `/theme`, key `experimental.themes`. Output styles: `output-styles/<name>.md`, shown in `/output-style` as `<plugin>:<name>`, key `outputStyles`. Keys replace the scan. Plugin themes are read-only; edits save as a user copy.

### Channels
A channel lets outside systems (e.g. a chat app) push messages into a session. It pairs an MCP server with a `channels` entry whose `server` matches an `mcpServers` key, with optional per-channel `userConfig`.

### Monitors
Background shell commands listed in `monitors/monitors.json`; their output reaches Claude as notifications. They run with full user permissions outside the sandbox, don't start under `-p`, can't use `${user_config.*}`, and keep running if the plugin is disabled mid-session. Some providers/telemetry-off setups need v2.1.310+. Key: `experimental.monitors`.

### Ask users for configuration
`userConfig` in the manifest declares values shown in a dialog; `"sensitive": true` masks input and stores it in secure storage, not `settings.json`. The dialog appears on install (required, no default, unset) or on enabling (any unset); `/plugin configure <plugin>@<marketplace>` reopens it. `claude plugin install` never prompts — use `--config KEY=VALUE`.

### Paths and data
Use `${CLAUDE_PLUGIN_ROOT}` (install dir, changes per version — don't write state), `${CLAUDE_PLUGIN_DATA}` (`~/.claude/plugins/data/<id>/`, survives updates) and `${CLAUDE_PROJECT_DIR}`. A `SessionStart` hook can install `node_modules` into the data dir when `package.json` changes. Windows paths mostly use forward slashes.

> ⚠️ **Source inconsistency:** several sentences on the fetched page have missing link text (e.g. "the  server under ,", "runs with the  outside the "), so some references (sandbox, bundled example server names, secure storage name) are incomplete. Also, the intro lists a "route-audit workflow" but no section explains workflows.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Component | A building block of a plugin (skill, hook, server…) | One LEGO piece in a set |
| 2 | `plugin.json` | Manifest in `.claude-plugin/` describing the plugin | The label on the toy box |
| 3 | Manifest key | Field that overrides/adds to a default folder | A note saying "look here instead" |
| 4 | `/reload-plugins` | Reloads plugins in a running session | Turning it off and on again |
| 5 | `claude plugin validate` | CLI check of plugin files | A spell-checker for plugins |
| 6 | Skill | `SKILL.md` Claude loads when its description fits | A recipe card Claude grabs when needed |
| 7 | Skill command name | `/<plugin>:<directory>` | The name you shout to start the recipe |
| 8 | Command | Older single-file Markdown command | The old-style recipe card |
| 9 | Subagent | Separate assistant with its own context | A helper friend in another room |
| 10 | Agent scoped name | `<plugin>:<subfolders>:<name>` | Full name with family names |
| 11 | `isolation: worktree` | Only valid isolation value for agents | Giving the helper its own sandbox copy |
| 12 | Ignored agent fields | `permissionMode`, `hooks`, `mcpServers`, `initialPrompt` | Stickers the box won't hold |
| 13 | Hook | Automatic action at a lifecycle event | A doorbell that rings by itself |
| 14 | `hooks/hooks.json` | Plugin hook file, same shape as settings | The doorbell wiring diagram |
| 15 | Matcher | Filter choosing which tools trigger a hook | Only ring for certain visitors |
| 16 | Mod | Plugin with JavaScript hook modules | A plugin that can redecorate the room |
| 17 | `.mcp.json` | MCP server declarations | List of outside toys to borrow |
| 18 | MCP tool name | `mcp__plugin_<plugin>_<server>__<tool>` | The toy's full barcode |
| 19 | MCPB bundle | Packaged MCP server (`.mcpb`/`.dxt`) | A toy that comes pre-boxed |
| 20 | `.lsp.json` | Language server config map | Hiring a grammar teacher for a language |
| 21 | `extensionToLanguage` | Maps file extensions to languages | Which teacher handles which book |
| 22 | `startupTimeout` / `requestTimeout` | LSP wait limits | How long to wait for the teacher |
| 23 | `bin/` | Executables added to Bash PATH | Tools hung on Claude's tool wall |
| 24 | Theme | Color scheme JSON in `themes/` | New paint for the screen |
| 25 | Output style | Response style in `output-styles/` | Choosing how Claude talks |
| 26 | Channel | MCP server + binding that pushes outside messages | A mail slot into the session |
| 27 | Monitor | Background command whose output notifies Claude | A baby monitor for logs |
| 28 | `userConfig` | Values asked from the user in a dialog | A form you fill before playing |
| 29 | `sensitive` | Masks and securely stores a value | Writing a secret in invisible ink |
| 30 | `${CLAUDE_PLUGIN_ROOT}` | Plugin's install folder | Where the toy box sits today |
| 31 | `${CLAUDE_PLUGIN_DATA}` | Persistent data folder across updates | A cupboard that stays when the box changes |
| 32 | `${CLAUDE_PROJECT_DIR}` | Current project root | The room you're playing in |

## Frameworks and mental models

**1. Component → default location → manifest key behaviour**

| Component | Default | Key | Key effect |
|---|---|---|---|
| Skills | `skills/<dir>/SKILL.md` | `skills` | Adds |
| Commands | `commands/*.md` | `commands` | Replaces |
| Agents | `agents/*.md` | `agents` | Replaces |
| Hooks | `hooks/hooks.json` | `hooks` | Both load |
| MCP | `.mcp.json` | `mcpServers` | Merge; manifest wins on name clash |
| LSP | `.lsp.json` | `lspServers` | Merge; manifest wins on name clash |
| Themes / styles | `themes/`, `output-styles/` | `experimental.themes`, `outputStyles` | Replaces |
| Monitors | `monitors/monitors.json` | `experimental.monitors` | Replaces |

**2. Naming patterns**
```
Skill/command : /<plugin>:<dir-or-file>[:<sub>]
Agent         : <plugin>:<subfolders>:<name>
MCP server    : plugin:<plugin>:<server>
MCP tool      : mcp__plugin_<plugin>_<server>__<tool>
Output style  : <plugin>:<name>
```

**3. Where to put instructions**

| Need | Use |
|---|---|
| Guidance Claude applies when relevant | Skill |
| Rule that must always hold | Hook |
| Root `CLAUDE.md` | ✗ not loaded |

**4. Add-a-component loop**
```
add files → claude plugin validate . → /reload-plugins → test → check /plugin Errors tab
```

**5. What validate catches**

| File | Caught by validate? | Where to look otherwise |
|---|---|---|
| `.mcp.json` | Yes (v2.1.281+) | — |
| `.lsp.json` | No | `/plugin` Errors tab |
| Agent frontmatter | Yes (warns) | — |

**6. Slow LSP decision**
```
startupTimeout unset → requests wait; past requestTimeout → "still starting" error
startupTimeout set   → timeout stops server → restart (≤ maxRestarts, default 3) → else stays stopped until /reload-plugins
```

**7. Path variable chooser**

| Need | Variable |
|---|---|
| Read bundled files | `${CLAUDE_PLUGIN_ROOT}` |
| Store caches, `node_modules` | `${CLAUDE_PLUGIN_DATA}` |
| Refer to the user's project | `${CLAUDE_PROJECT_DIR}` |

## Short quotes
1. "Add the ones your plugin needs; none is required." — *Add each kind of component*
2. "Claude Code doesn't load a CLAUDE.md at the plugin root" — *Skills*
3. "Commands are the older format, and skills supersede them for new work." — *Commands*
4. "A matcher on the server name alone never fires." — *Hooks: matching MCP tools*
5. "Send log output to stderr, not stdout." — *LSP servers*

## Q&A
1. **What must you do after adding a component to a running session?** Run `/reload-plugins` or start a new session.
2. **How is a skill's command name formed?** `/<plugin>:<directory>`; frontmatter `name` replaces only the last part.
3. **Does the `skills` manifest key replace `skills/`?** No — it adds directories; for commands and agents the key replaces the scan.
4. **Why set `name` on a root-level SKILL.md?** Otherwise a marketplace install names it after its cache directory.
5. **How do you give a plugin always-on rules?** Use a hook; root `CLAUDE.md` isn't loaded.
6. **What name does `agents/review/security.md` get in `my-plugin`?** `my-plugin:review:security`.
7. **Which agent frontmatter fields are ignored?** `permissionMode`, `hooks`, `mcpServers`, `initialPrompt`.
8. **When do plugin hooks start firing?** As soon as a session loads the plugin.
9. **How do you match a tool from your own MCP server in a hook?** Use the full `mcp__plugin_<plugin>_<server>__<tool>` name.
10. **Why quote `${CLAUDE_PLUGIN_ROOT}` in a hook command?** Shell-form commands could split a path with spaces; quoting keeps it one word.
11. **How do you make an MCP server reachable on claude.ai?** Reference a remote `https://` server instead of local stdio.
12. **What happens if a bundled MCPB server has an unset required setting?** It doesn't start; the Errors tab says it needs configuration.
13. **Does validate check `.lsp.json`?** No — load the plugin and check the `/plugin` Errors tab.
14. **What if two LSP servers claim `.go`?** The first registered wins; the other is unused for that extension.
15. **Can a plugin `bin/` script override `git`?** No — plugin bin dirs come after the user's PATH entries.
16. **Name three monitor restrictions.** No start in `-p` mode; no `${user_config.*}`; they keep running if disabled mid-session.
17. **Where are `sensitive` userConfig values stored?** In secure storage rather than `settings.json`.
18. **Why not write state into `${CLAUDE_PLUGIN_ROOT}`?** It changes with each version; use `${CLAUDE_PLUGIN_DATA}`.

## Flashcards

| Front | Back |
|---|---|
| Plugin manifest path | `.claude-plugin/plugin.json` |
| Reload command | `/reload-plugins` |
| Validate command | `claude plugin validate .` |
| Skill file | `skills/<dir>/SKILL.md` |
| Skill frontmatter needed | `description` |
| Command subfolder naming | Adds a `:` segment |
| Inline command key | `commands` with `content` |
| Only isolation value | `"worktree"` |
| Hook file | `hooks/hooks.json` |
| Silent hook exit | Exit 0 shows nothing |
| MCP server display | `plugin:<plugin>:<server>` |
| MCP bundle extensions | `.mcpb`, `.dxt` |
| Install-time config flag | `--config <server>.<key>=<value>` |
| LSP file | `.lsp.json` (no wrapper) |
| Default LSP requestTimeout | 60000 ms |
| Default maxRestarts | 3 |
| LSP stdout limits | 64 KiB headers, 32 MiB body |
| Executables folder | `bin/` |
| Theme key | `experimental.themes` |
| Output style key | `outputStyles` |
| Monitor file | `monitors/monitors.json` |
| Reopen config dialog | `/plugin configure <plugin>@<marketplace>` |
| Persistent data dir | `~/.claude/plugins/data/<id>/` |
| Data-dir id for `my-plugin@my-marketplace` | `my-plugin-my-marketplace` |
