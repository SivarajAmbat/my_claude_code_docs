# Set Up Claude Code in a Monorepo or Large Codebase — Study Notes

> **Source:** [Set up Claude Code in a monorepo or large codebase – Claude Code Docs](https://code.claude.com/docs/en/large-codebases)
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

### Why this guide exists
In huge repos or monorepos, the small-project defaults can flood the context window with irrelevant instructions and file reads — wasting tokens and hurting quality. The guide shows how to scope Claude to the part of the tree a task touches, and labels each setting as personal (local) or committed.

### Settings on this page (independent, layer together)
Per-directory `CLAUDE.md`; `claudeMdExcludes`; Read deny rules in `permissions.deny`; code intelligence plugins; `worktree.sparsePaths`; `--add-dir` / `additionalDirectories`; per-directory skills; a plugin in an internal marketplace. General context-saving workflow tips (e.g. exploring in a subagent) live in Best practices; org-wide rollout is a separate page.

### Example monorepo
A root `CLAUDE.md` plus `packages/api`, `packages/web`, `packages/shared`, each with its own `CLAUDE.md` (api and web also have `.claude/skills/`). In a single-tree codebase, substitute subsystem folders like `src/backend/`.

### Choose where to start Claude
- **From repo root:** access to every file; only root `CLAUDE.md` loads at launch, subdirectory files load on demand. Good for cross-package tasks.
- **From a subdirectory:** access to that subtree only (until granted more); that dir's and parents' `CLAUDE.md` load. Good for scoped work.
- `.claude/settings.json` is **not inherited** from parent directories the way `CLAUDE.md` is.

### Layer CLAUDE.md by directory
One root file tends to bloat or stay vague. Split into root (repo-wide rules: coding standards, commit format, "don't edit generated files") and per-package/subsystem files (stack-specific rules). Commit them; directory owners maintain theirs. Starting in `packages/api/` loads api + root files, nothing from `web`. Check loaded files under Memory files. Keep them current by reviewing in PRs, pruning after major model releases, and optionally a Stop hook that reads the transcript and proposes updates. `/doctor` can help trim.

### Per-directory CLAUDE.md vs path-scoped rules
- Per-directory `CLAUDE.md`: lives with the code, loads at launch or on demand; best when owners maintain their own conventions.
- `.claude/rules/` at root: central, loads when Claude touches files matching the rule's `paths:` glob; best for one central place or rules spanning scattered paths.

### Exclude irrelevant CLAUDE.md files
`claudeMdExcludes` skips files by path/glob (matched against absolute paths, so start with `**/`). Static, not a per-task toggle — change starting directory to switch focus instead. Personal use: `.claude/settings.local.json` (add it to gitignore yourself if created by hand). Arrays merge across user/project/local/managed scopes. An org-managed CLAUDE.md can't be excluded. Examples: exclude a whole package, every package's file but keep root, glob of legacy packages, or one absolute path.

### Reduce what Claude reads
- **Block generated/vendored code:** searches already respect `.gitignore`. For checked-in output, add `Read(...)` deny rules. Placement: committed `.claude/settings.json` (team; per start dir, not inherited), `.claude/settings.local.json` at root (just you; relative patterns still anchor at cwd, so use `//`-absolute paths if starting in subdirs), or managed settings (enforced). Pattern style `dir/**/*` blocks contents but still lets Claude list/cd into the dir. Deny rules cover built-in file tools, recognized Bash file commands and redirects, best-effort on Grep/Glob — but a raw Bash `grep -r`/`find` can still surface denied files.
- **Code intelligence:** LSP plugins (TypeScript, Python, Go, Rust, …) give go-to-definition, references and type errors without scanning. Install e.g. `/plugin install typescript-lsp@claude-plugins-official`. If the marketplace isn't found: `/plugin marketplace add anthropics/claude-plugins-official`; if the plugin isn't found: `/plugin marketplace update claude-plugins-official`. Needs the language server binary locally and GitHub network access.

### Scope worktrees and file access
- **Sparse worktrees:** `--worktree` normally checks out everything; `worktree.sparsePaths` uses git sparse-checkout to write only listed dirs plus root-level files. Lists merge across scopes (local can add, not remove). Paths are relative to repo root, directories only; include `.claude` if you need root settings/rules inside the worktree. All worktrees in a session (incl. subagents) share the list. Git's `extensions.worktreeConfig` is enabled while a sparse worktree exists and removed afterwards if Claude Code added it. `symlinkDirectories` (e.g. `node_modules`) links rather than duplicates big dirs. Both are read from the start dir before creation; inside the worktree, settings load from the worktree root, so put permissions/hooks in the root `.claude/settings.json`.
- **Cross-package access:** `permissions.additionalDirectories` (relative to start dir) or `claude --add-dir ../shared` / `/add-dir`. Loading differences: `additionalDirectories` never loads that dir's CLAUDE.md, rules or skills; `--add-dir` loads skills, and CLAUDE.md/rules only with `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`.

### Per-directory skills
Put skills under `<dir>/.claude/skills/<name>/SKILL.md`, commit with the code. They load on demand when relevant (e.g. an `api-testing` skill for `packages/api`, `component-patterns` for `packages/web`). A `paths` frontmatter field can scope a root skill by glob (e.g. `**/migrations/**`).

### Keep skills discoverable
Claude chooses from every discovered skill's name+description; only the chosen one loads fully. Scope: from a subdir → that dir, parents, user, enterprise; from root → root plus every subdir touched (can reach hundreds); `--add-dir` adds that sibling's. Descriptions may be truncated, so keep them short and front-load request words. Shared skills go in root `.claude/skills/` or a plugin (namespaced `plugin-name:skill-name`). Find unused skills via OpenTelemetry events with `OTEL_LOG_TOOL_DETAILS=1` (`skill.name`, `invocation_trigger`).

### Centralize when layering stops scaling
Per-directory files drift and go stale. Move content to on-demand mechanisms: skills, plugins (versioned, centrally owned, installable through managed settings), and MCP servers (e.g. expose an existing code search/RAG index). A SessionStart hook can print a plugin recommendation based on launch directory (stdout is added to context).

### Put it together
`packages/api/.claude/settings.json` holds sparsePaths, symlinkDirectories, additionalDirectories and deny rules — self-contained, not layered on root. `claudeMdExcludes` isn't needed when starting in the package. Because worktree sessions load root settings, the deny rules are duplicated in the root `.claude/settings.json`.

### Cross-package changes
Give Claude the whole change in one session for consistent decisions, and plan first in plan mode — the plan file is re-injected after each compaction.

### Next steps
Hooks for per-directory linters/type-checkers; cost management; the Claude blog post on large-codebase rollout.

> ⚠️ **Source inconsistency:** several fetched sentences are missing words/code (e.g. "end with  rather than " for the deny pattern suffix; "it checks out .claude/, and packages/shared/" omits `packages/api/`). Notes infer the intended meaning from the code samples — verify on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Context window cost | Irrelevant instructions/reads consume tokens and hurt quality | A backpack stuffed with things you don't need |
| 2 | Monorepo | One repo holding many packages | One big toy chest with many boxes |
| 3 | Starting directory | Where `claude` launches; sets access and loaded files | Which room you start playing in |
| 4 | Root CLAUDE.md | Repo-wide rules | House rules |
| 5 | Per-directory CLAUDE.md | Area-specific conventions next to the code | Room rules on each door |
| 6 | On-demand loading | Subdirectory CLAUDE.md loads when Claude goes there | Reading a room's rules when you walk in |
| 7 | Settings not inherited | `.claude/settings.json` doesn't cascade from parents | Each room needs its own copy of the safety sheet |
| 8 | Path-scoped rules | `.claude/rules/` files with a `paths:` glob | A rule that only wakes for certain toys |
| 9 | `claudeMdExcludes` | Glob list of CLAUDE.md/rules to never load | "Skip these notes" list |
| 10 | Scope merging | Array settings combine across user/project/local/managed | Everyone's lists get stapled together |
| 11 | `settings.local.json` | Personal, uncommitted settings | Your private diary page |
| 12 | Managed settings | Org-enforced, can't be overridden | Principal's rules |
| 13 | Read deny rule | `Read(...)` in `permissions.deny` blocking file opens | A "do not open" sign |
| 14 | `/**/*` suffix | Blocks contents but not the folder itself | You can peek at the box, not open it |
| 15 | `//`-absolute pattern | Absolute path form for deny rules | A full street address |
| 16 | Bash search gap | `grep -r`/`find` may still show denied files | Someone can still look through the window |
| 17 | Code intelligence plugin | LSP-backed definitions/references/type errors | A map instead of searching every drawer |
| 18 | Language server binary | Required local program for LSP plugins | The engine the map needs |
| 19 | Official marketplace | `claude-plugins-official` plugin catalog | The official toy store |
| 20 | `--worktree` | Starts session in an isolated git worktree | A separate sandbox copy |
| 21 | `worktree.sparsePaths` | Only listed dirs + root files are checked out | Only unpack the boxes you need |
| 22 | `symlinkDirectories` | Link big dirs like `node_modules` instead of copying | Pointing at the shared shelf |
| 23 | `extensions.worktreeConfig` | Git config needed while sparse worktree exists | A switch git flips for sparse mode |
| 24 | `additionalDirectories` | Setting granting access outside start dir | Keys to the neighbour's room |
| 25 | `--add-dir` | Runtime flag granting extra directory access | Borrowing keys for today |
| 26 | `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | Env var making `--add-dir` dirs load CLAUDE.md/rules | "Also read their room rules" |
| 27 | Per-directory skill | `.claude/skills/` inside an area, loaded when relevant | A how-to card kept in each room |
| 28 | Skill `paths` field | Glob that auto-loads a skill for matching files | A card that pops up for certain toys |
| 29 | Skill discovery | Claude picks via name+description | Reading labels on the cards |
| 30 | Plugin namespace | `plugin-name:skill-name` avoids collisions | Last names so two Sams don't mix up |
| 31 | `OTEL_LOG_TOOL_DETAILS=1` | Record skill names verbatim in telemetry | Writing down which cards got used |
| 32 | MCP-exposed search | Existing code search/RAG offered as a tool | Asking the librarian instead of reading every book |
| 33 | SessionStart hook | Script whose stdout enters context at start | A greeter giving a tip at the door |
| 34 | Plan mode + compaction | Plan file re-injected after each compaction | A checklist that survives memory clean-ups |

## Frameworks and mental models

**1. Goal → setting**

| I want to… | Use |
|---|---|
| Load only relevant conventions | Per-directory `CLAUDE.md` |
| Never load other teams' files | `claudeMdExcludes` |
| Block build/vendor reads | `permissions.deny` Read rules |
| Find symbols without scanning | Code intelligence plugin |
| Lighter worktrees | `worktree.sparsePaths` |
| Reach a sibling package | `--add-dir` / `additionalDirectories` |
| Area-specific procedures | Per-directory skills |
| One centrally governed convention set | Internal marketplace plugin |

**2. Where to start**
```
Task spans packages? ── yes ──> start at root (all files; root CLAUDE.md, others on demand)
        │ no
        └──> start in package (subtree access; package + parent CLAUDE.md)
```

**3. Extra directory loading matrix**

| Added via | Files | CLAUDE.md/rules | Skills |
|---|---|---|---|
| `additionalDirectories` | ✅ | Never | Never |
| `--add-dir` / `/add-dir` | ✅ | Only with env var | ✅ |

**4. Where deny rules go**

| Audience | File |
|---|---|
| Whole team | committed `.claude/settings.json` (per start dir) |
| Just me | root `.claude/settings.local.json` (use `//` paths if starting in subdirs) |
| Everyone, enforced | managed settings |

**5. Context-minimizing stack**
```
claudeMdExcludes   → fewer instructions
Read deny rules    → fewer irrelevant reads
LSP plugin         → fewer search reads in what remains
sparsePaths        → less on disk in worktrees
skills/plugins/MCP → load knowledge only on demand
```

**6. Worktree settings gotcha**
```
start in packages/api ─ read sparsePaths/symlinkDirectories ─> create worktree
worktree cwd = worktree ROOT ─> loads root .claude/settings.json
⇒ duplicate deny rules / hooks in the ROOT settings file
```

## Short quotes
1. "Each setting below is independent. They layer rather than replace each other" — *Settings on this page*
2. "Project settings in .claude/settings.json aren't inherited from parent directories the way CLAUDE.md files are." — *Choose where to start Claude*
3. "The exclusion list is static, not a per-task switch." — *Exclude irrelevant CLAUDE.md files*
4. "All worktrees in a session share the same sparsePaths" — *Check out only the directories you need*
5. "Claude Code re-injects the plan file after each compaction" — *Scope and plan changes that span packages*

## Q&A
1. **Why do defaults struggle in large codebases?** They fill context with unrelated instructions and file reads, costing tokens and quality.
2. **What loads when starting at the repo root?** Only root `CLAUDE.md`; subdirectory files load on demand. All files are accessible.
3. **What loads when starting in `packages/api/`?** Its `CLAUDE.md` and parents' (root), not `packages/web/`'s.
4. **Is `.claude/settings.json` inherited from parents?** No.
5. **When choose `.claude/rules/` over per-directory CLAUDE.md?** When you want conventions centralized or a rule spans scattered paths.
6. **How should `claudeMdExcludes` patterns start?** With `**/`, since they match absolute paths.
7. **Can you exclude an org-managed CLAUDE.md?** No.
8. **Do Read deny rules stop a Bash `grep -r`?** No, such output can still include denied files.
9. **Why use `dir/**/*` rather than `dir/**`?** So contents are blocked but Claude can still list or cd into the folder.
10. **What does a code intelligence plugin need locally?** The language's server binary (and GitHub access to install from the official marketplace).
11. **What does `worktree.sparsePaths` always include?** Root-level files; root-level directories like `.claude` must be listed.
12. **Can a local settings file remove sparse paths?** No — lists merge, so local can only add.
13. **Why duplicate deny rules in root settings?** Worktree sessions run from the worktree root and load root settings.
14. **Does `additionalDirectories` load that directory's skills?** No; only `--add-dir` does.
15. **How do you make `--add-dir` load CLAUDE.md?** Set `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`.
16. **How do you keep skills discoverable?** Short, keyword-first descriptions; shared ones at root or in a plugin.
17. **How can you find unused skills?** OpenTelemetry with `OTEL_LOG_TOOL_DETAILS=1`, checking `skill.name` and `invocation_trigger`.
18. **Best approach for a cross-package refactor?** One session for the whole change, planned first in plan mode.

## Flashcards

| Front | Back |
|---|---|
| Skip specific CLAUDE.md files | `claudeMdExcludes` |
| Block reading files | `Read(...)` in `permissions.deny` |
| Personal settings file | `.claude/settings.local.json` |
| Path-scoped rules folder | `.claude/rules/` |
| Sparse worktree key | `worktree.sparsePaths` |
| Avoid duplicating node_modules | `worktree.symlinkDirectories` |
| Runtime extra dir flag | `--add-dir` |
| Settings extra dir key | `permissions.additionalDirectories` |
| Env var for add-dir CLAUDE.md | `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` |
| Install TS LSP | `/plugin install typescript-lsp@claude-plugins-official` |
| Marketplace missing fix | `/plugin marketplace add anthropics/claude-plugins-official` |
| Plugin missing fix | `/plugin marketplace update claude-plugins-official` |
| Skill file name | `SKILL.md` |
| Skill glob scoping field | `paths` |
| Plugin skill naming | `plugin-name:skill-name` |
| Telemetry var for skill names | `OTEL_LOG_TOOL_DETAILS=1` |
| Git setting during sparse worktree | `extensions.worktreeConfig` |
| Settings inherited from parents? | No (CLAUDE.md is) |
| Hook that injects context at start | SessionStart hook (stdout) |
| What survives compaction | The plan-mode plan file |
| Already excluded from searches | `.gitignore` paths |
