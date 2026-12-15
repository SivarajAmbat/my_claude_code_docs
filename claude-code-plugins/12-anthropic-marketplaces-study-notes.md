# Anthropic's Marketplaces — Study Notes

> **Source:** [Anthropic's marketplaces – Claude Code Docs](https://code.claude.com/docs/en/plugins/anthropic-marketplaces)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source check:** The fetched text left out some link labels (for example "publishes two general-purpose plugin marketplaces for Claude Code: ."). One naming quirk worth flagging: the community marketplace's *name* (`claude-community`) differs from its repository (`claude-plugins-community`). The page points this out itself. The reference page also lists `claude-plugins-community` as a reserved name.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Overview
Anthropic runs two general-purpose plugin catalogs, **official** and **community**, each in its own GitHub repository. You install with `plugin@marketplace-name`, for example `/plugin install commit-commands@claude-plugins-official`. Anthropic also publishes topic-specific catalogs, such as `anthropics/skills` and `anthropics/knowledge-work-plugins`, which you add with `/plugin marketplace add <owner>/<repo>`.

### The two marketplaces
- **Official:** repo `anthropics/claude-plugins-official`, name `claude-plugins-official`. It has Anthropic's own plugins plus partner and other authors' plugins. It is added automatically the first time you start an interactive terminal session, unless a managed policy or `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` blocks it.
- **Community:** repo `anthropics/claude-plugins-community`, name `claude-community`. It has third-party plugins that their authors submitted. You add it yourself.

### Deprecated claude-code-plugins
The old marketplace in `anthropics/claude-code` is deprecated. Install from `claude-plugins-official` instead, and skip any tutorial step that adds `anthropics/claude-code`. Existing plugins can stay, because they now update from the official repo. Two exceptions:
- `ralph-wiggum` is now `ralph-loop`, and its commands start with `/ralph-loop:`.
- `claude-opus-4-5-migration` is retired. Uninstall it.

### Finding plugins
Most of the official catalog comes from partners and vendors. Anthropic maintains a smaller set (for example `commit-commands`, `code-review`, `feature-dev`). The catalog changes often, so the page doesn't list it. To browse:
- the Discover tab in `/plugin`
- `/plugin install <name>`, which shows "not found in any marketplace" if the plugin doesn't exist
- Claude Marketplace on the web, which shows install counts and "verified" marks
- the repo's `.claude-plugin/marketplace.json` on GitHub

The claude.ai **directory** is a separate catalog from these marketplaces.

### Community and third-party
Add the community catalog, then install with `@claude-community`. If the official catalog is missing, re-add it the same way. Third-party marketplaces are authors' own repos and Anthropic doesn't review them, so read the security guidance first. The name you install with is the catalog's `name` field, which Claude Code prints after adding it.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Marketplace | Catalog defined by `.claude-plugin/marketplace.json` | A toy catalog |
| 2 | Official marketplace | `claude-plugins-official` | The school's main toy shop |
| 3 | Community marketplace | `claude-community` | The kids' swap table |
| 4 | Marketplace name | Text after `@` when installing | The shop's sign |
| 5 | Repository | GitHub repo hosting the catalog | The shop's building |
| 6 | Name vs repo mismatch | Community name ≠ repo name | The sign says something different from the street address |
| 7 | Auto-install | Official added on first interactive session | The main shop opens itself |
| 8 | `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` | Env var blocking auto-add | "Don't open the shop for me" |
| 9 | Managed policy | Admin rules that can block it | The principal says no |
| 10 | Topic marketplaces | e.g. `anthropics/skills` | Specialty shops |
| 11 | Deprecated `claude-code-plugins` | Old catalog in `anthropics/claude-code` | The old, closed shop |
| 12 | `ralph-loop` | New name for `ralph-wiggum` | A toy that got renamed |
| 13 | Retired plugin | `claude-opus-4-5-migration` | A toy that's been recalled |
| 14 | Partner plugins | Vendor-published integrations | Toys from other brands |
| 15 | Anthropic-maintained plugins | e.g. `commit-commands`, `code-review` | The shop's own brand |
| 16 | Discover tab | Searchable list in `/plugin` | Browsing the aisles |
| 17 | Claude Marketplace (web) | Website catalog with counts | The online shop |
| 18 | Verified mark | Anthropic-checked plugin | A gold star sticker |
| 19 | Directory | claude.ai catalog, separate | A different store |
| 20 | Third-party marketplace | Author-run, not reviewed | A stranger's stall |
| 21 | Plugin security and trust | Review before installing | Check before you play |

## Frameworks and mental models

**1. Official vs community**

| | Official | Community |
|---|---|---|
| Repo | `anthropics/claude-plugins-official` | `anthropics/claude-plugins-community` |
| `@` name | `claude-plugins-official` | `claude-community` |
| Added | Automatically | By you |

**2. Where to look for a plugin**
```
In session? ─> /plugin Discover tab or /plugin install <name>
On web?     ─> Claude Marketplace
On GitHub?  ─> .claude-plugin/marketplace.json
```

**3. Deprecated-marketplace triage:** most plugins → leave them · `ralph-wiggum` → install `ralph-loop` · `opus-4-5-migration` → uninstall.

**4. Trust ladder:** Anthropic-maintained → partner/official → community submitted → third-party (not reviewed).

**5. Third-party flow:** add `<owner>/<repo>` → read the printed name → `/plugin install <plugin>@<name>`.

## Short quotes
1. "The community marketplace's name is claude-community, not its repository name." — *Anthropic's marketplaces*
2. "Anthropic doesn't review third-party marketplaces" — *Third-party marketplaces*
3. "The catalog changes often, so this page doesn't list it." — *Find plugins in the official marketplace*

## Q&A
1. **How many general-purpose Anthropic marketplaces are there?** Two: official and community.
2. **What goes after `@` for official plugins?** `claude-plugins-official`.
3. **What is the community marketplace's name?** `claude-community`.
4. **Is the official marketplace added automatically?** Yes, on the first interactive session, unless something blocks it.
5. **Which env var blocks the auto-add?** `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL`.
6. **How do you add the community marketplace?** `/plugin marketplace add anthropics/claude-plugins-community`.
7. **What happened to `claude-code-plugins`?** It's deprecated. Its plugins now update from the official repo.
8. **What should `ralph-wiggum` users do?** Install `ralph-loop@claude-plugins-official` if the `/ralph-loop:` commands are missing.
9. **What should be done with `claude-opus-4-5-migration`?** Uninstall it. It's retired.
10. **Who writes most of the official catalog?** Partners and other authors.
11. **Where can you see install counts?** Claude Marketplace on the web.
12. **Is the claude.ai directory the same as these marketplaces?** No, it's separate.
13. **Does Anthropic review third-party catalogs?** No.
14. **How do you find a third-party marketplace's name?** It's the `name` field in its catalog. Claude Code prints it after adding.

## Flashcards

| Front | Back |
|---|---|
| Official repo | `anthropics/claude-plugins-official` |
| Official name | `claude-plugins-official` |
| Community repo | `anthropics/claude-plugins-community` |
| Community name | `claude-community` |
| Example install | `/plugin install commit-commands@claude-plugins-official` |
| Disable auto-add | `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` |
| Deprecated catalog | `claude-code-plugins` in `anthropics/claude-code` |
| ralph-wiggum → | `ralph-loop` |
| Retired plugin | `claude-opus-4-5-migration` |
| Browse in session | `/plugin` → Discover tab |
| Not-found message | Plugin "<name>" not found in any marketplace |
| Topic catalog example | `anthropics/skills` |
| Catalog file | `.claude-plugin/marketplace.json` |
| Re-add official | `/plugin marketplace add anthropics/claude-plugins-official` |
| Third-party reviewed? | No |
