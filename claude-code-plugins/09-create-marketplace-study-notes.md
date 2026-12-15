# Create a marketplace — Study Notes

> **Source:** [Create a marketplace – Claude Code Docs](https://code.claude.com/docs/en/plugins/create-marketplace)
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

### What a marketplace is
A marketplace is a folder or repo containing `.claude-plugin/marketplace.json`. The file lists plugins and where to fetch each one. You host it on git. Users register it with one command, install plugins from it, and keep getting your updates. It can be private and list any number of plugins. Use one when a chosen group (team or org) should install from a catalog you control. Alternatives:
- Share a folder or .zip for a few people.
- Submit to Anthropic's directory for everyone.
- Use `--plugin-dir` or a skills directory just for yourself.

### Walkthrough (build → register → install)
Run every command in the shell. The example plugin is `my-first-plugin` with a `hello` skill.
1. Make `my-marketplace/.claude-plugin` and `my-marketplace/plugins`, then copy the plugin in. Run `claude plugin validate` on the plugin folder first, so later errors are clearly about the marketplace.
2. Write `marketplace.json`. Required: `name`, `owner`, and a `plugins` array. Each entry needs `name` and `source`. A `description` is useful. A relative source is written from the marketplace root, e.g. `./plugins/my-first-plugin`.
3. Run `claude plugin validate ./my-marketplace` to check syntax, required fields and entries.
4. Run `claude plugin marketplace add ./my-marketplace` (recorded in user settings), then `claude plugin install my-first-plugin@my-marketplace` (user scope).
5. Run `claude plugin list` (should show enabled) and `claude plugin details my-first-plugin`. In a session, run `/my-first-plugin:hello`. Plugin skills are always prefixed by the plugin name.

### Plugin entries
One object per plugin in `plugins`. Key fields:
- `name` — the part before `@` in the install id.
- `source` — a path string or a source object.
- `description` — shown in `/plugin` browsing.
The full field list is in the marketplace reference.

### Rules that prevent most failures
- **Relative paths start at the marketplace root** (the folder holding `.claude-plugin/`), not inside `.claude-plugin/`. Paths with `..` fail at *validate*. A path to a missing folder *passes* validate but fails at *install* with "Source path does not exist".
- **Entry name = manifest name.** The entry name (in marketplace.json) is the install id, what `plugin list` shows, and the `enabledPlugins` key. The manifest name (in `plugin.json`) is the skill prefix and what `plugin details` takes. If they differ, installing by the manifest name gives "not found in marketplace".
- **Submodules** (needs a recent Claude Code version): only submodules holding plugin files are fetched. Put needed submodules inside the plugin's subdirectory and keep others outside. A plugin at the repo root pulls *all* submodules once any of its files refers into one, so move it into a subdirectory if a big build-only submodule exists. Write submodule paths literally in hook or server config, e.g. `${CLAUDE_PLUGIN_ROOT}/vendor/tool/run.sh`. Paths built at runtime by scripts can't be detected.

### Choosing a plugin source
- **Relative path** — files inside the marketplace.
- **`github`** — the plugin is its own GitHub repo (`repo: owner/name`).
- **`git-subdir`** — a subfolder of another repo such as a monorepo (`url` + `path`; `url` accepts a git URL or owner/repo shorthand).
- Others: `url` (any git host), `archive` (HTTPS zip), `npm`, `command` (folder produced by a command on the install machine).

### Validate and test
Validate after every edit, *and* install locally, because each catches different problems.
- **Validate catches:** invalid JSON, missing required fields, naming-rule breaks, `..` in relative paths, unknown fields (as warnings), and errors in each relative plugin's `plugin.json`.
- **Add catches:** reserved official names. These pass validate but are refused when you add the marketplace.
- **Install catches:** wrong remote repo or path (fetched only at install), and missing relative directories.
- **Editing a local relative-path plugin:** changes take effect at the next session or after `/reload-plugins`. No version bump is needed. Hosted users get a cached copy instead.
- **Start over:** `claude plugin marketplace remove my-marketplace` removes the marketplace and uninstalls its plugins.

### Host it
Once a local install works, push to a git host. Pick a distinctive top-level name to avoid clashes with other marketplaces. Teammates run `claude plugin marketplace add <owner>/<repo>` (or a repo URL), then install by name. Private access, updates, versioning and renames are covered in the hosting guide.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Plugin marketplace | Repo or folder cataloging plugins | Your own little toy shop |
| 2 | `marketplace.json` | Catalog file under `.claude-plugin/` | The shop's price list |
| 3 | Marketplace root | Folder containing `.claude-plugin/` | The shop's front door |
| 4 | Required top-level fields | `name`, `owner`, `plugins` | Shop name, owner, shelves |
| 5 | Plugin entry | One object in `plugins` | One toy on the list |
| 6 | `source` | Where to fetch a plugin | Which shelf or warehouse |
| 7 | Relative path source | `./plugins/x` inside the marketplace | The toy is right here in the shop |
| 8 | `claude plugin validate` | Checks plugin or marketplace files | A spell-checker for the list |
| 9 | `marketplace add` | Registers a marketplace | Telling Claude about a new shop |
| 10 | User settings record | Where an added marketplace is stored | Writing the shop in your address book |
| 11 | Install id | `<entry-name>@<marketplace>` | Toy name at shop name |
| 12 | `claude plugin list` | Shows installed plugins and status | Your toy inventory |
| 13 | Skill prefix | `/plugin-name:skill` | Toys have the brand name first |
| 14 | Entry name | Name in marketplace.json | The label on the shop list |
| 15 | Manifest name | Name in `plugin.json` | The label on the toy itself |
| 16 | `enabledPlugins` | Settings key written using the entry name | Your "turned on" list |
| 17 | `..` path error | Validate rejects paths leaving the root | You can't point outside the shop |
| 18 | Missing path error | Passes validate, fails install | The shelf on the list is empty |
| 19 | Selective submodules | Only plugin-related submodules fetched | Only unpacking boxes you need |
| 20 | Root-level plugin pitfall | Pulls all submodules | Opening every box in the warehouse |
| 21 | `${CLAUDE_PLUGIN_ROOT}` | Variable for the plugin's install folder | "The toy's home" placeholder |
| 22 | `github` source | Plugin in its own GitHub repo | A toy shipped from its own factory |
| 23 | `git-subdir` source | Plugin in a subfolder of another repo | A toy from one aisle of a big store |
| 24 | `url` source | Git repo on any host | Any factory address |
| 25 | `archive` source | HTTPS zip download | A toy in a zipped box |
| 26 | `npm` source | npm package | Ordering from the npm catalog |
| 27 | `command` source | Folder built by a command | Building the toy on the spot |
| 28 | Reserved names | Official names refused on add | You can't call your shop "Official Anthropic" |
| 29 | `/reload-plugins` | Reload plugins in a session | Refreshing the shelves |
| 30 | Plugin cache | Copy that hosted users get | A photocopy of the toy |
| 31 | `marketplace remove` | Remove the marketplace and uninstall its plugins | Closing the shop |
| 32 | Unique marketplace name | Avoids clashes with others | A shop name nobody else uses |

## Frameworks and mental models

**1. Directory layout**
```
my-marketplace/            ← marketplace root
├── .claude-plugin/
│   └── marketplace.json   ← name, owner, plugins[]
└── plugins/
    └── my-first-plugin/   ← source "./plugins/my-first-plugin"
        └── .claude-plugin/plugin.json
```

**2. The author loop**
```
validate plugin → write marketplace.json → validate marketplace
→ marketplace add → plugin install → list/details → run skill → push to git
```

**3. Which stage catches what**

| Problem | validate | add | install |
|---|---|---|---|
| Bad JSON / missing field | ✔ | | |
| `..` in path | ✔ | | |
| Reserved official name | | ✔ | |
| Missing relative folder | | | ✔ |
| Wrong remote repo/path | | | ✔ |

**4. Source picker**
```
Files inside marketplace? → relative path
Own GitHub repo?          → github
Folder in a monorepo?     → git-subdir
Other git host / zip / npm / generated? → url / archive / npm / command
```

**5. Two names**

| | Entry name | Manifest name |
|---|---|---|
| Defined in | marketplace.json | plugin.json |
| Used for | install id, `plugin list`, `enabledPlugins` | skill prefix, `plugin details` |
| Rule | Keep identical | Keep identical |

**6. Submodule rule of thumb:** plugin in a subdirectory → only its submodules are fetched; plugin at the root → potentially all of them.

## Short quotes
1. "a directory or repository with a .claude-plugin/marketplace.json file that lists your plugins" — *intro*
2. "Validation and installation catch different problems." — *Validate and test*
3. "Keep the two names the same." — *Keep the entry name and the manifest name the same*
4. "It can't see a path that a script builds while it runs." — *Keep unused submodules out of the clone*

## Q&A
1. **What makes a folder a marketplace?** A `.claude-plugin/marketplace.json` file plus the plugins it lists.
2. **When is a marketplace the right choice?** When a chosen group should install from, and get updates from, a catalog you control.
3. **Required marketplace.json fields?** `name`, `owner`, `plugins`. Each entry needs `name` and `source`.
4. **Why validate the plugin before the marketplace?** So later errors are clearly about the marketplace.
5. **What's relative to what?** Relative sources start from the marketplace root, not from `.claude-plugin/`.
6. **What happens with a `..` path?** Validate flags the entry as invalid.
7. **What happens with a missing directory?** Validate passes. Install fails with "Source path does not exist".
8. **What's the install id format?** `<entry-name>@<marketplace>`.
9. **What's the risk if the entry name and manifest name differ?** Installing by the manifest name gives a not-found error.
10. **How do you invoke the example skill?** `/my-first-plugin:hello`.
11. **Which source suits a monorepo subfolder?** `git-subdir` with `url` and `path`.
12. **List the four other source types.** `url`, `archive`, `npm`, `command`.
13. **Why can a reserved name pass validate?** Reserved names are only checked when you add the marketplace.
14. **When are remote source errors found?** At install, when the source is fetched.
15. **How do you see edits to a local plugin?** Start a new session or run `/reload-plugins`.
16. **How do you start over?** `claude plugin marketplace remove my-marketplace`.
17. **How do teammates add a hosted marketplace?** `claude plugin marketplace add <owner>/<repo>` or the repo URL.
18. **Why keep a root-level plugin out of big submodules?** A root plugin can trigger fetching every submodule.

## Flashcards

| Front | Back |
|---|---|
| Catalog file | `.claude-plugin/marketplace.json` |
| Required fields | `name`, `owner`, `plugins` |
| Entry required fields | `name`, `source` |
| Validate | `claude plugin validate <path>` |
| Success line | ✔ Validation passed |
| Register local marketplace | `claude plugin marketplace add ./my-marketplace` |
| Install | `claude plugin install <entry>@<marketplace>` |
| Default install scope | user |
| List installs | `claude plugin list` |
| Show components | `claude plugin details <name>` |
| Skill naming | `/<plugin>:<skill>` |
| Relative path base | Marketplace root |
| `..` in path | Fails validate |
| Missing folder | Fails install |
| Name mismatch | "not found in marketplace" |
| Monorepo source | `git-subdir` |
| Own repo source | `github` |
| Zip source | `archive` |
| Plugin root variable | `${CLAUDE_PLUGIN_ROOT}` |
| Reload in session | `/reload-plugins` |
| Remove marketplace | `claude plugin marketplace remove <name>` |
| Add hosted marketplace | `claude plugin marketplace add <owner>/<repo>` |

## Source inconsistencies flagged
- The submodule section says it needs "Claude Code v2.1.295 or later". That's an unusually high patch number and may be a typo. Check it against the changelog.
- The rules section says the official names "pass validation" but are refused on add. So validation alone doesn't guarantee a usable marketplace. This is intentional, but easy to miss.
- Several sentences in the fetched text lost their link text or words (e.g. "an administrator can", "Start with  to build one", "a user ."), so some advice is cut off.
