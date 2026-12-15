# Marketplace Reference — Study Notes

> **Source:** [Marketplace reference – Claude Code Docs](https://code.claude.com/docs/en/plugins/marketplace-reference)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source check:** The fetched text dropped some inline code and links (for example "Apart from the , an entry also accepts every ,"), so a few field lists had to be rebuilt from context. One possible inconsistency: the page says `engines` requires v2.1.323+, but also says versions v2.0.15–v2.1.75 reject the *whole* catalog when any entry has it. That leaves v2.1.76–v2.1.322 unexplained (they probably ignore the field). Check the live page.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Scope
This is a lookup page for maintainers and admins. It covers the catalog's fields, plugin entries, plugin sources versus marketplace sources, and the messages `claude plugin validate` prints.

### Marketplace file
The catalog lives at `.claude-plugin/marketplace.json`. The folder that contains `.claude-plugin/` is the **marketplace root**, and relative sources resolve from there. A user can register only one marketplace per name. Unknown keys are silently ignored at load time, but the validator warns about them.

### Reserved names
You can't use these names:
- the official Anthropic names, community names and directory names (unless the source is under github.com/anthropics/)
- lookalikes and names with non-ASCII characters
- names that are a near-respelling of a reserved name (a trailing dot, or a symbol other than `_` in place of a hyphen; v2.1.280+)
- internal names (`inline`, `builtin`, `skills-dir`, `synced`, `claude-plugin-test`)
- JavaScript object member names like `toString` (v2.1.296+)
- anything starting with `claudeai-`
- an `<owner>-<repo>` download-folder name that clashes with one already registered (v2.1.290+)

A registered marketplace that turns out to break these rules stops loading. Removing it also deletes its plugins' data.

### Top-level fields
`name` (letters, digits, `.`, `_`, `-`) and `owner.name` are required, and so is `plugins`. Each entry is validated on its own, so one bad entry doesn't fail the whole catalog. Optional fields: `$schema`, `description` (warned if missing), `version`, `metadata.*`, `metadata.pluginRoot`, `forceRemoveDeletedPlugins`, `allowCrossMarketplaceDependenciesOn` and `renames`.

### Plugin entries
Each entry needs `name` and `source`. It can also take any plugin manifest field, plus `category`, `tags`, `strict`, `relevance`, `dependencies`, `engines`, `defaultEnabled`, `displayName`, `metadata` (ignored by Claude Code), and `headers`/`headersHelper` (archive-only, v2.1.238+).

### Entry vs plugin.json
- **No `plugin.json`:** the entry acts as the manifest.
- **`plugin.json` present:** it is the manifest. Entry `mcpServers`, `lspServers`, `userConfig` and `channels` are ignored. `strict` decides what happens to the six component fields (commands, agents, skills, hooks, outputStyles, themes).
- **Strict true (the default):** entry components are appended. For hooks, the entry's matchers replace the manifest's for each event.
- **Strict false:** if the entry has any component field, that's a conflict and the plugin fails to load.
- **Entry hooks:** must be an inline object. A file path or array passes validation but errors at load time.
- **Display fields:** the entry's value wins. Before install, `plugin.json` can only be read for relative-path entries.

### Plugin sources
| Type | Key fields |
|---|---|
| Relative path | `./...`, or a bare name under `pluginRoot` |
| `github` | `repo`, `ref`, `sha` |
| `url` | git `url`, `ref`, `sha` |
| `git-subdir` | `url`, `path`, `ref`, `sha` (sparse/partial clone) |
| `npm` | `package`, `version`, `registry` (no install scripts) |
| `archive` | https `url`, `sha256` |
| `command` | `command`, `timeout` (1–600, default 60), `mode` |

If you set both `sha` and `ref`, the `sha` wins. It must be a full 40-character lowercase SHA. Some hosts, like CodeCommit, can't fetch by SHA. Relative paths can't contain `..` or backslashes. They only resolve for github/git/file/directory marketplace sources, not url or settings sources.

**Submodules (v2.1.295+):** only submodules that hold plugin files are fetched. A root plugin (`./`) gets all submodules or none, depending on whether anything points into one. Sparse checkouts fetch no submodules.

**npm:** git addresses, `file:` paths, aliases, tarballs hosted on git hosts, and http links are refused (except the user's own default registry).

**command:** runs from the user's home folder and must print one absolute path. It fails if the directory has no plugin content, is the session folder or one of its parents, is a UNC path, or (in copy mode) is over 256 MiB or 20k entries. **Copy mode** hashes the copied files to get the version. **Link mode** links the directory in place. It needs a stable path, a new path for new content, and bundled `node_modules`, and it doesn't work on Windows.

### Marketplace sources
These say where the catalog itself comes from. You get them from `marketplace add`, `extraKnownMarketplaces`, or the policy lists `strictKnownMarketplaces` (allow) and `blockedMarketplaces` (block). The same type names mean different things here: `url` is a JSON link (with headers), `git` is a clone, and `github` adds `path`/`sparsePaths`. Other types are `npm` (not implemented yet), `file`, `directory`, `settings` (an inline catalog), and the policy-only `skills-dir`, `hostPattern`, `pathPattern` and `owner/*`. You can pin `ref` to a full SHA (v2.1.324+, but not for reserved names). `skipLfs` is accepted but does nothing.

### Validation
`claude plugin validate <path>` points at the root or at the catalog file. Messages refer to entries by index (`plugins[1]`). Errors cover the name rules, duplicate names, a bad `engines` range, invalid source input, a missing `./`, `..` in a path, a helper without `strict:false`, and broken rename chains. Warnings cover unknown fields, an empty plugins list, a missing description, a version mismatch, headers on a non-archive entry, a missing sha256 with a helper, symlinks, and names Claude Desktop rejects. Some failures, such as hook file paths, only show up at load time.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Marketplace root | Folder containing `.claude-plugin/` | The shop's front door |
| 2 | Plugin source | Where one plugin is fetched from | Where one toy comes from |
| 3 | Marketplace source | Where the catalog is fetched from | Where the menu comes from |
| 4 | Reserved names | Names you can't claim | Names already taken by the teacher |
| 5 | Impersonation check | Blocks lookalike official names | No pretending to be the principal |
| 6 | `owner` | Maintainer object; name required | Whose shop it is |
| 7 | Per-entry validation | One bad entry doesn't sink all | One bad apple stays alone |
| 8 | `metadata.pluginRoot` | Base folder for bare names | The default toy shelf |
| 9 | `allowCrossMarketplaceDependenciesOn` | Allowed external dependency marketplaces | Friends' shops you can borrow from |
| 10 | `strict` | Whether plugin.json is authoritative | Who has the final say |
| 11 | Component fields | commands, agents, skills, hooks, outputStyles, themes | The toy's parts |
| 12 | Manifest conflict | strict false + entry components | Two instruction sheets disagree |
| 13 | `engines` | Supported Claude Code semver range | "Ages 5 and up" |
| 14 | `defaultEnabled` | Starts on unless user says otherwise | Switched on out of the box |
| 15 | Display fields | Name, description, author etc. | The label on the box |
| 16 | `github` source | owner/repo + ref/sha | From a GitHub toy box |
| 17 | `url` plugin source | Any git URL | From any toy box address |
| 18 | `git-subdir` | One folder of a repo, sparse | Just one drawer |
| 19 | `npm` source | Package, no install scripts | From the npm store, unopened |
| 20 | `archive` source | HTTPS zip + sha256 | A sealed parcel |
| 21 | `command` source | Local tool prints plugin path | A machine that builds the toy |
| 22 | Copy mode | Copy + hash directory | Photocopy the toy |
| 23 | Link mode | Use directory in place | Point at the real toy |
| 24 | `sha` pinning | Exact commit checkout | This exact version, forever |
| 25 | Submodule filtering | Only plugin-relevant submodules | Only open boxes you need |
| 26 | `extraKnownMarketplaces` | Settings map registering catalogs | A list of extra shops |
| 27 | `strictKnownMarketplaces` | Allowlist | Only these shops |
| 28 | `blockedMarketplaces` | Blocklist | Never these shops |
| 29 | `hostPattern`/`pathPattern` | Regex policy matchers | Rules like "any shop on this street" |
| 30 | `settings` source | Inline catalog in settings | Menu written on the wall |
| 31 | `sparsePaths` | Partial checkout directories | Only bring some shelves |
| 32 | `claude plugin validate` | Checks catalog, reports errors/warnings | A spell-checker for the menu |

## Frameworks and mental models

**1. Two kinds of source**
```
marketplace source ──> fetches marketplace.json
        └─ plugin entry.source ──> fetches each plugin
```

**2. Strict-mode matrix (paraphrased)**

| strict | plugin.json | entry components | outcome |
|---|---|---|---|
| any | no | any | entry is manifest |
| true | yes | any | merge (hooks replace per event) |
| false | yes | none | plugin.json only |
| false | yes | some | conflict, fails |

**3. Same name, different meaning**

| Name | Marketplace source | Plugin source |
|---|---|---|
| `url` | JSON link | git clone |
| `git` | git clone | — |
| `github` | repo + path | repo + sha |

**4. Can relative paths resolve?** github/git/file/directory → yes · url → no · settings → rejected.

**5. Pick a plugin source**
```
In this repo? → ./path
Other repo folder? → git-subdir
Whole GitHub repo? → github
Zip on a server? → archive (+sha256)
Generated locally? → command
```

**6. Policy-only values:** `hostPattern`, `pathPattern`, `skills-dir`, `owner/*`. These are valid only in the allowlist or blocklist.

## Short quotes
1. "Claude Code ignores an unknown top-level key or plugin-entry key rather than rejecting it" — *Marketplace file*
2. "one invalid entry doesn't fail the marketplace" — *Top-level fields*
3. "install scripts, such as preinstall... never run" — *npm plugin source*
4. "claude plugin validate doesn't report every failure." — *Failures that validation doesn't catch*

## Q&A
1. **Where does the catalog go?** `.claude-plugin/marketplace.json`.
2. **What do relative paths resolve from?** The marketplace root, not `.claude-plugin/`.
3. **What happens to a typo'd key?** It is ignored at load time. The validator warns about it.
4. **Why is `claude.code.plugins` refused?** It's another spelling of a reserved name.
5. **Which top-level fields are required?** `name`, `owner` (with its `name`) and `plugins`.
6. **What does `strict: false` with entry components do?** Causes a conflict, so the plugin fails to load.
7. **Which entry fields are ignored when `plugin.json` exists?** `mcpServers`, `lspServers`, `userConfig` and `channels`.
8. **What happens with an entry hooks file path?** It passes validation but errors when the plugin loads.
9. **If both `ref` and `sha` are set, which wins?** `sha`.
10. **Which source is best for a monorepo subfolder?** `git-subdir`.
11. **Do npm install scripts run?** No.
12. **Which command mode is blocked on Windows?** Link mode.
13. **How does link mode signal new content?** By printing a different path.
14. **Which marketplace source type isn't implemented?** `npm`.
15. **How do you stop refreshes moving off a reviewed commit?** Pin `ref` to the full SHA (v2.1.324+).
16. **What happens if the allowlist has no `skills-dir` entry?** Skills-directory plugins stop loading.
17. **How do validation messages identify an entry?** By its index, for example `plugins[1].source`.

## Flashcards

| Front | Back |
|---|---|
| Catalog path | `.claude-plugin/marketplace.json` |
| Name charset | letters, digits, `.` `_` `-`; must start alphanumeric |
| Prefix reserved for claude.ai | `claudeai-` |
| Default `strict` | `true` |
| Entry-only unread field | `metadata` |
| `engines` example | `{"claude-code": ">=2.1.400"}` |
| Relative path must start | `./` |
| SHA length | 40 lowercase hex |
| sha256 length | 64 hex |
| command timeout range | 1–600 s, default 60 |
| Copy-mode caps | 256 MiB / 20,000 entries |
| Allowlist key | `strictKnownMarketplaces` |
| Blocklist key | `blockedMarketplaces` |
| Wildcard owner | `owner/*` (v2.1.223+) |
| Sparse flag | `--sparse` → `sparsePaths` |
| No-op field | `skipLfs` |
| Validate command | `claude plugin validate <path>` |
| Helper needs | `"strict": false` |
