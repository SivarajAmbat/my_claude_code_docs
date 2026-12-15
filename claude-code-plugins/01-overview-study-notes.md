# Plugins overview — Study Notes

> **Source:** [Plugins overview – Claude Code Docs](https://code.claude.com/docs/en/plugins/overview)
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

### What a plugin is (intro)
A Claude Code plugin is a folder that bundles skills, agents, hooks, MCP servers and similar parts so Claude Code installs and loads them together. Most plugins come from a marketplace, a catalog that says where each plugin lives. You can also load one from a local folder.
- Out of scope here: plugins on claude.ai/Cowork, publishing an MCP server to Anthropic's directory, and the VS Code / JetBrains *IDE* integrations (those are not Claude Code plugins).
- Fastest try-out: run `/plugin` in a terminal session and install something from the **Discover** tab.

> ⚠️ **Source inconsistency:** the intro sentence about loading a plugin "from a folder someone gives you, or…" is cut off in the fetched page, and several link labels are missing. The meaning is still clear.

### Understand what a plugin is
A plugin is a folder of components, usually with a manifest at `.claude-plugin/plugin.json`. The manifest gives the name and can add version, description and more. Component types:
- **Skills** — `SKILL.md` instructions Claude loads when relevant. You can also run them as commands.
- **Agents** — subagent definitions Claude can hand work to.
- **Hooks** — commands that run at lifecycle points (e.g. after each edit).
- **Hooks module** — hooks written as JavaScript functions that can also draw panes and add commands. A plugin with one is a **mod**. Some mods ship with Claude Code.
- **MCP servers** — tool servers that connect while the plugin is enabled.

### Decide whether you need a plugin
Each component works on its own (e.g. a skill in `~/.claude/skills/` works in every project). Use a plugin to **package several pieces as one unit**. Install one to get someone else's setup with updates. Build one to share, reuse across projects or ship versioned releases.

### What an enabled plugin adds to your sessions
Once enabled, a plugin is present in **every** session, even if you never use it:
- **Context/usage:** names and descriptions of model-invocable skills, agents and commands are in context every turn and cost tokens. Full bodies load only when used. MCP cost follows MCP tool search.
- **Processes:** its MCP servers run and its hooks fire.
- **Permissions:** it runs with *your* privileges.
- Check its footprint before install (official marketplace shows a Context cost estimate), after install ("Not used recently" group) or disable it (`/plugin` or `claude plugin disable`).

### Get plugins from a marketplace
A marketplace is a repo or folder containing `.claude-plugin/marketplace.json`. It is a catalog, not a hosted store. You add it once, then install by `plugin@marketplace` (e.g. `commit-commands@claude-plugins-official`). Not the same thing as **Claude Marketplace** (the claude.com/marketplace website). The official marketplace is added automatically on the first interactive terminal session, unless a policy blocks it. The community one is not. Use `--plugin-dir` while developing.

### Make an installed plugin available
There are three layers: **Settings** (marketplaces added and plugins enabled), **Disk** (`~/.claude/plugins/` holds fetched copies), **Session** (load at startup or on reload).

### Anthropic vs third-party marketplaces
Tiers by name (accepted only when sourced from `github.com/anthropics/`): **Official** (`claude-plugins-official`, `claude-code-plugins`…), **Community** (`claude-community`…), **Third-party** (everything else, including your org's). Every tier can run code as you. Organizations can allowlist or block marketplaces, force-install plugins and turn off session-only loading through managed settings.

### Install scopes
- **User**: you, all projects on this machine.
- **Project**: everyone in the repo, through committed `.claude/settings.json`. Each person still installs locally.
- **Local**: you, this repo only.
The terminal, Desktop local sessions and VS Code share settings files. Cloud sessions (claude.ai/code) don't load local plugins. claude.ai/Cowork use the same format but support a different set of components.

### Next steps
Install from the official marketplace, create your own, publish, test with evals, measure cost, run a marketplace, set org policy, troubleshoot.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Plugin | A folder of components Claude Code loads as one unit | A lunchbox with several snacks inside |
| 2 | Component | A skill, agent, hook, hooks module or MCP server inside a plugin | One snack in the lunchbox |
| 3 | Manifest | `.claude-plugin/plugin.json` with name, version, description | The name label on the lunchbox |
| 4 | Skill | `SKILL.md` instructions, auto-loaded or run as a command | A recipe card Claude follows |
| 5 | Agent (subagent) | A definition Claude can delegate tasks to | A helper friend Claude can call |
| 6 | Hook | A command run at a lifecycle event | An alarm that rings after each step |
| 7 | Hooks module | Hooks as JS functions that can draw panes and add commands | A smart alarm that can also redecorate |
| 8 | Mod | A plugin that contains a hooks module | A lunchbox with a gadget inside |
| 9 | MCP server | Tool server connected while the plugin is on | An extra toolbox Claude can open |
| 10 | Standalone component | A skill/agent/hook/MCP used without a plugin | One snack carried loose |
| 11 | Marketplace | Repo/folder with `.claude-plugin/marketplace.json` listing plugins | A menu that says where to get each dish |
| 12 | Claude Marketplace | The claude.com/marketplace website, not a `/plugin` marketplace | A big shop window, not the menu |
| 13 | `plugin@marketplace` | Install ID format | Toy name @ shop name |
| 14 | Official marketplace | Anthropic's, auto-added on first interactive session | The school's own cafeteria |
| 15 | Community marketplace | Anthropic-named community catalog, not auto-added | The bake sale you opt into |
| 16 | Third-party marketplace | Any other catalog, including your company's | A friend's kitchen |
| 17 | `/plugin` | In-session plugin manager (Discover, Installed, Marketplaces tabs) | The control room for plugins |
| 18 | Discover tab | Lists plugins from your marketplaces | The toy catalog page |
| 19 | Context cost | Tokens a plugin adds every turn or when invoked | How much backpack space it takes |
| 20 | Always-in-context metadata | Names/descriptions of invocable parts sent every turn | Name tags always visible |
| 21 | Runs as you | Plugin code has your user privileges | It borrows your house keys |
| 22 | Disable | Turn off without uninstalling | Putting a toy on the shelf |
| 23 | Settings layer | Records marketplaces and enabled plugins | The list of what's allowed |
| 24 | Disk layer | `~/.claude/plugins/` fetched copies | The toy box at home |
| 25 | Session layer | Plugins load at start or on reload | Taking toys out to play |
| 26 | User scope | Enabled for you in every project | Your toy in every room |
| 27 | Project scope | Enabled for the repo through committed settings | The classroom's shared toy |
| 28 | Local scope | Enabled for you in one repo | Your toy in one room only |
| 29 | Managed settings | Org policy over marketplaces and plugins | The principal's rules |
| 30 | `--plugin-dir` | Load a plugin from a folder for one session (dev) | Trying a toy before buying |

## Frameworks and mental models

**1. Plugin or standalone?**
```
One project, only you? ──yes──> keep standalone (~/.claude/skills etc.)
        │ no
        └─> share / many projects / versioned releases ──> plugin
```

**2. Marketplace → session pipeline**
```
marketplace.json ──lists──> plugin ──install──> ~/.claude/plugins ──load──> session
```

**3. Three layers to be "available"**

| Layer | Holds | Fails if… |
|---|---|---|
| Settings | Marketplaces + enabled list | Not enabled |
| Disk | Fetched copy | Not installed |
| Session | Loaded components | Not reloaded/restarted |

**4. Marketplace trust tiers**

| Tier | Example names | Auto-added? |
|---|---|---|
| Official | `claude-plugins-official`, `claude-code-plugins` | Yes (first interactive session) |
| Community | `claude-community` | No |
| Third-party | Anything else | No |

**5. Scope matrix**

| Scope | Who | Recorded in |
|---|---|---|
| User | You, all projects | user settings |
| Project | Whole repo | `.claude/settings.json` (committed) |
| Local | You, this repo | local settings |

**6. Always-on cost checklist:** context tokens every turn · MCP processes running · hooks firing · your privileges.

## Short quotes
1. "It's a catalog, not a hosted store." — *Get plugins from a marketplace*
2. "An enabled plugin is part of every session, not only the sessions where you use it." — *What an enabled plugin adds*
3. "what the plugin runs, it runs as you." — *What an enabled plugin adds*

## Q&A
1. **What is a Claude Code plugin?** A folder of components (skills, agents, hooks, MCP servers) loaded as one unit.
2. **Where does the manifest live?** `.claude-plugin/plugin.json`.
3. **What is a mod?** A plugin that includes a hooks module (JS-function hooks that can add panes and commands).
4. **Do skills need a plugin?** No. Plugins are for packaging and sharing several pieces.
5. **How do you try a plugin quickly?** Run `/plugin` and install from the Discover tab.
6. **Does an unused enabled plugin cost anything?** Yes. Its metadata uses context tokens, its MCP servers run and its hooks fire.
7. **When does the full skill text load?** Only when the skill is used.
8. **What is a marketplace file?** `.claude-plugin/marketplace.json`, which lists plugins and their sources.
9. **Is Claude Marketplace the same as a plugin marketplace?** No. It's a website, not something you add with `/plugin marketplace add`.
10. **Which marketplace is added automatically?** The official one, on the first interactive terminal session.
11. **What three layers must line up?** Settings, disk, session.
12. **What makes a marketplace "official"?** It uses an official name and comes from a `github.com/anthropics/` repo.
13. **Does project scope install for teammates?** It enables the plugin, but each person still installs it.
14. **Do cloud sessions load my local plugins?** No.
15. **How do you stop a plugin without removing it?** `/plugin` or `claude plugin disable`.

## Flashcards

| Front | Back |
|---|---|
| Plugin manifest path | `.claude-plugin/plugin.json` |
| Marketplace file | `.claude-plugin/marketplace.json` |
| Open plugin manager | `/plugin` |
| Tab for browsing plugins | Discover |
| Install ID format | `name@marketplace` |
| Example official plugin | `commit-commands@claude-plugins-official` |
| Plugin with a hooks module | Mod |
| Auto-added marketplace | `claude-plugins-official` (official) |
| Community marketplace name | `claude-community` |
| Disk location of installed plugins | `~/.claude/plugins/` |
| Dev load flag | `--plugin-dir` |
| Disable from shell | `claude plugin disable` |
| Project scope file | `.claude/settings.json` |
| Plugin privileges | Same as your user |
| Cloud sessions load local plugins? | No |
| Find idle plugins | Installed tab → Not used recently |
| Claude Marketplace is… | the claude.com/marketplace website |
| Standalone skill location | `~/.claude/skills/` |
