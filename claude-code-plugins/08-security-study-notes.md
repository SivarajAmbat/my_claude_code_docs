# Plugin security and trust — Study Notes

> **Source:** [Plugin security and trust – Claude Code Docs](https://code.claude.com/docs/en/plugins/security)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)
7. [Source inconsistencies flagged](#source-inconsistencies-flagged)

## Summary

### Core message
An installed plugin can run any code on your machine with your user privileges. Plugins come from marketplaces, which are catalogs. A marketplace's name tells you its tier, not whether each plugin is safe, so review every plugin. The page is for anyone deciding whether to install a plugin, or reviewing tools for a team. It is *not* about the security-guidance or claude-security plugins.

### What a plugin can do
- **Hooks** — shell commands at lifecycle points (e.g. before or after tool calls).
- **Monitors** — background shell commands started automatically: at session start, on plugin reload, or the first time a named skill runs.
- **Mods** — JavaScript running inside Claude Code with your permissions.
- **MCP and LSP servers** — Claude Code connects to them and exposes their tools. stdio MCP servers and language servers run as local processes.
- **`bin/`** — added to the Bash tool's PATH. For PowerShell, it's added only when running outside the sandbox.
- **Skills, commands, agents** — instructions in context that steer how Claude uses its existing tools.
- **Updates** — with marketplace auto-update on, files you reviewed can change in the background.

**Where your controls apply:** permission rules and the sandbox cover Claude's *tool calls*. That includes calls to plugin MCP tools and Bash running a plugin `bin/` executable. They do *not* cover hooks, monitors, MCP/LSP server processes or mod-started processes. Those run outside the sandbox with full user permissions. Installing a plugin also enables it, unless its manifest or marketplace entry sets it off by default.

### Marketplace tiers by name
- **Official** — e.g. `claude-plugins-official`, `claude-code-marketplace`, `anthropic-plugins`, `agent-skills`, `life-sciences`, `knowledge-work-plugins`, `claude-for-legal`, `claude-tag-plugins` (14 names in total).
- **Community** — `claude-community`, `claude-plugins-community`, `healthcare`.
- **Third-party** — everything else, including your coworker's or your org's.
Official and community names are only accepted when sourced from `github.com/anthropics/`. Where the community catalog pins a commit SHA (almost always), Claude Code refuses any other commit.

### Review before install (4 steps)
1. `claude plugin marketplace list` — see each marketplace's source.
2. `/plugin` details pane → **Will install** list. It may say components will be discovered at install (local) or that a summary isn't available (remote).
3. Read the source via Open homepage / View on GitHub, or the marketplace repo. Check `hooks/hooks.json`, `.mcp.json` and every file in `bin/`. The pane shows that a hook exists, not what it runs.
4. Clone the repo and run `claude --plugin-dir <dir> plugin details <name>` to get the Component inventory without starting a session.
After install, `claude plugin details <name>` inspects the cached copy at `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`.

### Remove a plugin you no longer trust
Run `claude plugin uninstall <plugin> --scope <scope>`, then restart open sessions (they keep running it). Persistent data is deleted when you remove the last scope, unless you use `--keep-data` or another exception applies. Cached files stay for 14 days before a sweep removes them. Orphans persist until your next install if you've uninstalled your last plugin. You can delete the cache directory by hand. If you don't trust the marketplace owner either, remove the marketplace too.

### Refusals and warnings
- One standard trust warning appears for every plugin, whatever the marketplace. Your org can append text via `pluginTrustMessage`.
- **Refusal: untrusted source** — an official or community name sourced outside `github.com/anthropics/`. The marketplace and its installed plugins stop loading.
- **Refusal: archive integrity** — the downloaded archive doesn't match the pinned `sha256`. This is separate from the commit SHA pin.

### Org controls (via managed settings)
Admins can allowlist or blocklist marketplace sources, force-enable plugins, and disable `--plugin-dir`, `--plugin-url` and `CLAUDE_CODE_PLUGIN_DIRS`. They can also restrict hooks to managed or force-enabled sources, and use `syncClaudeAiPlugins` to stop claude.ai-account plugins loading in the terminal.

### Telemetry
- The loaded event shows official names as-is. Community and third-party names show as `third-party` unless `OTEL_LOG_TOOL_DETAILS=1` is set.
- `plugin.scope` still reveals origin (e.g. `org`, `user-local`).
- The installed event omits names for non-official plugins.
- The Analytics API names official *and community* plugins. The rest are grouped as third-party.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | User-privilege execution | Plugins can run code as you | A guest who gets your house keys |
| 2 | Marketplace | Catalog a plugin is fetched from | The shop you buy the toy from |
| 3 | Tier | Official, community or third-party, by name | Which shelf the shop is on |
| 4 | Hook | Shell command at a lifecycle event | An alarm that rings and does something |
| 5 | Monitor | Background shell command auto-started | A helper who starts working when you arrive |
| 6 | Mod | JavaScript inside Claude Code | Someone rewiring the toy from inside |
| 7 | stdio MCP server | Local process providing tools | A little robot living on your computer |
| 8 | LSP server | Language server started for the plugin | A grammar helper for code |
| 9 | `bin/` on PATH | Plugin executables reachable by Bash | Leaving the plugin's tools on your workbench |
| 10 | Instruction content | Skills, commands, agents shape Claude's actions | Notes whispering to Claude what to do |
| 11 | Auto-update drift | Reviewed files can change silently | The toy changes after you checked it |
| 12 | Permission rules scope | Cover tool calls, not plugin-run processes | The guard checks Claude, not the plugin's own helpers |
| 13 | Outside the sandbox | Hooks, monitors, servers run unrestricted | Playing outside the fence |
| 14 | Enabled on install | Install = enable unless the default is off | Turning the toy on as you unbox it |
| 15 | Official names | Reserved Anthropic marketplace names | The brand-name shelf |
| 16 | Community tier | `claude-community` and friends | The checked neighborhood shelf |
| 17 | Third-party | Any other marketplace | Anyone's yard sale |
| 18 | `github.com/anthropics/` rule | Reserved names must be sourced here | Brand shelf only stocked from the real factory |
| 19 | Commit SHA pin | Community catalog locks plugin to a commit | Only this exact version allowed |
| 20 | `sha256` archive pin | Digest check for archive downloads | Checking the box seal isn't broken |
| 21 | Will install section | Pre-install component list | The "what's inside" label |
| 22 | `hooks/hooks.json` | Where hook commands are defined | The alarm's instructions |
| 23 | `.mcp.json` | Server commands or URLs | The robot's address book |
| 24 | Plugin cache | `~/.claude/plugins/cache/...` copy | The toy's storage box |
| 25 | `plugin uninstall --scope` | Remove at the scope you installed | Taking it out of the right room |
| 26 | `--keep-data` | Keep persistent data on uninstall | Keeping the save file |
| 27 | 14-day cache sweep | Cached files deleted later | Trash collected in two weeks |
| 28 | Trust warning | Same caution text for all plugins | "Be careful" sign on every door |
| 29 | `pluginTrustMessage` | Org text added to the warning | The school adds its own rule |
| 30 | Managed settings controls | Admin allow/block/force/disable options | The principal's rules |
| 31 | `syncClaudeAiPlugins` | Controls claude.ai plugins in terminal | Stop web toys coming to the terminal |
| 32 | Telemetry redaction | Non-official names hidden by default | Writing "someone" instead of a name |
| 33 | `plugin.scope` | Telemetry field showing origin | Which door the toy came through |

## Frameworks and mental models

**1. Two attack surfaces**
```
Plugin
├── Code that runs itself (hooks, monitors, mods, servers) → full user perms, NO sandbox
└── Things Claude uses (MCP tools, bin/, skills/agents)    → permission rules apply to tool calls
```

**2. Tier decision**

| Name | Source in anthropics/ GitHub? | Result |
|---|---|---|
| Official/community | Yes | Accepted in that tier |
| Official/community | No | Refused: untrusted source |
| Anything else | n/a | Third-party — review carefully |

**3. Review checklist:** source (`marketplace list`) → Will install pane → read `hooks/hooks.json`, `.mcp.json`, `bin/*` → `plugin details` on a clone.

**4. Uninstall cleanup**
```
uninstall --scope → restart sessions → data (gone unless --keep-data)
                  → cache (14 days, or delete manually) → remove marketplace?
```

**5. Integrity pins**

| Pin | Applies to | Purpose |
|---|---|---|
| Commit SHA | Community catalog git sources | Choose exact commit |
| `sha256` | Archive sources | Verify downloaded file |

**6. Telemetry name visibility**

| Signal | Official | Community | Third-party |
|---|---|---|---|
| plugin_loaded (default) | Named | `third-party` | `third-party` |
| plugin_installed (default) | Named | Omitted | Omitted |
| Analytics API | Named | Named | third-party |

## Short quotes
1. "can execute arbitrary code on your machine with your user privileges" — *intro*
2. "A marketplace's name doesn't tell you what each plugin in it does" — *intro*
3. "the files you reviewed can change on disk" — *Understand what a plugin can do*
4. "The Will install section shows that a hook exists but not what it runs" — *Review a plugin before you install*

## Q&A
1. **What privileges does plugin code run with?** Your full user privileges.
2. **Does a trusted marketplace name mean a safe plugin?** No. Review each plugin.
3. **When do monitors start?** At session start, on plugin reload, or when a named skill first runs.
4. **Do permission rules stop a malicious hook?** No. Hooks run outside the sandbox and outside the permission rules.
5. **Which plugin actions *are* governed by permission rules?** Claude's tool calls: plugin MCP tools and Bash running `bin/` executables.
6. **How is `bin/` handled for PowerShell?** It's on PATH only when the command runs outside the sandbox.
7. **Why re-check after auto-update?** Updated files may differ from the ones you reviewed.
8. **What are the community tier names?** `claude-community`, `claude-plugins-community`, `healthcare`.
9. **What happens if an official-named marketplace comes from another GitHub org?** It's refused as an untrusted source, and its plugins stop loading.
10. **Which three files or folders should you read before install?** `hooks/hooks.json`, `.mcp.json`, `bin/`.
11. **How do you inspect a plugin without starting a session?** `claude --plugin-dir <dir> plugin details <name>`.
12. **Where is the installed copy?** `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`.
13. **Why restart sessions after uninstalling?** Open sessions keep running the plugin.
14. **How long do cached files remain?** 14 days, unless you delete them by hand.
15. **What does `pluginTrustMessage` do?** Adds org text to the trust warning.
16. **What triggers "Plugin archive integrity check failed"?** The archive's sha256 doesn't match the pin.
17. **Name three admin plugin controls.** Source allow/blocklists, force-enable, disabling `--plugin-dir`.
18. **Does the Analytics API name community plugins?** Yes. OTel events redact them by default.

## Flashcards

| Front | Back |
|---|---|
| Plugin privilege level | Your user privileges |
| Three tiers | Official, community, third-party |
| Reserved name source | `github.com/anthropics/` |
| Main official name | `claude-plugins-official` |
| Community names | `claude-community`, `claude-plugins-community`, `healthcare` |
| List marketplace sources | `claude plugin marketplace list` |
| Pre-install list | Will install section in `/plugin` |
| Hook commands file | `hooks/hooks.json` |
| Server config file | `.mcp.json` |
| Inspect before install | `claude --plugin-dir <dir> plugin details <name>` |
| Cache path | `~/.claude/plugins/cache/` |
| Uninstall | `claude plugin uninstall <plugin> --scope <s>` |
| Keep data | `--keep-data` |
| Cache retention | 14 days |
| Org warning text | `pluginTrustMessage` |
| Untrusted source error | "Marketplace is registered from an untrusted source" |
| Integrity error | "Plugin archive integrity check failed" |
| Block claude.ai plugins in CLI | `syncClaudeAiPlugins` |
| Unredact telemetry | `OTEL_LOG_TOOL_DETAILS=1` |
| Sandbox covers | Claude's tool calls only |

## Source inconsistencies flagged
- The Measure page says official-marketplace names appear unredacted in telemetry. This page says the *Analytics API* names both official and community plugins, while OTel events redact community names. So "redacted" means different things in different channels. Worth keeping clear.
- The page says "the official marketplace names, such as claude-plugins-official" in the table but then lists 14 names, so the table's wording undersells the list.
- Several cross-references in the fetched text have empty link text (e.g. "Some marketplace names are ,", "When auto-update runs has the timing"), so some targets are unclear.
