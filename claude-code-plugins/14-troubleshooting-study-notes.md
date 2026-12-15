# Troubleshoot Plugins — Study Notes

> **Source:** [Troubleshoot plugins – Claude Code Docs](https://code.claude.com/docs/en/plugins/troubleshooting)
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

### How the page works
The page is a catalog of error messages grouped by the **stage that produces them**, which isn't always the command you ran. Each entry gives a cause and a fix, and placeholders like `<name>` stand in for real names. Search for the exact text you saw.

### Find where /plugin runs
- `/plugin` only works inside an interactive Claude Code terminal session.
  - In `claude -p`, the Agent SDK, or VS Code with arguments, you get "isn't available in this environment".
  - Typed in a shell, zsh/bash say "no such file or directory" and PowerShell says it isn't a cmdlet.
  - Fix: start `claude` first, or use `claude plugin install <p>@<m>` from the shell.
- "claude: command not found" is a CLI install/PATH problem, not a plugin problem.
- Commands that don't exist, and their real versions:
  - `claude plugin add` → `claude plugin marketplace add` or `claude plugin install`
  - `--project` → `--scope project`
  - `/install` → `/plugin install`
  - `marketplace.anthropic.com` → `anthropics/claude-plugins-official`
- Aliases that do work: `claude plugins`, `plugin remove` (for uninstall), `/plugins`, `/marketplace`.

### Add a marketplace
- **Official marketplace "not found":** it hasn't registered yet (you only used VS Code, policy blocks it, the autoinstall-off variable is set, or a retry is pending). Fix: `/plugin marketplace add anthropics/claude-plugins-official`.
- **Other "not found":** there's no lookup index for names. Ask the sender for the source. Names starting with `claudeai-` are claude.ai-hosted and are added with `--claudeai`.
- **Accepted source forms:** GitHub `owner/repo`, an http(s) URL, an SSH `user@host:path`, or a local path starting with `./`, `../`, `/` or `~`. Bare names and hostnames fail. The `owner/repo` shorthand is GitHub-only, so use a full clone URL for other hosts.
- **Path, file and name errors:**
  - "Invalid git URL": the protocol is unsupported or the address is ambiguous.
  - "Path does not exist": a relative path resolved against the current directory.
  - "Marketplace file not found": `.claude-plugin/marketplace.json` is missing.
  - Name rules: only letters, digits, `.`, `_`, `-`, starting with a letter or digit. JS object member names such as `constructor` are reserved.
- **Auth:** git prompts are disabled. SSH must work without a passphrase prompt and the host must already be in known_hosts (`ssh -T git@host`). For HTTPS, use a credential helper (`gh auth login`, `gh auth setup-git`). `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` skips SSH. A known_hosts failure happens because `StrictHostKeyChecking=yes`.
- **Windows** "git not found/unsafe location": install Git for Windows.
- **Timeouts:** clones get 120 s. Raise it with `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS`, or use `--sparse` for monorepos. v2.1.295+ fetches fewer submodules.
- **Offline refresh loops:** `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE=1`, or seeds for fully offline setups.
- **GHES:** a policy error needs an admin `hostPattern`. A claude.ai access error means your GitHub Enterprise account isn't connected.

### Install a plugin
- **"not found in marketplace":** with a refresh hint, run `/plugin marketplace update <m>`. With no hint, the name is probably wrong, so copy it from Discover. "Not found in any marketplace" means you didn't name the marketplace; add `@marketplace` so it refreshes first.
- **"already installed globally":** it's already at user or managed scope. The shell variant exits 0 and re-downloads a missing cache.
- **Folder collision:** ids that map to the same folder (punctuation normalized, or case differences on macOS/Windows) are refused. Uninstall the other plugin, or ask the maintainer to rename one.
- **Source and archive errors:**
  - Unsupported source type: update Claude Code.
  - Zip archive sha256 mismatch: publishers recompute the digest (`shasum -a 256` or `Get-FileHash`); installers refresh the catalog and ask the owner.
  - npm source must name a registry package or a tarball.
- **Reserved names:** a reserved official name from a non-`anthropics` source is "untrusted". Remove it and re-add it from the official repo.
- **"Added but ignored":** a network-drive location, `.`/`..` in the path, a bad URL, or a mismatch with `extraKnownMarketplaces`. Remove and re-add it, or declare it in user/managed settings.
- **Managed-takeover failures:** the declared source is unreachable, or `installed_plugins.json` is unreadable.
- **Manifest and path errors:**
  - Corrupt manifest = invalid JSON; invalid manifest = fails the schema. Check with `claude plugin validate`.
  - "Plugin directory not found" or "Marketplace directory not found": a missing relative-path folder.
- **Empty Discover / "No marketplaces configured":** add the official marketplace.
- **Same-name marketplace from a different source:** keep it, or remove it and retry.
- **Source doesn't match its settings entry:** sources must match type and every field. Add the declared ref, or edit the declaration.
- **`/plugin` menu failures:** if the reason was shortened, install from the plugin's details view to see the whole error.
- **"Could not move the new copy":** the folder was busy (a scanner or another session). Read whether the old copy was restored, then close other users and retry.
- **Dependency errors:** not installed, disabled, version out of range, conflicting ranges, no matching `<name>--v*` git tag, a dependency in another marketplace (install it yourself at the same scope), or non-essential traffic turned off. Use `claude plugin list --json` for `errors`/`errorDetails`.

### Installed but not working
- **Skills don't appear:** run `/reload-plugins`, then check the plugin's details pane. An install that says "Run /reload-plugins to apply" gets an automatic reload. MCP or LSP changes need `--force` because they invalidate the prompt cache.
- **Dependency packages:** if `node_modules` wasn't installed, retry with `claude plugin update`. An unsupported lockfile or a missing package manager blocks it.
- **"not cached":** reinstall (`--scope project` if a repo enables it).
- **`installed_plugins.json` problems:**
  - Unreadable record: run `claude update`, or uninstall with the version that wrote it, or delete the record.
  - Invalid file: it's rebuilt and the old copy is kept.
  - Invalid keys: those records are dropped.
- **Settings file with an error:** the whole file is ignored. Fix the named key.
- **Disabled but still loads:** a higher-precedence source re-enables it, or claude.ai marks it required.
- **"on in project settings but isn't installed":** install it with `--scope project`.
- **Windows uninstall leaves a record:** two path spellings exist, so run the uninstall twice.
- **"Version: unknown":** update the CLI, the marketplace, then the plugin.
- **Hooks:** load errors (bad JSON, missing `hooks` key or path), "hook failed" stderr (node missing, unquoted `${CLAUDE_PLUGIN_ROOT}`), or a missing plugin directory, which `/reload-plugins` fixes.
- **MCP:** missing env vars, an unset `${user_config.*}` (`/plugin configure`), a server skipped until configured, a 15-minute back-off after a failure (Reconnect in `/mcp`), and cache paths that differ from `--plugin-dir` paths.
- **LSP:** the binary must be on PATH. If it's too heavy, disable it. Monorepo false positives are harmless.

### Build a plugin
- **Path problems:**
  - "commands path not found": check the absolute path shown.
  - `--plugin-dir` at a marketplace root loads nothing; point it at the plugin folder itself.
  - Files outside the plugin dir are missing after the cache copy.
- **Windows** Git Bash hooks get forward-slash `${CLAUDE_PLUGIN_ROOT}`. Use exec form or `"shell": "powershell"` for native paths.
- **Skills:**
  - Skills entries must be directories, not a `SKILL.md` file.
  - A skill that never auto-invokes: check `disable-model-invocation`, a weak description, or a description cut short. Measure with `claude plugin eval`.
- **userConfig prompts:** dialogs appear in sessions and VS Code, but `claude plugin install` never prompts. Pass `--config KEY=VALUE` or use `/plugin configure`.
- **`claude plugin validate` messages:** missing manifest, bad JSON, missing paths, `..` traversal, skills-as-file, case/Unicode clashes, bad frontmatter, reserved names, invalid `engines` range, unknown fields.
- Conflicting manifests (plugin.json and the marketplace entry both define components).

### Host a marketplace
- Relative plugin paths fail in URL-hosted marketplaces. Use github sources or host the marketplace in git.
- Root-plugin submodule files can be missing because only referenced submodules are fetched. Write the paths out in full.
- Validation errors (duplicate names, `..`, control characters, id rules) versus warnings (no plugins, no description, not kebab-case, version mismatch, names reserved or rejected by Claude Desktop).

### Blocked by your organization
- "source is blocked by enterprise policy": read the message tail to tell an allowlist from an empty allowlist or a github.com shorthand tip.
- "not in the allowed marketplace list" or a blocklisted marketplace.
- Plugin or dependency blocked by policy.
- `--plugin-dir` disabled by `disableSideloadFlags`.
- `~/.claude/skills` plugins blocked.
- Command-sourced plugins disabled.
- Seed-managed marketplaces can't be updated or removed.

In all of these cases, ask your admin about the named setting.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Stage-based lookup | Errors grouped by the stage that emits them | Find the boo-boo by where it happened |
| 2 | `/plugin` | Interactive panel inside a Claude session only | A button that only works inside the game |
| 3 | `claude plugin …` | Shell CLI for plugin tasks | The grown-up remote outside the game |
| 4 | Marketplace source forms | owner/repo, URL, SSH, local path | The kinds of address a shop can have |
| 5 | Official marketplace | `anthropics/claude-plugins-official` | The main toy store |
| 6 | `claudeai-` prefix | A claude.ai-hosted marketplace, added with `--claudeai` | A shop that lives on the website |
| 7 | Non-interactive git | Prompts and askpass disabled during clones | Claude can't ask you for a password |
| 8 | known_hosts | Accepted SSH host keys; strict checking | A list of friends' faces |
| 9 | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` | Skips SSH for GitHub shorthand | Use the front door, not the side door |
| 10 | `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` | Raises the 120 s clone limit | More time to carry the box |
| 11 | `--sparse` | Clones only some directories | Grab only the toys you need |
| 12 | `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE` | Keeps the old checkout when offline | Keep yesterday's catalog |
| 13 | Plugin id rules | Letters, digits, `.`, `_`, `-`; start with a letter or digit | Name tags with only allowed letters |
| 14 | Reserved names | JS member names and official Anthropic names | Names you're not allowed to use |
| 15 | Stale catalog | Local copy out of date; refresh it | An old catalog missing new toys |
| 16 | Folder collision | Two ids map to one folder | Two kids, one cubby |
| 17 | sha256 pin | Integrity check for zip plugins | A seal to prove the box wasn't swapped |
| 18 | Added but ignored | Marketplace entry failed a safety check | A shop on the list that's closed |
| 19 | `installed_plugins.json` | Record of installs | The toy inventory sheet |
| 20 | Corrupt vs invalid manifest | Bad JSON vs schema failure | Scribbled sheet vs wrong boxes ticked |
| 21 | `claude plugin validate` | Checks manifests and hooks before publishing | Spell-check for plugins |
| 22 | `/reload-plugins` | Reloads plugins; `--force` for MCP/LSP changes | Turn it off and on again |
| 23 | Dependency errors | Missing, disabled, version or tag problems | A toy that needs batteries you don't have |
| 24 | `claude plugin list --json` | Machine-readable errors and codes | A detailed report card |
| 25 | `${CLAUDE_PLUGIN_ROOT}` | Plugin's install path; quote it | The plugin's home address |
| 26 | Plugin cache | Installed copy; paths outside the plugin break | The copy in the toy box, not the original |
| 27 | `--plugin-dir` | Loads a local plugin for one session | Playing with a toy before buying it |
| 28 | userConfig | Plugin options; `--config` or `/plugin configure` | Settings knobs on the toy |
| 29 | `disable-model-invocation` | Stops Claude auto-using a skill | A toy only you can turn on |
| 30 | Enterprise policy block | Managed settings refuse a source or plugin | The school says no |
| 31 | Seed-managed marketplace | Read-only, can't update or remove | A sealed box from the factory |

## Frameworks and mental models

**1. Triage by stage**
```
Where did it fail?
 ├─ Typing /plugin           → "Find where /plugin runs"
 ├─ Adding a catalog         → "Add a marketplace"
 ├─ Installing               → "Install a plugin"
 ├─ After install            → "Installed but not working"
 ├─ Authoring / hosting      → "Build" / "Host a marketplace"
 └─ "enterprise policy" text → "Blocked by your organization"
```

**2. Wrong command → right command**

| Typed | Use |
|---|---|
| `claude plugin add X` | `claude plugin marketplace add X` |
| `--project` | `--scope project` |
| `/install p` | `/plugin install p@m` |
| `marketplace.anthropic.com` | `anthropics/claude-plugins-official` |

**3. Git auth checklist**

| Protocol | Must pass without a prompt |
|---|---|
| SSH | `ssh -T git@<host>`; host in known_hosts |
| HTTPS | `git -c core.askPass= ls-remote <url>` with a credential helper |
| Either | First confirm the repo exists and you can see it |

**4. "Not found" decision**
```
Marketplace not found? → add it (ask the sender for the source)
Plugin not found in <m>? → refresh hint? update the marketplace : check the spelling in Discover
Not found in any marketplace? → add @marketplace so it refreshes
```

**5. Installed but silent**
```
/reload-plugins → errors? open the /plugin Errors tab
             → no errors? check the details pane (does it list skills?)
             → MCP/LSP change? /reload-plugins --force
```

**6. Who fixes it**

| Problem | Fixer |
|---|---|
| Bad manifest, sha mismatch, npm source, name rules | Plugin or marketplace author |
| Auth, PATH, Git install, timeouts | You (the user) |
| Policy blocks | Admin |

## Short quotes
1. "Search for the exact message you saw." (intro)
2. "/plugin is a command you type inside a Claude Code session, not at the shell prompt." (zsh: no such file or directory)
3. "Claude Code has no index to look a marketplace name up in." (Marketplace "<name>" not found)
4. "Claude Code copies an installed plugin into its cache" (Server works with --plugin-dir but fails after install)
5. "Run the command again after each fix until it prints no errors." (claude plugin validate reports errors)

## Q&A
1. **Why does `/plugin` fail in `claude -p`?** It only runs in an interactive terminal session. Use `claude plugin install` instead.
2. **What does "zsh: no such file or directory: /plugin" mean?** You typed it at the shell, not inside Claude.
3. **Correct form of `--project`?** `--scope project`.
4. **How do you fix "Marketplace claude-plugins-official not found"?** `/plugin marketplace add anthropics/claude-plugins-official`.
5. **Why can't Claude find a marketplace by name alone?** There's no name index. You need its source.
6. **Which source forms are valid?** GitHub owner/repo, an http(s) URL, an SSH URL, or a local path starting with `./`, `../`, `/` or `~`.
7. **Why do clones fail with "Cannot prompt"?** Claude disables git prompts, so credentials must work non-interactively.
8. **How do you fix a known_hosts error?** Run `ssh -T git@<host>` once, or use the https URL.
9. **How do you raise the clone timeout?** `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` (in ms; the default is 120 s).
10. **What's the first step for "not found in marketplace" with a refresh hint?** `/plugin marketplace update <m>`.
11. **What causes "would share its folder"?** Two ids normalize to the same folder name.
12. **Who fixes a sha256 integrity failure?** The publisher recomputes the pin; installers refresh and ask the owner.
13. **Corrupt vs invalid manifest?** Corrupt is invalid JSON; invalid is a schema failure.
14. **The plugin installed but its skills are missing. Now what?** `/reload-plugins`, then check the details pane.
15. **When is `--force` needed on reload?** When MCP or LSP tools change, because the prompt cache is invalidated.
16. **Why do hooks break at paths with spaces?** `${CLAUDE_PLUGIN_ROOT}` isn't quoted.
17. **Why does `--plugin-dir` at a marketplace root load nothing?** It must point at a plugin folder.
18. **Does `claude plugin install` prompt for userConfig?** No. Use `--config KEY=VALUE` or `/plugin configure`.
19. **Why does a disabled plugin still load?** A higher-precedence source (managed or project) enables it.
20. **What does "blocked by enterprise policy" mean for you?** Ask the admin about the named managed setting.

## Flashcards

| Front | Back |
|---|---|
| `/plugin` works only in… | An interactive Claude Code terminal session |
| Shell install command | `claude plugin install <p>@<m>` |
| Uninstall alias | `claude plugin remove` |
| Official marketplace source | `anthropics/claude-plugins-official` |
| claude.ai marketplace add | `claude plugin marketplace add --claudeai <name>` |
| Prefer HTTPS variable | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` |
| Default clone timeout | 120 seconds |
| Timeout variable | `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` |
| Offline keep-checkout variable | `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE=1` |
| Expected marketplace file | `.claude-plugin/marketplace.json` |
| Plugin manifest file | `.claude-plugin/plugin.json` |
| Allowed id characters | Letters, digits, `.`, `_`, `-`; start with a letter or digit |
| Refresh a catalog | `/plugin marketplace update <m>` |
| Validate a plugin | `claude plugin validate <dir>` |
| Machine-readable errors | `claude plugin list --json` |
| Reload with MCP changes | `/reload-plugins --force` |
| Set options from the shell | `--config KEY=VALUE` |
| Configure in a session | `/plugin configure <p>@<m>` |
| Hash a zip (PowerShell) | `Get-FileHash -Algorithm SHA256` |
| Auth setup for GitHub HTTPS | `gh auth login` + `gh auth setup-git` |
| Skills entry must be… | A directory containing SKILL.md |
| Stop auto-invocation | `disable-model-invocation: true` |
| Native Windows hook paths | Exec form or `"shell": "powershell"` |

## Source consistency flags
- The captured page text had many truncated sentences where links were stripped (for example the "Blocked by your organization" sub-entries, the language-server entries and "Hook loads but never fires"). Several fixes there are incomplete in my capture, so check the live page.
- The `installed_plugins.json` "rebuilt" entry omits the backup filename in the capture.
