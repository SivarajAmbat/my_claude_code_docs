# Install and manage plugins — Study Notes

> **Source:** [Install and manage plugins – Claude Code Docs](https://code.claude.com/docs/en/plugins/install)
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

### Intro
Installing a plugin adds its skills, agents, hooks and MCP servers to Claude Code. This page covers installing, scopes, marketplaces and updates across the terminal, Desktop, IDEs and cloud sessions.

> ⚠️ **Source inconsistencies:** the fetched page lost many link labels and some sentence fragments (e.g. the `/plugin install` steps and some flag names are cut). The minimum versions also vary by feature: v2.1.265, .273, .275, .280, .281, .292, .337, .339. Check these against the live page.

### Install a plugin
Example: `commit-commands` (commit/push/PR commands).
- **Quick path (v2.1.339+):** `/plugin install commit-commands@claude-plugins-official` installs at user scope without asking for confirmation.
- **Review path:** `/plugin install <name>` or plain `/plugin` → details show *Will install*, *Last updated* and *Context cost* (Every turn vs When invoked, official marketplace only). Then pick user / project / local scope.
- **Result messages:** active now · active but an MCP server needs setup (Installed → Configure) · reload needed (`/reload-plugins`, or `--force` at the price of one uncached request) · load error (see the Errors tab).
- **Verify:** skills appear as `plugin:skill` (e.g. `/commit-commands:commit`), in the Installed tab, or in `claude plugin list` (Version/Scope/Status).
- Other marketplaces must be added first. The official one is pre-added.

### Choose an install scope
- **User** → `enabledPlugins` in `~/.claude/settings.json`.
- **Project** → `.claude/settings.json` (committed). This enables the plugin but doesn't download it. Each collaborator runs `claude plugin install <name>@<mkt> --scope project`.
- **Local** → `.claude/settings.local.json`.
- Some plugins ship turned off by default. Use `claude plugin enable <name>`.
- Precedence: **local > project > user**. Terminal, Desktop local sessions and VS Code share these files.

### JetBrains, non-interactive runs, Agent SDK
JetBrains: use the terminal steps. `claude -p`: `/plugin` is unavailable, but installed plugins still load. Manage them with `claude plugin` commands. Agent SDK: use its plugin option. Authors can test with `--plugin-dir`.

### Plugins from your claude.ai account
Plugins you or your org enable on claude.ai sync in the background (terminal) or at session start (Cowork). They appear as `<name>@synced`. You can turn them off unless they are required. Local installs don't sync back up.

### Install from your shell
`claude plugin install` uses user scope by default (`--scope project|local`). Load it with a new session or `/reload-plugins`. On a fresh machine, run `claude plugin marketplace add anthropics/claude-plugins-official` first. Some plugins run an install command you must accept, which scripts need to handle (the flag name is cut off in the source).

### Add a marketplace
`/plugin marketplace add <source>` (short form: `/plugin market`). Sources: GitHub `owner/repo[#ref]`, full git URL `[#ref]`, local path (must start with `./` or `../`, otherwise it is read as GitHub) or an `https://` URL to `marketplace.json`. Confirm it on the Marketplaces tab.

### Add + install in one command
- Session (v2.1.275+): `/plugin install deploy-helper --marketplace your-org/plugins` (no spaces in the source).
- Shell (v2.1.292+): `claude plugin install deploy-helper --marketplace your-org/plugins`. The marketplace is always declared in user settings.
- Straight from git (v2.1.337+): `/plugin install your-org/deploy-helper`. There is no confirmation, so review the repo first.

### Private marketplaces
Claude Code uses your existing git credentials and never prompts. HTTPS uses credential helpers (`gh auth login`, Keychain). Prompts and askpass are off. SSH needs the host in `known_hosts` and a passphrase-free key, and it honours `GIT_SSH_COMMAND`/`core.sshCommand`. The `owner/repo` shorthand tries SSH first. `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` forces HTTPS.

### Marketplaces from claude.ai (v2.1.273+)
List them on the Marketplaces tab or with `claude plugin marketplace list` ("From claude.ai:"). Add with `claude plugin marketplace add --claudeai <name>`. The local name starts with `claudeai-`. If you sign out, it shows no plugins, but installed ones keep loading.

### Manage installed plugins
Installed tab: type to filter, **Space** enable/disable, **f** favorite, **Enter** details (Disable/Enable, Update now, Uninstall, Configure options for `userConfig`, Configure for a bundled MCP's `user_config`). Managed-scope plugins can't be changed. Uninstalling a project-enabled plugin offers *Disable for me* (writes false locally) or *Uninstall for everyone*. `claude plugin details <name>` shows the Always-on token cost. "Not used recently" points to cleanup candidates.

### Dependencies
Install pulls in dependencies at the same scope. Enable turns on installed dependencies, and fails if one is missing. Disable refuses if another plugin needs it and prints a chained command. Uninstall leaves auto-installed dependencies until `claude plugin prune`.

### Shell management
enable/disable act on the most specific scope that lists the plugin. install/uninstall default to user scope.

### Keep plugins updated
Auto-update is **on** for official names (except `knowledge-work-plugins`, `first-party-plugins`) and claude.ai marketplaces. It is **off** for community, third-party and local ones. Toggle it per marketplace on the Marketplaces tab. Update one plugin: Update now / `claude plugin update <p>@<m>`. There is no update-all. Use "Update marketplace" per marketplace. `claude plugin marketplace update` with no name refreshes listings only.

### Manage marketplaces
list / update / remove with `claude plugin marketplace …` or `/plugin marketplace …`. Removing a marketplace can uninstall its plugins.

### VS Code
`/plugins` dialog. A configure form appears for required options. Secrets are masked. Disable for me vs everyone. Uninstall through the trash icon or More actions. The Marketplaces tab can add, refresh and remove.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/plugin install` | In-session install command | Saying "I want that toy" |
| 2 | Discover tab | Browse plugins from added marketplaces | Toy catalog |
| 3 | Installed tab | List and manage installed plugins | Your toy shelf |
| 4 | Marketplaces tab | Manage catalogs; shows context cost | List of shops |
| 5 | Errors tab | Why a plugin failed to load | The "what broke" list |
| 6 | Context cost (Every turn / When invoked) | Token estimates for a plugin | How heavy the toy is to carry |
| 7 | `/reload-plugins` | Apply plugin changes in a running session | Shaking the toy box to refresh |
| 8 | `--force` reload | Reload even if it breaks the prompt cache | Refresh now, pay a little extra |
| 9 | User scope | `~/.claude/settings.json` enabledPlugins | Yours everywhere |
| 10 | Project scope | Committed `.claude/settings.json` | Shared with the class |
| 11 | Local scope | `.claude/settings.local.json` | Yours in one room |
| 12 | Scope precedence | local > project > user | Closest rule wins |
| 13 | Default-off plugin | Installed but disabled by its author | Toy still in its wrapper |
| 14 | `claude plugin list` | Shell view of version, scope and status | Checking the shelf from outside |
| 15 | `claude -p` | Non-interactive run; no `/plugin` | Robot mode, no menus |
| 16 | Synced plugins | From claude.ai, ID `name@synced` | Toys mailed from your online account |
| 17 | `/plugin marketplace add` | Register a catalog | Adding a shop to your list |
| 18 | `#ref` | Pin a branch or tag in a source | Always buy from this edition |
| 19 | `--marketplace` | Add the marketplace and install in one go | Find the shop and buy in one trip |
| 20 | Private marketplace | Needs git credentials; never prompts | A members-only shop |
| 21 | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` | Force HTTPS for GitHub shorthand | Always use the front door |
| 22 | `--claudeai` | Add a marketplace listed on claude.ai | Shop your account already knows |
| 23 | `userConfig` / Configure options | Plugin options from the manifest | Toy settings knobs |
| 24 | Bundled MCP `user_config` | Settings for a plugin's MCP server | Batteries setup |
| 25 | Managed scope | Org-installed; can't change | The principal's toys |
| 26 | Disable for me / Uninstall for everyone | Choices for project-enabled plugins | Skip it vs remove it for all |
| 27 | `claude plugin details` | Shows the Always-on token cost | Weighing the toy |
| 28 | Dependencies | Plugins a plugin needs | Toys that come in sets |
| 29 | `claude plugin prune` | Remove leftover auto-installed dependencies | Tidying leftover pieces |
| 30 | Auto-update | Per-marketplace refresh of plugins | Toys that upgrade themselves |
| 31 | Update marketplace | Refresh one catalog plus its plugins | Restock from one shop |

## Frameworks and mental models

**1. Install decision path**
```
Plugin in official marketplace? ──no──> add marketplace (or use --marketplace)
        │ yes
        ├─ trust defaults? ──> /plugin install name@mkt (user scope)
        └─ review first   ──> /plugin → details → choose scope
```

**2. Post-install status → action**

| Status | Action |
|---|---|
| Active now | Use it |
| MCP server needs setup | Installed → Configure |
| Reload needed | `/reload-plugins` (`--force` if needed) |
| Load error | Errors tab → troubleshoot |

**3. Marketplace source types**

| Source | Form |
|---|---|
| GitHub | `owner/repo#ref` |
| Any git | full clone URL `#ref` |
| Local | `./path` or `../path` |
| Hosted | `https://…/marketplace.json` |

**4. Scope precedence**
```
local (.claude/settings.local.json)
  overrides project (.claude/settings.json)
    overrides user (~/.claude/settings.json)
```

**5. Dependency behaviour**

| Action | Effect on dependencies |
|---|---|
| Install | Installed too, same scope |
| Enable | Enabled; fails if missing |
| Disable | Refused if still needed |
| Uninstall | Kept until `prune` |

**6. Auto-update defaults:** ON = official names (minus two) + claude.ai · OFF = community, third-party, local.

**7. Private auth:** HTTPS → credential helper · SSH → known_hosts + no passphrase · shorthand → SSH, then HTTPS.

## Short quotes
1. "Committing that entry turns the plugin on for your collaborators but doesn't download it to their machines." — *Choose an install scope*
2. "There's no command that updates every plugin at once." — *Update plugins now*
3. "Claude Code clones it with the git credentials already on your machine and never prompts" — *Add a private marketplace*
4. "the local setting overrides the project setting, and the project setting overrides the user setting." — *Choose an install scope*

## Q&A
1. **Fastest install of commit-commands?** `/plugin install commit-commands@claude-plugins-official`.
2. **What do the two context-cost numbers mean?** The per-message cost (Every turn) and the extra cost when skills or agents load (When invoked).
3. **What does "reload needed" mean?** Run `/reload-plugins`. Add `--force` to accept one uncached request.
4. **Where does user scope get recorded?** `enabledPlugins` in `~/.claude/settings.json`.
5. **Does project scope install for teammates?** No. Each runs `claude plugin install … --scope project`.
6. **Which scope wins on conflict?** Local, then project, then user.
7. **Can you use `/plugin` in `claude -p`?** No, but installed plugins load. Use `claude plugin` commands.
8. **How do claude.ai plugins appear?** As `<name>@synced`.
9. **Why must local marketplace paths start with `./`?** A bare `name/name` is read as a GitHub repo.
10. **How do you add and install in one step?** Use `--marketplace <source>` on the install command.
11. **How are private repos authenticated?** With existing git credentials. There are no prompts.
12. **How do you force HTTPS for GitHub shorthand?** `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.
13. **What happens when you uninstall a plugin the project enables?** You choose Disable for me or Uninstall for everyone.
14. **What does disabling a needed dependency do?** It's refused, and you get a chained disable command.
15. **Which marketplaces auto-update by default?** Official names (except two) and claude.ai ones.
16. **How do you update all plugins?** You can't in one command. Use Update marketplace for each one.
17. **Risk of removing a marketplace?** It can uninstall that marketplace's plugins.
18. **VS Code plugin command?** `/plugins`.

## Flashcards

| Front | Back |
|---|---|
| Install in session | `/plugin install name@mkt` |
| Install from shell | `claude plugin install name@mkt` |
| Shell default scope | User |
| Change scope flag | `--scope project\|local` |
| Apply changes | `/reload-plugins` |
| Local scope file | `.claude/settings.local.json` |
| Synced plugin ID | `<name>@synced` |
| Add marketplace | `/plugin marketplace add <source>` |
| Short form | `/plugin market` |
| Pin a version | `#ref` (e.g. `#v1.2.0`) |
| One-step add + install | `--marketplace <source>` |
| Bootstrap official mkt | `claude plugin marketplace add anthropics/claude-plugins-official` |
| claude.ai marketplace flag | `--claudeai` |
| claude.ai mkt name prefix | `claudeai-` |
| Prefer HTTPS env var | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` |
| Toggle in Installed tab | Space |
| Favorite key | f |
| Token footprint command | `claude plugin details <name>` |
| Remove leftover deps | `claude plugin prune` |
| Update one plugin | `claude plugin update p@m` |
| VS Code dialog | `/plugins` |
| Enable a default-off plugin | `claude plugin enable <name>` |
