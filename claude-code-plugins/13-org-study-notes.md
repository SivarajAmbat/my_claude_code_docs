# Manage Claude Code Plugins for Your Organization — Study Notes

> **Source:** [Manage Claude Code plugins for your organization – Claude Code Docs](https://code.claude.com/docs/en/plugins/org)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)
7. [Source consistency flags](#source-consistency-flags)

## Summary

### Purpose and audience
An admin-facing page. Managed settings let an organization decide which plugins Claude Code installs and permits on every machine, and users can't override them. Most keys only take effect when delivered as managed settings. Personal installs and claude.ai/Cowork plugin controls are covered elsewhere. The page follows a typical rollout order: pre-install, restrict, then audit.

### Pre-install and require plugins
- A **marketplace** is a plugin catalog fetched from a git repo, URL or local path.
- Fleet installs pair two keys: `extraKnownMarketplaces` (register the catalog) and `enabledPlugins` (which plugins to install/enable, written `plugin@marketplace`).
- **Delivery mechanisms:** server-managed settings (claude.ai admin console; needs the Owner role), MDM (macOS plist / Windows registry string), or a `managed-settings.json` file, which can be split with a `managed-settings.d/` drop-in folder. Server-managed suits Teams/Enterprise orgs without full MDM coverage.
- **Only one source wins by default:** server-managed → MDM → file. If server-managed delivers *any* key, even an unrelated one, plugin keys from MDM/file are ignored on that machine.
- Force-enabled plugins install at the next session start. Users can't disable them, because managed settings outrank every other scope. Setting a plugin to `false` blocks it everywhere and hides it.
- Each marketplace entry has a `source` object (github, git, url…) and an optional `autoUpdate`. Private git repos need read access per user (git runs non-interactively with stored credentials).
- A managed marketplace entry fully replaces a same-name lower-precedence entry. The fields aren't merged.
- The official `claude-plugins-official` marketplace is declared implicitly when you enable one of its plugins.

### Per-repository requirements
You can put the same keys in a repo's `.claude/settings.json`. Marketplace entries there only apply in **trusted** folders: after the trust dialog in interactive sessions, or, for `-p`, if trust was already accepted or `hasTrustDialogAccepted` is set in `~/.claude.json`. Repo-level `enabledPlugins` doesn't install anything. Contributors still run `claude plugin install <name>@<mkt> --scope project`. Relative local paths resolve against the main checkout, and worktrees share it.

### Surfaces and timing
- In the interactive terminal, managed keys apply at session start.
- In `-p`/CI, installs run in the background, so a plugin can be missing from the first turn. Set `CLAUDE_CODE_SYNC_PLUGIN_INSTALL=1` to make the run wait.
- Anthropic-hosted cloud sessions only receive server-managed settings.
- To verify: run `/plugin`, or check the init event of `claude -p --output-format stream-json --verbose`.

### Seed containers and CI
For images that can't clone at runtime, build a seed with `CLAUDE_CODE_PLUGIN_CACHE_DIR=/opt/claude-seed` plus marketplace add/install, then set `CLAUDE_CODE_PLUGIN_SEED_DIR` at runtime. Use `:`/`;` to list several seeds. Seed rules:
- Seeds are read-only and auto-update is forced off.
- Plugins in a seed still need `enabledPlugins`.
- Marketplace update/remove on a seed marketplace fails.
- The allowlist and blocklist still apply.

For private repos in CI, set up a git credential helper. On GitHub Actions, use `GH_TOKEN` and `gh auth setup-git`. A cross-repo marketplace needs a PAT or app token. For fully offline fleets, combine seeds and shared-mount directory sources with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.

### Restrict what users can install
- `strictKnownMarketplaces` (an allowlist, alias `allowedMarketplaces`) and `blockedMarketplaces` (a blocklist, checked first) match the **marketplace source**, not individual plugins.
- Both lists are enforced before downloads and again at session start. Installed plugins from sources that no longer match stop loading.
- Lists set in the claude.ai console are also checked when someone adds a git marketplace on claude.ai, but not for earlier additions or uploads.
- `disableSideloadFlags` blocks `--plugin-dir`, `--plugin-url`, `--agents` and similar flags.
- Control matrix highlights:
  - `syncClaudeAiPlugins: false` stops synced claude.ai plugins in the terminal.
  - `disableCommandPluginSources` blocks command-sourced plugins.
  - `allowManagedHooksOnly` limits which hooks run.
  - `allowManagedPermissionRulesOnly` ignores a plugin's `allowed-tools`.
  - `strictPluginOnlyCustomization` blocks user/project skills, agents, hooks and MCP servers.
  - `pluginSuggestionMarketplaces` and `pluginTrustMessage` control suggestions and the trust-warning text.
  - `allowedChannelPlugins` sets which plugins may push channel messages.
  - `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` stops auto-registration of the official marketplace.
  - `allowManagedModsOnly` stops non-org mods from running hooks.
- Aliases (`allowedMarketplaces`, `additionalMarketplaces`) need v2.1.232+. If both spellings are set, the canonical key wins.

### Allowlist matching
Entry types: github (with an owner wildcard `org/*`, v2.1.223+), git, url, file/directory (absolute paths), `hostPattern` and `pathPattern` (regexes that should be anchored), and `skills-dir`. Allowlist matching is **exact**: `ref`/`path` must match, and a `.git` suffix, trailing slash or ssh vs https all count as different values. Prefer `hostPattern` when a repo can be cloned by several URLs. If you set any allowlist without a `skills-dir` entry, skills-directory plugins stop loading. claude.ai-hosted marketplaces match through a hostPattern for claude.ai (v2.1.273+). An empty `[]` locks out everything except synced plugins.

### Blocklist matching
Blocklist matching is **broader**: git URLs are canonicalized, github and git forms are equivalent, owner wildcards are case-insensitive, and an entry without a ref blocks all refs.

### Common policy: official marketplace plus your own
Allowlist both marketplaces plus `skills-dir`, register both explicitly with `extraKnownMarketplaces`, force-enable your plugins, and set `disableSideloadFlags: true`. Explicit registration matters because:
- the allowlist doesn't register anything;
- the official marketplace only self-registers in interactive terminals;
- a blocked attempt is remembered and not retried.

### Exempting allowed-tools frontmatter
With `allowManagedPermissionRulesOnly` (v2.1.284+), `allowed-tools` is still honored for exempt sources: marketplaces declared in managed settings, the org's claude.ai marketplaces, Anthropic sources, and session-only plugins.

### Update policy
- A managed `autoUpdate` per marketplace locks the user's toggle.
- `DISABLE_AUTOUPDATER=1` in the managed `env` stops all updates. Add `FORCE_AUTOUPDATE_PLUGINS=1` to keep plugin updates while freezing the CLI. Command-sourced plugins aren't covered.
- Release channels: host stable/latest marketplaces on different refs and assign them per group (separate endpoint settings, gateway policies, or Enterprise group configs). Group configs don't merge, so list everything each group needs.

### Recommend, audit, limits, troubleshoot
- **Suggestions** need the marketplace registered, named in `pluginSuggestionMarketplaces`, and its source declared.
- **Audit:** the OTel events `claude_code.plugin_installed` and `claude_code.plugin_loaded` (third-party names are redacted unless `OTEL_LOG_TOOL_DETAILS=1`). The Enterprise Analytics API is `GET /v1/organizations/analytics/plugins`.
- **Can't enforce:** per-user targeting, blocking a single entry via the allowlist (use `enabledPlugins: false` instead), hiding `/plugin`, gating `--plugin-dir` through the allowlist, or setting these keys from the claude.ai plugins page.
- **Troubleshoot:**
  - Invalid JSON in the managed file means Claude Code won't start.
  - Check `/status` for "Enterprise managed settings".
  - Read the "blocked by enterprise policy" messages.
  - A plugin that "still loads" after being disabled is being re-enabled by another source.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Managed settings | Org policy that users can't override | House rules from the grown-ups |
| 2 | Marketplace | Plugin catalog from a git repo, URL or path | A toy catalog |
| 3 | `extraKnownMarketplaces` | Registers a marketplace on each machine | Putting the catalog on every desk |
| 4 | `enabledPlugins` | `name@mkt: true/false`; force-enables or blocks | "Everyone gets this toy" or "nobody does" |
| 5 | Server-managed settings | Policy from the claude.ai admin console | Rules sent by the head office |
| 6 | MDM policy | Plist/registry policy pushed to devices | Rules glued in by IT |
| 7 | `managed-settings.json` | System-path policy file | Rule sheet in a locked drawer |
| 8 | `managed-settings.d/` | Drop-in folder for split policy files | Each team adds its own page |
| 9 | Source precedence | Server → MDM → file; first one wins | The first boss who speaks decides |
| 10 | Workspace trust | Repo marketplaces apply only in trusted folders | Only play at houses you know |
| 11 | `--scope project` | Installs a plugin for one project | A toy that stays in one room |
| 12 | `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` | Makes `-p` wait for installs | Wait until the toys arrive |
| 13 | Seed directory | Plugins baked in at build time, read-only | Packing toys before the trip |
| 14 | `CLAUDE_CODE_PLUGIN_SEED_DIR` | Points the runtime at the seed(s) | Telling Claude where the packed box is |
| 15 | `CLAUDE_CODE_PLUGIN_CACHE_DIR` | Installs into a custom directory (to build a seed) | Filling the box somewhere else |
| 16 | `strictKnownMarketplaces` | Allowlist of marketplace sources | Only these shops allowed |
| 17 | `blockedMarketplaces` | Blocklist; checked first, broader matching | Banned shops list |
| 18 | `hostPattern` / `pathPattern` | Regex entries for hosts or local paths | "Any shop on this street" |
| 19 | Owner wildcard | `org/*` matches all of an owner's repos | Every shop with this family name |
| 20 | `skills-dir` entry | Keeps skills-directory plugins loading under an allowlist | A permission slip for home-made toys |
| 21 | `disableSideloadFlags` | Rejects `--plugin-dir` and similar flags | No sneaking toys in the back door |
| 22 | `syncClaudeAiPlugins` | `false` stops synced claude.ai plugins in the terminal | Don't bring toys from the website |
| 23 | `allowManagedPermissionRulesOnly` | Ignores plugin `allowed-tools` unless the source is exempt | Only grown-ups grant permissions |
| 24 | `strictPluginOnlyCustomization` | Blocks user/project skills, agents, hooks and MCP servers | Only official kits allowed |
| 25 | `disableCommandPluginSources` | Blocks plugins built by running a command | No toys built by a mystery machine |
| 26 | `pluginSuggestionMarketplaces` | Marketplaces allowed to suggest plugins | Which shops can recommend toys |
| 27 | `pluginTrustMessage` | Text appended to the trust warning | A note from the boss on the warning label |
| 28 | `DISABLE_AUTOUPDATER` | Stops CLI and plugin auto-updates | Freeze all the toys as they are |
| 29 | `FORCE_AUTOUPDATE_PLUGINS` | Keeps plugin updates while the CLI is frozen | New toy parts, same toy box |
| 30 | Release channels | Stable vs early-access marketplaces per group | Tested toys vs brand-new toys |
| 31 | OTel plugin events | Install and load telemetry | A diary of which toys were used |
| 32 | Analytics API | Enterprise per-plugin usage counts | A report card of toy use |

## Frameworks and mental models

**1. Rollout pipeline**
```
Pre-install (register + enable) ──> Restrict (allow/block, sideload) ──> Audit (OTel, Analytics)
```

**2. Which managed source wins (default mode)**
```
Server-managed delivers any key? ── yes ──> use it (MDM/file plugin keys ignored)
          │ no
          ▼
MDM policy present? ── yes ──> use it
          │ no
          ▼
managed-settings.json (+ .d/ drop-ins)
```

**3. Allowlist vs blocklist matching**

| Aspect | Allowlist (`strictKnownMarketplaces`) | Blocklist (`blockedMarketplaces`) |
|---|---|---|
| Order | Checked second | Checked first (block wins) |
| URL variants | Exact; `.git`, trailing slash and ssh differ | Canonicalized; all variants match |
| github vs git | Different | Equivalent |
| Owner wildcard case | Case-sensitive | Case-insensitive |
| Missing ref/path | Doesn't cover sources that set one | Covers all refs and paths |

**4. Where keys apply by surface**

| Surface | Managed keys | Repo `.claude/settings.json` |
|---|---|---|
| Interactive terminal | At session start | Marketplaces after trust; enable at start |
| `-p` / CI | At start, installs in the background | Trusted folders only |
| Anthropic cloud | Server-managed only | See the cloud docs |

**5. Seed lifecycle**
```
Build: CACHE_DIR=/opt/seed → marketplace add → plugin install
Run:   SEED_DIR=/opt/seed + enabledPlugins → verify via stream-json init
```

**6. "Lock it down" recipe**

| Goal | Key |
|---|---|
| Only approved catalogs | `strictKnownMarketplaces` (+ `skills-dir`) |
| Make catalogs present | `extraKnownMarketplaces` |
| Ship required plugins | `enabledPlugins: true` |
| Ban one plugin | `enabledPlugins: false` |
| Stop sideloading | `disableSideloadFlags` |
| Stop claude.ai sync | `syncClaudeAiPlugins: false` |

## Short quotes
1. "Users can't override them." (intro)
2. "managed settings take precedence over every other scope." (Require a marketplace and its plugins)
3. "Claude Code never writes to the seed" (Seed containers and CI)
4. "The allowlist doesn't register anything" (Allow the official marketplace and your own)
5. "no key disables the command." (Plan for what managed settings can't enforce, about hiding `/plugin`)

## Q&A
1. **Which two keys pre-install plugins fleet-wide?** `extraKnownMarketplaces` and `enabledPlugins`.
2. **What are the three delivery mechanisms?** Server-managed settings, MDM policies, and the managed settings file.
3. **What role does server-managed setup need?** Owner in the Claude organization.
4. **Why might MDM plugin keys be ignored?** Server-managed settings delivered at least one key, so they win by default.
5. **Can a user disable a managed force-enabled plugin?** No. It still loads.
6. **Does repo-level `enabledPlugins` install the plugin?** No. Contributors run `claude plugin install … --scope project`.
7. **When do repo marketplace entries apply?** Only in trusted folders.
8. **How do you make `-p` wait for plugin installs?** Set `CLAUDE_CODE_SYNC_PLUGIN_INSTALL=1`.
9. **How do you verify plugins in CI?** Read the init event of `claude -p --output-format stream-json --verbose`.
10. **Are seed plugins enabled automatically?** No. You still need `enabledPlugins`.
11. **What do the allow/block lists match?** The marketplace source, not individual plugin entries.
12. **What happens if you set an allowlist without `skills-dir`?** Skills-directory plugins stop loading.
13. **What does `[]` as the allowlist do?** It blocks every marketplace, including the official one. Synced claude.ai plugins still need their own control.
14. **Why register the official marketplace explicitly?** It only self-registers in interactive terminals, and a blocked attempt isn't retried.
15. **How do you freeze CLI updates but keep plugin updates?** `DISABLE_AUTOUPDATER=1` plus `FORCE_AUTOUPDATE_PLUGINS=1` in the managed `env`.
16. **How do you block one plugin from an allowed marketplace?** Set it to `false` in managed `enabledPlugins`.
17. **How do you confirm the managed source loaded?** In `/status`, look for "Enterprise managed settings".
18. **Which OTel events track plugins?** `claude_code.plugin_installed` and `claude_code.plugin_loaded`.

## Flashcards

| Front | Back |
|---|---|
| Plugin id format | `plugin-name@marketplace-name` |
| Source precedence | Server-managed → MDM → file |
| Split file policy | `managed-settings.d/` |
| Repo plugin install command | `claude plugin install <n>@<m> --scope project` |
| Background-install wait flag | `CLAUDE_CODE_SYNC_PLUGIN_INSTALL=1` |
| Runtime seed variable | `CLAUDE_CODE_PLUGIN_SEED_DIR` |
| Seed build variable | `CLAUDE_CODE_PLUGIN_CACHE_DIR` |
| Seed path separators | `:` on Unix, `;` on Windows |
| Allowlist key and alias | `strictKnownMarketplaces` / `allowedMarketplaces` |
| Alias for `extraKnownMarketplaces` | `additionalMarketplaces` |
| Which list is checked first? | The blocklist |
| Owner wildcard minimum version | v2.1.223 |
| Block sideload flags | `disableSideloadFlags` |
| Stop synced claude.ai plugins | `syncClaudeAiPlugins: false` |
| Turn off one synced plugin | `"<name>@synced": false` |
| Stop official marketplace auto-registration | `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL=1` |
| Freeze all updates | `DISABLE_AUTOUPDATER=1` |
| Keep plugin updates only | `FORCE_AUTOUPDATE_PLUGINS=1` |
| Show third-party names in OTel | `OTEL_LOG_TOOL_DETAILS=1` |
| Analytics endpoint | `GET /v1/organizations/analytics/plugins` |
| Invalid managed JSON effect | Claude Code refuses to start |
| GitHub Actions private marketplace | `GH_TOKEN` + `gh auth setup-git` (PAT for cross-repo) |

## Source consistency flags
- The fetched text had gaps where inline links were stripped (for example "deliver them either as  from…" and "To apply every source instead, set …"). The key that applies every managed source isn't named in the capture, so check it on the live page.
- The control matrix says every key is managed-only "apart from" four, but then lists `allowedChannelPlugins` and `allowManagedModsOnly` with different delivery paths. Read it carefully.
