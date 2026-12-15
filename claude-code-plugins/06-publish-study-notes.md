# Publish and distribute a plugin — Study Notes

> **Source:** [Publish and distribute a plugin – Claude Code Docs](https://code.claude.com/docs/en/plugins/publish)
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
Publishing means listing a plugin in a marketplace — a JSON catalog of plugins and where to fetch them — so people install by name and get updates. Options: your own marketplace, Anthropic's directory, or just sharing the folder/.zip. Aimed at authors with a working plugin.

### Choose how to distribute
- **No marketplace:** recipients load the folder/.zip you send; no updates.
- **Own marketplace:** anyone who can reach the repo (can be private); needs `.claude-plugin/marketplace.json`; auto-update is off by default on the user side.
- **Anthropic's directory:** users add it on claude.ai or in Cowork and it syncs to Claude Code; needs a GitHub repo and a paid claude.ai plan; updates flow once published.

### Prepare for release (checklist)
1. **Permanent kebab-case name** (e.g. `deploy-helper`); use `displayName` for the label. Renaming = a different plugin.
2. **Versioning:** bump `version` every release, or omit it in a git marketplace to use the commit SHA. If you forget to bump, `claude plugin update` says it's already latest.
3. **Validate:** `claude plugin validate --strict ./your-plugin`; in CI `--strict` fails on warnings (drop it if you omit `version`). Component paths should start with `./`; use `${CLAUDE_PLUGIN_ROOT}` in hooks/MCP configs.
4. **Install from a local marketplace** via `claude plugin marketplace add ./path` and confirm it loads.
5. **Metadata:** `description`, `author`, `homepage` (valid URL), `repository`, plus a root `README.md`.
6. **Evals:** run `claude plugin eval` if you have tests.

### Share without a marketplace
Recipients clone/load the checkout, use `--plugin-url` with a release .zip, or `claude --plugin-dir ./deploy-helper` (folder or .zip) for one session. For every session, move the plugin under `~/.claude/skills/` (unless admins block it). Adding a `marketplace.json` unlocks install-by-name and updates.

### Ship with your own tool
CLI/SDK maintainers should have their installer print or run `claude plugin marketplace add <source>` then `claude plugin install <name>@<marketplace>`.

### Publish through your own marketplace
Commit `.claude-plugin/marketplace.json` to a git repo — no submission needed. In the plugin's own repo, one entry with `"source": "./"` and a matching name. Pick a distinctive marketplace name to avoid clashes. Repo privacy = marketplace privacy. Users install with `claude plugin marketplace add your-org/your-marketplace` + `claude plugin install deploy-helper@your-marketplace`, or in one step via `/plugin install … --marketplace …` (v2.1.275+) or `claude plugin install … --marketplace …` (v2.1.292+). Updates come via `claude plugin update` or opt-in auto-update (runs on a delay after session start).

### Submit to Anthropic's directory
One listing reaches claude.ai, Cowork and Claude Code. Requires a paid plan: Pro/Max/Ultra submit themselves; Team/Enterprise Owners submit (Enterprise Owners can grant a Directory permission via custom roles). Validate with `--strict`, but the portal has extra rules, so a clean local run isn't a guarantee. Check the component support table for what loads outside Claude Code. Submit at `claude.ai/directory/manage`. The official `claude-plugins-official` marketplace doesn't take portal submissions. Directory installs load in Claude Code as `<name>@synced`.

### Updates, tags, renames, removals
- **New version:** bump `version` and push.
- **Tag:** `claude plugin tag` creates `{name}--v{version}`; `--push` sends it. Needed when others pin ranges on you.
- **Earlier compatible release:** users on Claude Code versions outside your newest release's range can get an older compatible tag (they need v2.1.323+). Rules: tag every release, keep a compatible one in your five highest tags (pre-releases skipped), match entry and `plugin.json` names, put `engines` range in `plugin.json` not the entry, don't pin `ref`/`sha`, and suggest `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` for users without GitHub SSH keys. Test by installing an older Claude Code and looking for e.g. "Installed 1.4.0".
- **Rename/remove:** never rename; if unavoidable, use the marketplace `renames` map so installs migrate. Change `displayName` for cosmetic changes.
- **Dependencies:** list in `dependencies`; installing yours installs and enables them.

> ⚠️ **Source inconsistencies:** (a) The "Declare dependencies" section says the dependency must be from the *same* marketplace, but the dependencies page supports cross-marketplace dependencies via an allowlist. (b) Persisting a plugin by moving it under `~/.claude/skills/` (a skills folder) seems unusual and is worth verifying. (c) Several sentences are truncated by missing link text (e.g. the marketplace-file sentence "beside plugin.json.claude-plugin/, with one entry whose source, the repository root"), so some details are reconstructed.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Publishing | Listing a plugin in a marketplace | Putting your toy on the shop shelf |
| 2 | Marketplace | JSON catalog of plugins and sources | The shop's catalogue |
| 3 | `marketplace.json` | Marketplace file in `.claude-plugin/` | The catalogue page |
| 4 | Anthropic's directory | Catalog on claude.ai and Cowork | The big city toy store |
| 5 | No-marketplace sharing | Sending the folder or .zip | Handing a friend your toy directly |
| 6 | Auto-update | Per-marketplace background updating | Toys that refresh themselves |
| 7 | Permanent name | `name@marketplace` identity | A toy's name you can't change |
| 8 | kebab-case | `lowercase-with-dashes` naming | Words holding hands with dashes |
| 9 | `displayName` | Friendly label users see | A nickname |
| 10 | `version` | Release number in `plugin.json` | The toy's birthday count |
| 11 | Commit SHA versioning | Omit version; git commit identifies it | Using the receipt number as the version |
| 12 | `--strict` | Validation fails on warnings | A strict teacher |
| 13 | Path rules | Component paths start with `./` | Always say "from here" |
| 14 | Local marketplace | Folder marketplace for testing | A pretend shop at home |
| 15 | Metadata | description, author, homepage, repository | The toy's info tag |
| 16 | `claude plugin eval` | Runs test cases and scores | A test drive |
| 17 | `--plugin-dir` | Load for one session | Borrowing for one afternoon |
| 18 | `--plugin-url` | Load from a .zip URL | Borrowing from a link |
| 19 | `source: "./"` | Plugin is the repo root | "The toy is right here" |
| 20 | One-step install | `install … --marketplace …` | Joining the shop and buying at once |
| 21 | `claude plugin update` | Pull a newer version on request | Asking for the new model |
| 22 | Developer portal | `claude.ai/directory/manage` | The store's supplier desk |
| 23 | Paid plan requirement | Needed to submit to directory | You need a seller's licence |
| 24 | `<name>@synced` | Directory plugin in Claude Code | Toy delivered from your account |
| 25 | Release tag | `{name}--v{version}` | Stamped version sticker |
| 26 | Earlier compatible release | Older tag for older Claude Code | Keeping old batteries for old remotes |
| 27 | Five highest tags | Search depth for compatible release | Checking only the top five shelves |
| 28 | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` | Use HTTPS for tag lookup | Using the front door when you lack the side key |
| 29 | `renames` map | Migrates installs after a rename | A forwarding address |
| 30 | Component support table | What loads in which app | Which toys work in which playroom |

## Frameworks and mental models

**1. Distribution route chooser**

| Route | Reach | Needs | Updates |
|---|---|---|---|
| Folder / .zip | People you send it to | The folder | None |
| Own marketplace | Repo readers | `marketplace.json` | Manual or opt-in auto |
| Anthropic directory | claude.ai, Cowork, Claude Code | GitHub repo + paid plan | Yes, after publish |

**2. Pre-release checklist**
```
name (permanent, kebab) → version strategy → validate --strict
→ local marketplace install → metadata + README → evals
```

**3. Version strategy**

| Choice | Behaviour | Validate |
|---|---|---|
| Set `version` | Must bump every release | `--strict` OK |
| Omit `version` (git) | Commit SHA used | drop `--strict` |

**4. User install paths**
```
marketplace add <source> → plugin install <name>@<mkt>
        or  /plugin install <name> --marketplace <source>  (v2.1.275+)
        or  claude plugin install <name> --marketplace <source> (v2.1.292+)
```

**5. Directory submission roles**

| Plan | Who submits |
|---|---|
| Pro / Max / Ultra | You |
| Team | Owner |
| Enterprise | Owner, or members granted Directory permission |

**6. Change-type → action**

| Change | Action |
|---|---|
| New release | Bump version, push (tag if depended on) |
| New label | `displayName` |
| Unavoidable rename | `renames` map |
| Older Claude Code users | Tag earlier compatible release |

## Short quotes
1. "a renamed plugin is a different plugin to every existing install." — *Prepare your plugin for release*
2. "Once the file is in the repository, the plugin is published, with no submission form." — *Publish through your own marketplace*
3. "if the repository is private, the marketplace is private too." — *Control who can install*
4. "a clean local run doesn't guarantee a clean portal validation." — *Submit to Anthropic's directory*
5. "Never change a published plugin's name." — *Rename or remove a plugin*

## Q&A
1. **What does publishing mean here?** Listing a plugin in a marketplace so others install by name and get updates.
2. **Which route gives no updates?** Sending the folder or .zip.
3. **Is auto-update on by default for your own marketplace?** No, users turn it on.
4. **Why choose a name carefully?** Installs are keyed by `name@marketplace`; renaming breaks them.
5. **What if you set `version` but forget to bump it?** `claude plugin update` reports already-latest and users stay on the old copy.
6. **When should you drop `--strict`?** If you deliberately omit `version`.
7. **How can someone use a plugin every session without a marketplace?** Move it under `~/.claude/skills/`.
8. **What two commands should a CLI installer run?** `claude plugin marketplace add <source>` and `claude plugin install <name>@<marketplace>`.
9. **What `source` value publishes from the plugin's own repo?** `"./"`.
10. **Who can submit on an Enterprise plan?** Owners, or members granted Directory permission via a custom role.
11. **Does the official marketplace accept portal submissions?** No.
12. **How does a directory plugin appear in Claude Code?** As `<name>@synced`.
13. **When do you need release tags?** When other plugins pin version ranges on yours.
14. **How many tags does Claude Code try for an earlier compatible release?** Up to five, highest first.
15. **Where should the `engines` range live?** In `plugin.json`, not the marketplace entry.
16. **What env var helps users without GitHub SSH keys?** `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.
17. **How do you rename safely?** Add a `renames` map entry in the marketplace file.

## Flashcards

| Front | Back |
|---|---|
| Marketplace file | `.claude-plugin/marketplace.json` |
| Name style | kebab-case |
| User-facing label field | `displayName` |
| Strict validate | `claude plugin validate --strict ./your-plugin` |
| Local marketplace add | `claude plugin marketplace add ./path` |
| Eval command | `claude plugin eval` |
| One-session load | `claude --plugin-dir ./deploy-helper` |
| Load from .zip URL | `--plugin-url` |
| Persistent no-marketplace location | `~/.claude/skills/` |
| Own-repo source | `"./"` |
| Install command | `claude plugin install <name>@<marketplace>` |
| Update command | `claude plugin update <name>@<marketplace>` |
| Submission portal | `claude.ai/directory/manage` |
| Directory needs | GitHub repo + paid plan |
| Not via portal | `claude-plugins-official` |
| Synced suffix | `@synced` |
| Tag format | `{name}--v{version}` |
| Earlier-release min version | v2.1.323 |
| Tags tried | Top five, highest first |
| HTTPS env var | `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` |
| Rename migration | `renames` map |
| Required homepage format | Valid URL |
