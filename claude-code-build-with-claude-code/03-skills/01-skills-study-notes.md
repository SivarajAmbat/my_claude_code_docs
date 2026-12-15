# Extend Claude with skills — Study Notes

> **Source:** [Extend Claude with skills – Claude Code Docs](https://code.claude.com/docs/en/skills)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source caveat:** The captured text had dropped words in places (e.g. the setting name for the description budget, the file that moved personal skills to `.trash` before v2.1.280, and some links). Those spots are summarised loosely here. One oddity worth flagging: the page says a nested skill loads once Claude touches its folder, but also that nested skills don't load while the sandbox is on.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What a skill is
A skill is a folder holding a `SKILL.md` file (YAML frontmatter plus Markdown instructions). Claude can load it when it's relevant, or you run it with `/skill-name`. Make one when you keep pasting the same checklist or procedure, or when part of CLAUDE.md has become a procedure. Big advantage over CLAUDE.md: only the short description sits in context; the body loads on use. Skills follow the open Agent Skills standard, with Claude Code extras. Old `.claude/commands/*.md` files still work and are now treated as skills.

### Bundled skills
Prompt-based skills that ship with Claude Code, e.g. `/doctor`, `/code-review`, `/batch`, `/debug`, `/loop`, `/claude-api`. Turn them off with `disableBundledSkills`.
- **`/doctor`** — setup checkup (install health, unused extensions vs. context cost, CLAUDE.md duplication, permissions, usage). Proposes, then asks before changing. `claude doctor` in a shell is a read-only version; `/doctor prompt-audit` checks instructions instead.
- **`/run`, `/verify`, `/run-skill-generator`** — launch the app and check changes against the real running app. The generator records a launch recipe as `.claude/skills/run-<name>/`. `/verify` can save its own recipe too.
- A user-authored `verify` or `simplify` skill makes Claude run it before each commit (unless it's docs/tests only, or `includeGitInstructions` is off).
- **`/claude-api`** — Claude API reference plus subcommands like `migrate`, `upgrade`, `cost-optimize`, `build-eval`, `hillclimb`, `managed-agents-onboard`.

### Creating and placing skills
Example: a `summarize-changes` skill in `~/.claude/skills/` that injects `` !`git diff HEAD` `` output. Locations: enterprise (managed), personal (`~/.claude/skills/`), project (`.claude/skills/`), nested subfolders, `--add-dir` folders, plugins (`/plugin:skill`), and claude.ai account skills. Rules: symlinks ok; `synced` and `anthropic-skills` names are reserved; odd characters (zero-width, `<`, `>`) break loading.

### Monorepos, added dirs, name clashes
Project skills load from the start folder up to the repo root. Nested skills load once Claude touches files there (or via `/add-dir`). Clash rules: enterprise > personal > project; your skill overrides a bundled one or a built-in command (aliases still reach the original); skill beats a same-named command file; added-directory and nested clashes get prefixed names like `/cli:verify` or `/apps/web:deploy`.

### Cowork, cloud and synced skills
Cloud and Cowork sessions don't read your local `~/.claude/skills/`; enable the skill on your claude.ai account or commit it to the repo. Terminal sessions signed in with claude.ai download account skills into `~/.claude/skills/synced/` and keep them updated (download-only — local edits are overwritten). Synced skills run as `/<name>` or `/anthropic-skills:<name>` if the short name is taken. MCP servers can also serve skills, but many frontmatter features and `!` commands don't apply to them.

### Lifecycle and editing
Skill folders are watched, so edits apply live. Remove by deleting the folder, disabling the plugin, turning it off on claude.ai, or via `skillOverrides`. An invoked skill's text enters the conversation once and stays; it isn't re-read. After compaction, each recent skill keeps its first ~5,000 tokens within a 25,000-token shared budget.

### Configuring
Two styles of content: **reference** (conventions, applied inline) and **task** (step-by-step actions, often manual-only). Keep bodies short; keep SKILL.md under ~500 lines and move detail into supporting files referenced from it. Key frontmatter: `name`, `description` (recommended; description + `when_to_use` capped at 1,536 chars), `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context: fork`, `agent`, `background`, `hooks`, `paths`, `shell`, `metadata`, plus spec fields `license` and `compatibility`. Unknown fields are silently ignored; outside Claude Code (claude.ai upload, Skills API) only six spec fields are allowed, and extras cause a hard error.

### Arguments and substitutions
`$ARGUMENTS`, `$ARGUMENTS[N]`, `$N`, named `$name`, plus `${CLAUDE_SESSION_ID}`, `${CLAUDE_EFFORT}`, `${CLAUDE_SKILL_DIR}`, `${CLAUDE_PROJECT_DIR}`, `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PLUGIN_DATA}`. If no placeholder takes the args, they're appended as `ARGUMENTS: …`. Escape with a single backslash. You can stack up to six skills at the start of a terminal message.

### Invocation control and permissions
`disable-model-invocation: true` → only you can run it (and its description leaves context). `user-invocable: false` → only Claude. A `/name` at the start of a message runs it; mid-sentence it only grants permission. `allowed-tools` pre-approves tools for that turn only; review repo skills since they can grant themselves access. Permission rules `Skill(name)` / `Skill(name *)` allow or deny; denying `Skill` disables all. `skillOverrides` sets `on`, `name-only`, `user-invocable-only`, `off`.

### Advanced
- **Dynamic context:** `` !`cmd` `` (at line start or after whitespace) or a ` ```! ` block runs before Claude sees the skill; a failure aborts the whole invocation (use `|| true`). 2-minute timeout, cwd follows the session shell, no permission prompts — deny rules abort. Disable with `disableSkillShellExecution`.
- **`context: fork`:** runs the skill as a fresh subagent (no chat history) of type `agent` (e.g. `Explore`), in the background by default. Only useful for task-style skills.
- **Evaluate:** compare fresh sessions with and without the skill; use `claude plugin eval` or the `skill-creator` plugin. `/skill-doctor` shows cost and usage.

### Troubleshooting
Not triggering → sharpen the description, check name validity, run `--debug` for YAML errors, `claude plugin validate`. Triggers too often → narrower description or manual-only. Stops following → use a hook for hard rules, phrase guidance as standing, re-invoke after compaction. Descriptions cut → listing budget is ~1% of context; use `name-only` for low-priority skills.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Skill | Folder with `SKILL.md` that extends Claude | A recipe card Claude can pick up |
| 2 | `SKILL.md` | Frontmatter + Markdown instructions | The card itself: title on top, steps below |
| 3 | Frontmatter | YAML between `---` lines at the top | The label on the recipe box |
| 4 | `description` | Tells Claude when to use the skill | "Use me when you're hungry for pancakes" |
| 5 | Lazy loading | Only the description is in context until use | The book stays shut until you need it |
| 6 | Bundled skills | Prompt-based skills shipped with Claude Code | Recipes that came with the kitchen |
| 7 | `/doctor` | Setup checkup that proposes fixes | A check-up at the doctor |
| 8 | `/run` & `/verify` | Launch and check the real app | Actually tasting the cake |
| 9 | `/run-skill-generator` | Records how to launch your project | Writing down how to turn the oven on |
| 10 | Personal skill | In `~/.claude/skills/`, all your projects | Your own recipe notebook |
| 11 | Project skill | In repo `.claude/skills/`, shared | The family cookbook |
| 12 | Nested skill | In a subfolder; loads when Claude works there | A recipe taped inside one cupboard |
| 13 | Enterprise skill | Deployed via managed settings | Recipes from the school cafeteria |
| 14 | Plugin skill | Namespaced `/plugin:skill` | Recipes that come with a new gadget |
| 15 | Synced skills | claude.ai account skills downloaded to `synced/` | Recipes from your online account |
| 16 | `anthropic-skills:` prefix | Full name of a synced skill | The surname used when two share a first name |
| 17 | Name precedence | Enterprise > personal > project | The head chef's recipe wins |
| 18 | Reference vs task content | Knowledge applied inline vs a step list | Tips vs instructions |
| 19 | Supporting files | Extra docs/scripts beside SKILL.md | The appendix at the back |
| 20 | `disable-model-invocation` | Only you can run it | A button only grown-ups press |
| 21 | `user-invocable: false` | Only Claude can use it | Background facts the helper just knows |
| 22 | `allowed-tools` | Pre-approved tools for the invoking turn | A hall pass for one lesson |
| 23 | `disallowed-tools` | Tools removed while the skill is active | Putting the scissors away |
| 24 | `$ARGUMENTS` / `$N` | Placeholders for what you type after the name | Fill-in-the-blanks |
| 25 | `${CLAUDE_SKILL_DIR}` | Path to the skill's own folder | "Where my recipe card lives" |
| 26 | Dynamic context `` !`cmd` `` | Shell output injected before Claude reads | Checking the fridge before writing the list |
| 27 | Injected-command failure | Any non-zero exit aborts the skill | One bad egg ruins the batch |
| 28 | `context: fork` | Run the skill as an isolated subagent | Sending a helper to another room with a note |
| 29 | `agent` field | Which subagent type runs the fork | Which helper you send |
| 30 | `background` | Fork runs in background unless `false` | Helper works while you keep playing |
| 31 | `paths` | Globs that activate the skill for matching files | Only use this recipe for cakes |
| 32 | Skill content lifecycle | Loaded once, stays, not re-read | You read the card once and remember it |
| 33 | Compaction budget | 5k tokens per skill, 25k total re-attached | Only the first page survives the tidy-up |
| 34 | `Skill(...)` rules | Allow/deny skills in permissions | A list of allowed recipes |
| 35 | `skillOverrides` | Settings-level visibility: on/name-only/user-invocable-only/off | Hiding cards without tearing them |
| 36 | `/skill-doctor` | Reports cost and usage per skill | Finding recipes you never cook |
| 37 | Baseline eval | With vs without skill in fresh sessions | Taste test with and without the secret sauce |
| 38 | Description budget | Listing capped at ~1% of context | Only so much room on the menu board |

## Frameworks and mental models

**1. Skill vs CLAUDE.md**

| Put it in… | When |
|---|---|
| CLAUDE.md | Short facts that should always be in context |
| Skill | Procedures, checklists, long reference loaded only when needed |
| Hook | Rules that must hold every single time |

**2. Who can invoke it**

| Setting | You | Claude | Description in context |
|---|---|---|---|
| default | ✔ | ✔ | yes |
| `disable-model-invocation: true` | ✔ | ✘ | no |
| `user-invocable: false` | ✘ | ✔ | yes |

**3. Where to save it**
```
Just me, everywhere? ───────> ~/.claude/skills/<name>/
My team, this repo? ────────> .claude/skills/<name>/ (commit)
One package in a monorepo? ─> <pkg>/.claude/skills/<name>/
Whole org? ─────────────────> managed settings or a plugin
Cloud/Cowork too? ──────────> enable on claude.ai or commit to repo
```

**4. Name clash resolution (simplified)**
```
enterprise > personal > project
your skill  > bundled skill / built-in command (aliases still hit original)
skill       > .claude/commands file
added-dir / nested clashes → prefixed names (/cli:verify, /apps/web:deploy)
plugin skills never clash (namespaced)
```

**5. Skill rendering pipeline**
```
invoke → substitute $ARGUMENTS & ${CLAUDE_*} → run !`cmd` (permission check, 2-min timeout)
      → any failure? abort : insert rendered text once into conversation
```

**6. `skillOverrides` states**

| Value | Claude sees | `/` menu |
|---|---|---|
| `on` | name + description | yes |
| `name-only` | name | yes |
| `user-invocable-only` | hidden | yes |
| `off` | hidden | hidden |

**7. Fork vs subagent-with-skills**

| Approach | System prompt | Task |
|---|---|---|
| Skill with `context: fork` | agent type's | the SKILL.md body |
| Subagent with `skills` field | subagent's body | Claude's delegation message |

## Short quotes
1. "a skill's body loads only when it's used" — *intro*
2. "Keep SKILL.md under 500 lines. Move detailed reference material to separate files." — *Add supporting files*
3. "A failed command aborts the entire skill invocation, not just its own placeholder." — *When an injected command fails*
4. "Seeing a skill trigger tells you Claude found it, not that it did what you intended." — *Evaluate and iterate on a skill*

## Q&A
1. **When should you write a skill?** When you keep pasting the same instructions or a CLAUDE.md section has turned into a procedure.
2. **Why is a skill cheaper than CLAUDE.md?** Only its description is in context until it's used.
3. **Do old `.claude/commands/` files still work?** Yes; they act as skills but can't have supporting files, `name` or `paths`.
4. **What's the only recommended frontmatter field?** `description`.
5. **How do you stop Claude running a deploy skill on its own?** `disable-model-invocation: true`.
6. **What does `` !`git diff HEAD` `` do in a skill?** Runs before Claude reads the skill and inlines the output.
7. **What happens if an injected command exits non-zero?** The whole invocation aborts; add `|| true` if non-zero is expected.
8. **Which wins: a personal or project skill with the same name?** Personal.
9. **Why might a skill be "not found" in a cloud routine?** Cloud sessions don't read local `~/.claude/skills/`.
10. **Can you edit synced skills locally?** Edits aren't uploaded and get overwritten; change them on claude.ai.
11. **How long does an `allowed-tools` grant last?** Until you send your next message after the invoking turn.
12. **What does `context: fork` give the subagent?** The skill body as its prompt, without your conversation history.
13. **What happens to skills after compaction?** The latest invocation of each is re-attached, first 5,000 tokens each, 25,000 total.
14. **How do you hide a shared repo skill without editing it?** Set it in `skillOverrides`, e.g. `"off"` or `"name-only"`.
15. **How do you disable all skills for Claude?** Deny the `Skill` tool in permissions.
16. **Why would `argument-hint` fail on claude.ai upload?** Only the six spec fields are allowed there; extras give a hard error.
17. **How do you find unused, costly skills?** `/skill-doctor`.
18. **Claude stopped following a must-always rule — fix?** Move the rule into a hook.

## Flashcards

| Front | Back |
|---|---|
| Personal skills path | `~/.claude/skills/<name>/SKILL.md` |
| Project skills path | `.claude/skills/<name>/SKILL.md` |
| Plugin skill command form | `/plugin-name:skill-name` |
| Synced skill full name | `/anthropic-skills:<name>` |
| Synced skills folder | `~/.claude/skills/synced/` |
| Manual-only field | `disable-model-invocation: true` |
| Claude-only field | `user-invocable: false` |
| Pre-approve tools | `allowed-tools` |
| Run in subagent | `context: fork` (+ `agent`) |
| All arguments placeholder | `$ARGUMENTS` |
| First argument shorthand | `$0` |
| Skill folder variable | `${CLAUDE_SKILL_DIR}` |
| Inline shell injection | `` !`command` `` |
| Multi-line injection | fenced block opened with ` ```! ` |
| Disable shell injection | `disableSkillShellExecution` |
| Turn off bundled skills | `disableBundledSkills` |
| Visibility setting | `skillOverrides` |
| Permission rule, prefix match | `Skill(name *)` |
| Description + when_to_use cap | 1,536 characters |
| Max SKILL.md length advice | under 500 lines |
| Injected command timeout | 2 minutes |
| Compaction per-skill keep | first 5,000 tokens (25,000 total) |
| Setup checkup | `/doctor` |
| Skill cost/usage report | `/skill-doctor` |
| Validate frontmatter | `claude plugin validate .claude/skills` |
| Eval plugin | `skill-creator@claude-plugins-official` |
