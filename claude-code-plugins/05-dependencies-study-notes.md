# Plugin dependencies — Study Notes

> **Source:** [Plugin dependencies – Claude Code Docs](https://code.claude.com/docs/en/plugins/dependencies)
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
A plugin dependency is another plugin yours relies on (e.g. you call its MCP tools or skills). You can pin each to a semver range you've tested, like `^2.0` or `~2.1.0`. The page targets plugin authors and marketplace maintainers who tag releases. npm/Bun package dependencies are a separate topic.

### Declare dependencies
Without a range, any new release is accepted — a renamed MCP tool upstream could break your plugin for everyone. With `~2.1.0` on a git-backed dependency, users keep getting 2.1.x patches but never 2.2; you widen the range on your own schedule by publishing a new version.

### Declaring with a constraint
Use the `dependencies` array in `plugin.json`. Entries are either a string (`"audit-logger"` or `"name@marketplace"`, any version) or an object with `name` (required), `version` (range like `~2.1.0`, `^2.0`, `>=1.4`, `=2.1.0`) and optional `marketplace`. Ranges skip pre-releases unless you add a suffix such as `^2.0.0-0`.

### Bundle plugins for a team
A plugin needs only `name`, so a manifest with just `name` + `dependencies` is a valid "bundle" (e.g. `backend-standard`). Adding to the set means publishing a new bundle version; users get it via marketplace auto-update (installing the new dependency needs v2.1.319+) or `claude plugin update backend-standard` then `/reload-plugins`. Admins can deploy bundles org-wide through `enabledPlugins` in managed settings.

### Cross-marketplace dependencies
By default Claude Code won't install a dependency from a different marketplace (unless the user already has it enabled at the same scope). To allow it, the root marketplace's `marketplace.json` lists the target in `allowCrossMarketplaceDependenciesOn`. If not allowed: a dependency declared in the marketplace entry makes the install fail with a clear message; one declared only in `plugin.json` lets the install finish but the plugin then fails to load.

### Test locally
Load both with `claude --plugin-dir ./my-dependency --plugin-dir ./my-plugin`. Version ranges aren't checked against local copies; marketplace-named entries match local copies on v2.1.242+. If the local dependency is disabled or missing, your plugin is disabled (an `<name>@inline` reference means the `--plugin-dir` copy). A single parent folder can be passed once (v2.1.265+).

### Release a plugin others depend on
Constraints resolve against git tags in the repo hosting the plugin: the plugin's own repo for `github`/`url`/`git-subdir` sources, or the marketplace repo for relative paths. Tag format: `<plugin-name>--v<version>`. `claude plugin tag --push` builds the tag after validating, checking version agreement with the marketplace entry, requiring a clean tree and refusing duplicates; `--dry-run` previews. Plain `git tag` also works if you keep versions in sync.

### Non-git sources
Tag resolution only works for git-backed sources. For archive/command-type sources, users may get an out-of-range version; the range is still checked at load, disabling your plugin on mismatch. The checked version comes from the dependency's `plugin.json`, so it must set one. Command-source dependencies and ones needing a headers helper must be installed by users themselves first.

### When dependencies auto-install
Besides `claude plugin install`: `/reload-plugins`, marketplace auto-update, re-running install, `claude plugin update` / Update now (v2.1.319+, unless non-essential traffic is off) and `claude plugin marketplace add`.

### How constraints resolve
Claude Code picks the highest matching `name--v` tag. No match: own-repo plugins fail the install; relative-path plugins fall back to the marketplace copy and are checked at load (disabled if out of range). Local-folder marketplaces use git tags if the folder is a repo, else current contents. `claude plugin list` shows tag-resolved versions with a 12-char commit suffix; the tag's version wins over a lagging `plugin.json`. Force-moved tags are refetched.

### Combining constraints
Claude Code finds the highest tag satisfying everyone's ranges. Non-overlapping ranges make the new install fail with a conflict message; auto-update leaves the dependency where it is and logs an Errors-tab entry. An exact pin freezes auto-update. Uninstalling the last constraining plugin lets the dependency follow its marketplace again.

### Loading from claude.ai
Plugins turned on from claude.ai load as `<name>@synced`. A marketplace-named dependency is met either by the marketplace install (range checked) or by an enabled claude.ai plugin of the same name (a versionless one passes).

> ⚠️ **Source inconsistency:** some sentences have missing link text (e.g. "the user can get  that satisfies", "users . It also never runs a dependency's ,"), so the exact non-git source types and the headers-helper reference are incomplete. The publish page also describes dependencies as coming "from the same marketplace", while this page allows cross-marketplace ones with an allowlist.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Plugin dependency | Another plugin yours needs | A toy that needs batteries from another box |
| 2 | Version constraint | Semver range of accepted versions | "Only size 2 batteries, please" |
| 3 | `dependencies` array | List in `plugin.json` | The shopping list |
| 4 | Bare string entry | Name only, any version | "Any batteries will do" |
| 5 | `name@marketplace` | Resolve in another marketplace | Buying from a different shop |
| 6 | `~2.1.0` | Patch updates only (2.1.x) | Same toy, small fixes only |
| 7 | `^2.0` | Any 2.x | Any toy in the same family |
| 8 | `=2.1.0` | Exact pin | This exact toy and no other |
| 9 | Pre-release opt-in | `-0` suffix lets betas match | Allowing unfinished toys |
| 10 | Bundle plugin | Manifest with only name + dependencies | A gift basket of toys |
| 11 | `enabledPlugins` | Managed setting to deploy to an org | The school giving everyone the same kit |
| 12 | Root marketplace | Hosts the plugin being installed | The shop you walked into |
| 13 | `allowCrossMarketplaceDependenciesOn` | Allowlist of other marketplaces | List of trusted partner shops |
| 14 | Same-scope exception | Already-enabled dependency skips allowlist | You already own the batteries |
| 15 | `--plugin-dir` | Load a local plugin for a session | Playing with a toy straight from your desk |
| 16 | `@inline` | Identifier for a `--plugin-dir` copy | The "homemade" label |
| 17 | Release tag | `<plugin>--v<version>` git tag | A dated sticker on each toy version |
| 18 | `claude plugin tag` | CLI that creates release tags safely | A sticker machine that checks first |
| 19 | `--dry-run` | Preview without changes | Pretend-play first |
| 20 | Git-backed source | `github`, `url`, `git-subdir`, relative path | Toys from a shop with a record book |
| 21 | Non-git source | Archive or command sources | Toys from a market stall, no receipts |
| 22 | Load-time check | Range verified when plugin loads | Checking batteries before playing |
| 23 | Commit suffix | 12-char hash after version in list | The serial number |
| 24 | Constraint combining | Highest tag satisfying all ranges | Picking a toy everyone agrees on |
| 25 | Conflicting requirements | Ranges that don't overlap | Two kids wanting opposite things |
| 26 | `<name>@synced` | Plugin loaded from claude.ai account | A toy delivered from your cloud locker |
| 27 | `claude plugin prune` | Remove unneeded auto-installed deps | Tidying up spare batteries |

## Frameworks and mental models

**1. Range cheat sheet**

| Range | Accepts | Example |
|---|---|---|
| bare string | anything | `"audit-logger"` |
| `~2.1.0` | 2.1.x | patches only |
| `^2.0` | 2.x | minor + patch |
| `>=1.4` | 1.4 and up | open-ended |
| `=2.1.0` | exactly 2.1.0 | frozen |

**2. Who tags?**
```
source = github / url / git-subdir → plugin author tags plugin repo
source = ./relative/path            → marketplace maintainer tags marketplace repo
```

**3. Cross-marketplace outcome**

| Allowlisted? | Declared in | Result |
|---|---|---|
| Yes | either | installs |
| No | marketplace entry | install refused |
| No | `plugin.json` | installs, plugin fails to load |
| No, but dep already enabled same scope | either | works |

**4. Resolution when no tag matches**
```
own repo      → install fails ("no git tag satisfying")
relative path → use marketplace copy → check at load → disable if out of range
```

**5. Combining two plugins' ranges**

| A | B | Outcome |
|---|---|---|
| `^2.0` | `>=2.1` | 2.x ≥ 2.1 |
| `~2.1` | `~3.0` | B install fails, conflict |
| `=2.1.0` | none | stays 2.1.0, auto-update skips |

**6. Author release loop**
```
bump version in plugin.json (+ marketplace entry) → commit clean tree
→ claude plugin tag --dry-run → claude plugin tag --push
```

## Short quotes
1. "your plugin accepts any new release of a dependency" — *Declare dependencies*
2. "A plugin manifest needs only name, so this is a valid plugin." — *Bundle plugins for a team*
3. "a version constraint isn't checked against a local copy." — *Test a plugin and its dependency locally*
4. "Tag-based resolution applies only to git-backed sources." — *Constrain a dependency that has a non-git source*
5. "a plugin.json that sets no version satisfies no constraint." — *Constrain a dependency that has a non-git source*

## Q&A
1. **Why add a version constraint?** So an upstream breaking release (e.g. renamed MCP tool) doesn't break your plugin for users.
2. **What two entry forms exist?** A string (name or name@marketplace) or an object with `name`, `version`, `marketplace`.
3. **Which object field is required?** `name`.
4. **Do ranges match `2.0.0-beta.1`?** Not unless you opt in with a suffix like `^2.0.0-0`.
5. **What is a bundle plugin?** A plugin with only `name` and `dependencies`, installing a curated set in one command.
6. **How does a user get a newly added bundle member manually?** `claude plugin update <bundle>` then `/reload-plugins`.
7. **What blocks cross-marketplace installs by default?** A safety rule; the root marketplace must allowlist the other marketplace.
8. **What's the difference in failure when not allowlisted?** Marketplace-entry declarations refuse the install; `plugin.json`-only declarations install but fail to load.
9. **How do you test a plugin and its dependency together?** Pass both with `--plugin-dir`.
10. **What's the release tag format?** `<plugin-name>--v<version>`.
11. **What checks does `claude plugin tag` run?** Validate, version agreement, clean tree, no existing tag.
12. **Why must a non-git dependency set `version`?** The load-time check reads it; no version satisfies no range.
13. **Name three actions that auto-install missing dependencies.** `/reload-plugins`, marketplace auto-update, `claude plugin marketplace add`.
14. **How do you confirm a resolved version?** `claude plugin list` — version plus 12-char commit suffix.
15. **What if two plugins' ranges don't overlap?** The second install fails; auto-update leaves the dependency and logs an error.
16. **What happens after uninstalling the last constraining plugin?** The dependency tracks its marketplace entry again.
17. **How is a dependency met for a `@synced` plugin?** Via the marketplace install or an enabled claude.ai plugin of the same name.

## Flashcards

| Front | Back |
|---|---|
| Where dependencies are declared | `dependencies` in `.claude-plugin/plugin.json` |
| `~2.1.0` means | 2.1.x only |
| `^2.0` means | any 2.x |
| Pre-release opt-in | `^2.0.0-0` |
| Minimum manifest field | `name` |
| Org-wide bundle deploy | `enabledPlugins` in managed settings |
| Cross-marketplace allowlist key | `allowCrossMarketplaceDependenciesOn` |
| Allowlist lives in | root `marketplace.json` |
| Local test flag | `--plugin-dir` |
| `@inline` meaning | the `--plugin-dir` copy |
| Tag format | `<plugin>--v<version>` |
| Tag command | `claude plugin tag --push` |
| Preview tagging | `--dry-run` |
| Relative-path plugin tags go on | marketplace repo |
| No-tag + own repo | install fails |
| No-tag + relative path | falls back to marketplace copy |
| Resolved version display | version + 12-char commit |
| Tag vs plugin.json version | tag wins |
| claude.ai-loaded plugin suffix | `@synced` |
| Clean up unused deps | `claude plugin prune` |
| Update-installs-deps version | v2.1.319+ |
