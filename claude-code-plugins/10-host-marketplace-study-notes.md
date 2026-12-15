# Host and Maintain a Marketplace — Study Notes

> **Source:** [Host and maintain a marketplace – Claude Code Docs](https://code.claude.com/docs/en/plugins/host-marketplace)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source check:** The fetched text had several gaps where link text was dropped (for example "Start with  to pick a host", "per ."). The meaning was clear from context, but check the live page for the linked section names.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Purpose of the page
This page is for the person who runs a marketplace. It covers putting your `marketplace.json` somewhere people can add it, giving access to a private one, and shipping updates and renames without breaking anyone's install. Writing the catalog is covered in "Create a marketplace". Org-wide control is covered in "Manage plugins for your organization".

### Host your marketplace
There are four hosting options. Each one has its own add command:
- **GitHub:** `/plugin marketplace add your-org/your-marketplace`. Users need git.
- **Other git hosts** (GitLab, Bitbucket, GHES): send the full `.git` URL, because `owner/repo` shorthand always means github.com.
- **Hosted JSON URL:** users only need HTTPS access, not git.
- **Shared directory:** users only need read access to the path.

To pin a branch or tag, add `#<ref>` to the end. Users install with `plugin@marketplace-name`. To register a marketplace for a whole repo, run `claude plugin marketplace add ... --scope project` once and commit `.claude/settings.json`.

### Hosting gotchas
- **URL-hosted catalogs:** only the JSON file is downloaded, so relative-path sources like `./plugins/x` fail. Use sources that can be fetched on their own (github, archive), or host in git.
- **Download limits:** the catalog JSON can be up to 5 MiB with a 10 s response time. An archive zip can be up to 256 MiB, 120 s and five redirects. Redirects must stay on https and can't point at loopback, link-local or metadata hosts. When a redirect goes to a different origin, your custom headers are dropped. Extraction is capped at 100k entries, 512 MiB per file, 1 GiB total and a 50× compression ratio.
- **Shared directories:** relative-path plugins are read in place. Edits show up at the next session or after `/reload-plugins`, with no version bump needed.
- **Git LFS:** clones never pull LFS content, so tracked files arrive as pointer files. Keep plugin files out of LFS.
- **Symlinks:** a link inside the plugin is kept as a link. A link to somewhere else in the marketplace is replaced by a copy of its target. A link outside the marketplace is skipped. For local-path or copy-mode command installs, only links inside the plugin are kept.

### Organization settings distribution
Team and Enterprise plans can sync the marketplace through claude.ai's GitHub/GitLab connection, so users' own git credentials aren't involved. The rules are stricter: the repo must be private or internal, only some source types are accepted, and a plugin with a top-level `bin/` folder is rejected. Put executables in `scripts/` and reference them with `${CLAUDE_PLUGIN_ROOT}`.

### Private access
Claude Code runs git without prompts and uses whatever credentials the user's machine already has. It has no token of its own, and the catalog has no field for one.
- `owner/repo` first probes SSH and falls back to HTTPS. Set `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` to skip the probe.
- SSH needs a key with no passphrase prompt (for example, loaded in ssh-agent) and the host already in `known_hosts`.
- HTTPS needs a credential that is already stored. The credential helper can't prompt, and askpass programs don't run. `gh auth login` + `gh auth setup-git` sets this up.

### Users without git accounts
These users can add a URL-hosted or directory marketplace. They can only install entries whose sources they can also reach: `archive` sources (pinned with `sha256`) or public https git repos. Keep `PREFER_HTTPS=1` in your instructions. The shell install command can fall back to HTTPS on its own, but in-session `/plugin` installs can't.

### Background auto-update and credentials
Auto-update is off by default. When it's on, the check uses existing helpers and never prompts. If the check finds new commits, or fails to reach the remote, Claude Code re-clones. If the re-clone fails, the old checkout stays. `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE=1` skips the re-clone when the remote can't be reached. A `GITHUB_TOKEN` in the environment does nothing unless a credential helper reads it.

### Company rollout
There are three roles. The owner keeps a private repo and sends instructions. The admin sets `extraKnownMarketplaces`, `enabledPlugins` and `autoUpdate` in managed settings. Each user needs stored credentials. People without git accounts can use archive sources, seeded plugin directories or org sync.

### Updates and versions
Users get a new copy only when the computed version changes. That version comes from `plugin.json` first, then the entry. Either bump `version` on every release or leave it out everywhere so commits are tracked. Setting it in both places means `plugin.json` silently wins, and the validator flags the mismatch. Local in-place loads ignore the version. To turn auto-update on, users enable it under Marketplaces in `/plugin`, or an admin sets `"autoUpdate": true`. Without it, users run `/plugin marketplace update <name>` or `claude plugin update`.

### Pinning, command changes and channels
- **Pinning:** use `ref`/`sha` on the entry, `#<ref>` on the add command, or `<plugin>--v<version>` tags for dependency ranges.
- **Command sources:** if you change a command source's command, its background runs stop. The user sees an Errors-tab entry and must re-accept the new command through `claude plugin update`.
- **Release channels:** host two catalogs with different `name` values that point at different refs. Make sure the versions differ, or leave `version` out.

### Rename or remove
The name is the plugin's identity. To change only the visible label, use `displayName`. For a real rename or a removal, add a top-level `renames` map from old name to new name, or to `null`. Claude Code rewrites the user, project and local settings keys but can't rewrite managed settings. Treat the map as append-only, because chains are followed from the oldest name. Run `claude plugin validate .` after editing it. `forceRemoveDeletedPlugins: true` uninstalls removed plugins at session start, except plugins installed only by managed settings.

### Authenticated archive downloads
You can set `headers` or a `headersHelper` command in two places: on the marketplace `url` source (covers archives on the same origin; output is cached for 60 s) or on a plugin entry (v2.1.238+, needs `"strict": false`). If both set the same header, the entry's value wins. Helper rules: at most 500 printable ASCII characters, prints one JSON object, exits 0 within 10 s, and runs through `sh`/`cmd.exe` from the config directory. Environment variables that look like credentials are removed when the command comes from the catalog or project settings. A helper is skipped when its command fails, the URL isn't https, a redirect leaves the origin, it's set in `--add-dir` settings, or managed policy blocks it. Routing headers like `Host`/`Cookie` are dropped. Users must accept an entry's helper for each single-plugin install or update. Bulk, dependency and background operations refuse it instead.

### Dependencies, suggestions and limits
Entries can declare `dependencies` and a `relevance` block. Suggestions only appear if an admin lists the marketplace in `pluginSuggestionMarketplaces`. Some things the catalog can't do: an allowlist, force-installs, per-audience entries, a deprecation flag, auto-update defaults or git credentials. Each has a workaround through managed settings or separate marketplaces.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Marketplace operator | Person who hosts and maintains a catalog | The shopkeeper |
| 2 | `marketplace.json` | Catalog file listing plugins | The shop's menu |
| 3 | `/plugin marketplace add` | Command users run to register a catalog | Walking into the shop |
| 4 | `#<ref>` suffix | Pins a branch or tag of the catalog | Picking which shelf |
| 5 | `--scope project` | Registers marketplace in committed repo settings | A sign on the classroom door |
| 6 | URL-hosted catalog | Only the JSON is downloaded | Getting the menu but not the kitchen |
| 7 | Download limits | Size/time/redirect caps on fetched files | The door is only so wide |
| 8 | Shared directory marketplace | Read in place; edits live | Toys on a shared shelf |
| 9 | Git LFS pointer files | LFS content isn't fetched | A picture of a toy, not the toy |
| 10 | Symlink handling | Kept, copied or skipped by target location | Shortcuts that work only nearby |
| 11 | Organization sync | claude.ai pulls the repo via org connection | The school buys toys for everyone |
| 12 | Top-level `bin/` rejection | Org sync refuses plugins with it | That box isn't allowed |
| 13 | Non-interactive git | Git runs with no prompts | Can't ask for the password |
| 14 | SSH probe | `ssh -T git@github.com` check | Knocking on the back door first |
| 15 | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` | Skip SSH, use HTTPS | Use the front door |
| 16 | Credential helper | Git tool that stores credentials | A keyring |
| 17 | Archive source | HTTPS zip, pin with `sha256` | A sealed parcel |
| 18 | Background auto-update | Unattended refresh, off by default | Toys update overnight |
| 19 | `KEEP_MARKETPLACE_ON_FAILURE` | Keep old checkout if remote unreachable | Keep yesterday's toys if shop's closed |
| 20 | Managed settings | Admin-controlled configuration | The principal's rules |
| 21 | Computed version | `plugin.json` then entry version | The toy's birthday number |
| 22 | Omit version | Track commits instead | Always the newest |
| 23 | Release channels | Two catalogs, different refs | Fast lane and safe lane |
| 24 | `displayName` | UI label, not identity | A nickname |
| 25 | `renames` map | Old→new or null migration | A forwarding address |
| 26 | Append-only renames | Never edit old entries | Don't erase old addresses |
| 27 | `forceRemoveDeletedPlugins` | Uninstall plugins removed from catalog | Taking back recalled toys |
| 28 | `headers` | Static HTTP headers for downloads | A permission slip |
| 29 | `headersHelper` | Command that prints fresh headers | A machine printing new slips |
| 30 | Credential-var stripping | Removes secret-like env vars for untrusted helpers | Emptying pockets at the door |
| 31 | Command acceptance | User approves helper per install | "Is it okay if I run this?" |
| 32 | `relevance` | Signals for plugin suggestions | Hints for when to recommend |
| 33 | `pluginSuggestionMarketplaces` | Admin list enabling suggestions | The approved recommender list |

## Frameworks and mental models

**1. Host → user needs**

| Host | User needs |
|---|---|
| GitHub | git (+ access if private) |
| Other git | git + full URL |
| JSON URL | HTTPS only |
| Shared dir | Read access |

**2. Protocol selector**
```
owner/repo ─> SSH probe ok? ─yes─> SSH
                   └─no──> HTTPS (or PREFER_HTTPS=1)
git@host:path ─> SSH      https://...git ─> HTTPS
```

**3. Symlink fate**

| Target | Result |
|---|---|
| Inside plugin | Kept as link |
| Elsewhere in marketplace | Copied in |
| Outside marketplace | Skipped |

**4. Versioning rule**
```
Set version? ─yes─> bump every release (else no update)
     └─no──> omit in BOTH places → track commits
Never set in both (plugin.json wins silently)
```

**5. Auto-update outcomes:** up to date → leave · new commits or unreachable → re-clone · re-clone fails → keep old.

**6. Header precedence:** entry header > marketplace-source header; helper output > static `headers` within one place.

**7. Rename lifecycle:** change name → add `renames` entry → validate → users migrated → keep entry forever.

## Short quotes
1. "changing it breaks every existing install" — *Rename or remove a plugin*
2. "The clone never downloads LFS content" — *Keep plugin files out of Git LFS*
3. "Claude Code has no git token of its own" — *Grant access to a private marketplace*
4. "Treat renames as append-only history." — *Migrate users with a renames map*

## Q&A
1. **Why send a full URL for GitLab?** Because `owner/repo` shorthand always means github.com.
2. **Why do relative paths fail in a URL-hosted catalog?** Only the JSON file is downloaded, so the paths have nothing to resolve against.
3. **What is the max catalog JSON size?** 5 MiB, with a 10-second response time.
4. **How do shared-directory edits reach users?** At the next session or after `/reload-plugins`, with no version bump.
5. **What happens to LFS files?** They arrive as pointer files.
6. **What does org sync reject?** Public repos, some source types, and plugins with a top-level `bin/` folder.
7. **How does Claude Code authenticate git?** With credentials already on the user's machine, and with no prompts.
8. **What fixes HTTPS auth on GitHub?** `gh auth login` and then `gh auth setup-git`.
9. **Why keep `PREFER_HTTPS=1` in your docs?** In-session `/plugin` installs don't fall back to HTTPS.
10. **Does `GITHUB_TOKEN` alone work?** No. A credential helper has to read it.
11. **Is auto-update on by default?** No. A user or an admin turns it on.
12. **Why isn't a new commit reaching users?** The version string didn't change.
13. **What if version is set in both places?** `plugin.json` wins and the validator warns.
14. **How do you run stable and latest channels?** Two catalogs with different names that point at different refs.
15. **How do you relabel without breaking installs?** Use `displayName`.
16. **What does a `null` renames target mean?** The plugin was removed.
17. **What requirement comes with an entry `headersHelper`?** `"strict": false`, on v2.1.238 or later.
18. **Why are bulk installs refused for helper plugins?** The helper command needs explicit acceptance for each single install.

## Flashcards

| Front | Back |
|---|---|
| Pin catalog ref | `owner/repo#stable` |
| Repo-wide registration | `--scope project` + commit `.claude/settings.json` |
| Archive zip limit | 256 MiB, 120 s, 5 redirects |
| Extraction total cap | 1 GiB, 50× ratio |
| Reload plugins | `/reload-plugins` |
| Org sync bin fix | Use `scripts/` + `${CLAUDE_PLUGIN_ROOT}` |
| Skip SSH probe | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` |
| Keep checkout on failure | `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE=1` |
| Manual catalog update | `/plugin marketplace update <name>` |
| Shell plugin update | `claude plugin update <plugin>@<mkt>` |
| Admin auto-update key | `"autoUpdate": true` in `extraKnownMarketplaces` |
| Version precedence | `plugin.json` over entry |
| UI-only rename | `displayName` |
| Migrate names | top-level `renames` |
| Uninstall removed | `forceRemoveDeletedPlugins: true` |
| Validate | `claude plugin validate .` |
| Helper limits | ≤500 chars, JSON, exit 0 in 10 s |
| Helper cache (url source) | 60 seconds |
| Dependency tag form | `<plugin>--v<version>` |
| Enable suggestions | `pluginSuggestionMarketplaces` |
