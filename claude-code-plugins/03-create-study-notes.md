# Create a Claude Code plugin — Study Notes

> **Source:** [Create a Claude Code plugin – Claude Code Docs](https://code.claude.com/docs/en/plugins/create)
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
A plugin is a folder of skills, agents, hooks and MCP servers plus a `plugin.json` manifest that names it. This page is for authors. If you have nothing yet, start with the first-plugin walkthrough. If you already have `.claude/` files, do the walkthrough once and then convert them.

> ⚠️ **Source inconsistencies:** the intro calls the manifest the thing "that names the plugin", but the Plugin layout table says a plugin loaded with `--plugin-dir` without a manifest takes its folder name. So the manifest is effectively optional for local loading. Several link labels and an env-var name (later shown as `CLAUDE_CODE_PLUGIN_DIRS`) are missing in the fetched text.

### Decide when to use a plugin
Keep components standalone while they serve one project or just you. Switch to a plugin to share, reuse or version. After moving: files sit under the **plugin root** (`skills/`, `agents/`, `hooks/hooks.json`, `.mcp.json`), and skills/agents get a **name prefix** (`/my-plugin:hello`) so names don't clash.

### Create your first plugin (walkthrough)
1. `mkdir -p my-first-plugin/.claude-plugin`
2. Write `plugin.json`: `name` (required, no spaces, becomes the prefix), `description` (shown in `/plugin`), `version` (optional; pins users until you change it), `author` (`name` required, `email`/`url` optional).
3. Add a skill: `skills/hello/SKILL.md` with frontmatter `name`, `description` and `disable-model-invocation: true` (only the user can run it).
4. Validate: `claude plugin validate ./my-first-plugin` → ✔ passed / ✘ failed with the fields to fix.
5. Run: `claude --plugin-dir ./my-first-plugin`, then `/my-first-plugin:hello`.
Tip: the `plugin-dev` plugin (official marketplace) adds `/plugin-dev:create-plugin` for guided scaffolding.

### Share your plugin
Three routes: send the folder or a .zip directly · list it in your own marketplace (teammates get updates) · submit to Anthropic's directory (after review it reaches claude.ai, Cowork and Claude Code through accounts).

### Plugin layout
Fixed directories under the root: `.claude-plugin/plugin.json`, `skills/<name>/SKILL.md`, `commands/` (older flat form), `agents/`, `hooks/hooks.json` (top-level `"hooks"` key, same shape as settings), `.mcp.json`. **Only** `plugin.json` goes inside `.claude-plugin/`. The root is the plugin folder, not `~/.claude/`.

### Develop without a marketplace
- `--plugin-dir` — folder or .zip, one session. Repeat the flag for several. Can point at a **folder of plugins** (v2.1.265+). Each subfolder with a manifest loads, except dot-prefixed ones. A sibling `marketplace.json` is ignored (v2.1.281+). Adding or removing subfolders mid-session loads or unloads them.
- `--plugin-url` — download a .zip at startup. Only use trusted URLs. Failures show in the Errors tab.
- `CLAUDE_CODE_PLUGIN_DIRS` — absolute paths, when you can't pass a flag (v2.1.280+). Managed settings can disable this.
- Edits mid-session → `/reload-plugins`.

### Make a plugin load in every session
A folder in `~/.claude/skills/` with `.claude-plugin/plugin.json` is a **skills-directory plugin**. It loads automatically unless an admin blocks it. `claude plugin init my-tool` scaffolds one (manifest + root SKILL.md; `--with skills` adds a skill). ID: `my-tool@skills-dir`. The root skill runs as `/my-tool`. Subskills run as `/my-tool:example`. Stop it by deleting the folder or `claude plugin disable my-tool@skills-dir`. For a repo-wide version, build the same layout at `<project>/.claude/skills/<name>/`.

### Test and debug (in order)
1. `claude plugin validate <path>` (`--strict` fails on warnings too).
2. `/reload-plugins` → "Reloaded:" counts. Try the skill command.
3. `/plugin` → Installed (components found) and Errors.
4. `claude plugin list` (add `--plugin-dir` to include a dev plugin).
5. Skills-dir plugin missing with no error → check managed-settings blocks.
MCP: `/mcp` should show connected. Hooks: turn on debug logging and trigger the event.
Common failures: *path not found* (manifest path wrong) · `--plugin-dir` at a marketplace root loads nothing and shows no error · skills missing (`skills/` placed inside `.claude-plugin/` or pointing at a file) · `userConfig` dialog doesn't appear (run `/plugin configure <name>`). Behaviour check: `claude plugin eval` compares results with and without the plugin.

### Convert an existing .claude/ setup
From the project root: make `my-plugin/.claude-plugin/plugin.json`. `cp -r` the `commands`, `agents` and `skills` folders you have. Move the hooks object from settings into `my-plugin/hooks/hooks.json` (same format). Load with `--plugin-dir`. Test the new names (`/my-plugin:deploy`, agent `my-plugin:reviewer`). The originals stay loaded too: skills and agents appear twice, and **hooks run twice**. Delete the originals once it works.

### Next steps
Components, evals, publishing, claude.ai/Cowork structure, manifest reference, skills, and example plugins (`feature-dev`, `code-review`).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Plugin root | The plugin's own folder, passed to `--plugin-dir` | The lunchbox itself |
| 2 | `.claude-plugin/` | Folder that holds only the manifest | The label pocket |
| 3 | `plugin.json` | Manifest with name, description, version, author | The name tag |
| 4 | `name` field | Required ID and prefix; no spaces | Your toy's one-word name |
| 5 | `version` field | Optional; pins users to a release | "Edition 1" sticker |
| 6 | `author` field | Credit; `name` required inside it | Who made it |
| 7 | Name prefix | Skills/agents called `plugin:item` | Last name so twins don't mix up |
| 8 | `skills/<name>/SKILL.md` | One folder per skill | One recipe card per drawer |
| 9 | `disable-model-invocation` | Frontmatter: only the user can run the skill | Only you can press this button |
| 10 | `commands/` | Older flat-file form of skills | The old recipe box |
| 11 | `agents/` | One Markdown file per subagent | A helper's job description |
| 12 | `hooks/hooks.json` | Hook config under a `"hooks"` key | The alarm schedule |
| 13 | `.mcp.json` | MCP server definitions | List of toolboxes |
| 14 | `claude plugin validate` | Checks the manifest and frontmatter | Spell-check for plugins |
| 15 | `--strict` | Treat warnings as failures | Teacher who marks every mistake |
| 16 | `--plugin-dir` | Load a folder/.zip for one session | Test drive |
| 17 | Folder of plugins | Directory whose subfolders each load | A crate of lunchboxes |
| 18 | `--plugin-url` | Load a .zip from a URL | Ordering a test toy by mail |
| 19 | `CLAUDE_CODE_PLUGIN_DIRS` | Env var listing plugin paths | A note saying where toys are |
| 20 | `/reload-plugins` | Pick up edits mid-session | Refresh the toy box |
| 21 | Skills-directory plugin | Plugin in `~/.claude/skills/` that auto-loads | A toy always on your desk |
| 22 | `claude plugin init` | Scaffold a skills-dir plugin | A starter kit |
| 23 | `@skills-dir` | Pseudo-marketplace name for skills-dir plugins | "From my own desk" |
| 24 | `plugin-dev` | Official plugin that helps build plugins | A robot that helps build robots |
| 25 | Errors tab | Shows load failures | The broken-toy list |
| 26 | `/mcp` | Check MCP server status | Is the toolbox plugged in? |
| 27 | `claude plugin eval` | Score behaviour with vs without the plugin | Did the new toy actually help? |
| 28 | `/plugin configure` | Open the `userConfig` dialog manually | Opening the settings panel by hand |
| 29 | Conversion | Moving `.claude/` files into a plugin | Packing loose toys into a box |
| 30 | Double hooks | Hooks in both places run twice | Two alarms for one wake-up |

## Frameworks and mental models

**1. Minimal plugin tree**
```
my-first-plugin/
├── .claude-plugin/
│   └── plugin.json        ← only this goes here
└── skills/
    └── hello/SKILL.md     → /my-first-plugin:hello
```

**2. Build loop**
```
write → claude plugin validate → claude --plugin-dir → test → edit → /reload-plugins
```

**3. Loading options**

| Method | Persists? | Use when |
|---|---|---|
| `--plugin-dir` | One session | Local dev, .zip |
| `--plugin-url` | One session | CI build artifact |
| `CLAUDE_CODE_PLUGIN_DIRS` | One session | Can't pass flags |
| `~/.claude/skills/` (`plugin init`) | Every session | Personal always-on |
| Marketplace install | Installed | Sharing with others |

**4. Sharing routes**

| Route | Audience | Updates |
|---|---|---|
| Folder / .zip | A few people | Manual |
| Own marketplace | Team | Yes |
| Anthropic directory | Public (after review) | Through accounts |

**5. Debug ladder:** validate → reload → `/plugin` Installed/Errors → `claude plugin list` → managed-settings check.

**6. Symptom → cause**

| Symptom | Likely cause |
|---|---|
| path not found | Manifest path wrong or missing folder |
| Nothing loads, no error | `--plugin-dir` pointed at a marketplace root |
| Skills missing | `skills/` inside `.claude-plugin/` |
| No config dialog | Dev/shell load. Use `/plugin configure` |
| Hook fires twice | Original still in settings |

## Short quotes
1. "Only plugin.json goes inside .claude-plugin/. Components saved there don't load." — *Plugin layout*
2. "Point the flag only at archives you control or trust." — *Load a plugin from a URL*
3. "hooks have no prefix, so a hook that is in both … runs twice" — *Convert an existing .claude/ setup*
4. "A plugin that loads without errors can still fail to steer Claude the way you intend." — *Check that the plugin changes Claude's behavior*

## Q&A
1. **When should you make a plugin rather than keep standalone files?** When you share, reuse across projects or version releases.
2. **What is the only required manifest field?** `name` (no spaces).
3. **What does setting `version` do?** It keeps users on that version until you change it.
4. **How do you invoke the hello skill?** `/my-first-plugin:hello`.
5. **What does `disable-model-invocation: true` do?** Claude won't run the skill on its own.
6. **How do you validate a plugin?** `claude plugin validate <path>` (optionally `--strict`).
7. **What can go inside `.claude-plugin/`?** Only `plugin.json`.
8. **How do you load two plugins at once?** Repeat `--plugin-dir`.
9. **Which subfolders load from a folder of plugins?** Those with a manifest and no leading dot.
10. **What if a `--plugin-url` fetch fails?** Claude Code starts without it and logs an error in the Errors tab.
11. **How do you make a plugin always load for you?** Put it in `~/.claude/skills/` (`claude plugin init`).
12. **How is a skills-dir plugin's root skill invoked?** `/my-tool`, not `/my-tool:my-tool`.
13. **Why does `--plugin-dir` on a marketplace root fail silently?** `marketplace.json` isn't read there.
14. **Skills missing but plugin loads?** `skills/` is probably inside `.claude-plugin/`.
15. **How do you check an MCP server?** `/mcp` should show it as connected.
16. **How do you test real behaviour change?** `claude plugin eval`.
17. **Hook format when converting?** The same hooks object, under `"hooks"` in `hooks/hooks.json`.
18. **Why delete the originals after converting?** Duplicates load, and hooks run twice.

## Flashcards

| Front | Back |
|---|---|
| Manifest path | `.claude-plugin/plugin.json` |
| Required manifest field | `name` |
| Skill file path | `skills/<name>/SKILL.md` |
| Hooks file | `hooks/hooks.json` |
| MCP config file | `.mcp.json` |
| Legacy skills folder | `commands/` |
| Validate | `claude plugin validate ./dir` |
| Fail on warnings | `--strict` |
| One-session load | `claude --plugin-dir ./dir` |
| Load from URL | `--plugin-url <zip>` |
| Env var for dirs | `CLAUDE_CODE_PLUGIN_DIRS` |
| Apply edits | `/reload-plugins` |
| Scaffold always-on plugin | `claude plugin init my-tool` |
| Skills-dir ID | `my-tool@skills-dir` |
| Add a skill on init | `--with skills` |
| Guided builder | `/plugin-dev:create-plugin` |
| User-only skill flag | `disable-model-invocation: true` |
| MCP status | `/mcp` |
| Open config dialog | `/plugin configure <name>` |
| Behaviour test | `claude plugin eval` |
| Converted skill name | `/my-plugin:deploy` |
| Repo-wide skills-dir plugin | `<project>/.claude/skills/<name>/` |
