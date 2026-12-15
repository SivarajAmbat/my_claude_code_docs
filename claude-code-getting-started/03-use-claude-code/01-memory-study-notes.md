# How Claude Remembers Your Project (Memory) — Study Notes

> **Source:** [How Claude remembers your project – Claude Code Docs](https://code.claude.com/docs/en/memory)
> **Captured:** 2026-12-13
> **Note:** These are my own study notes, paraphrased. They do not copy the original page. Check the source for the authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Two memory systems
Every session starts with an empty context. Two mechanisms carry knowledge from one session to the next:
- **CLAUDE.md** (or **AGENTS.md**): instructions *you* write.
- **Auto memory**: notes *Claude* writes based on your corrections and preferences.

Both are only context. Neither is enforced. To actually block something, use permissions or hooks.

### When and where to write CLAUDE.md
Add something when Claude repeats a mistake, a code review catches missing knowledge, you find yourself retyping the same correction, or a new teammate would need the information. Keep it to facts that matter in every session. Move procedures to skills and area-specific guidance to rules.

There are four scopes, loaded from broadest to most specific:
- **Managed policy**: OS-level path, for the whole organization.
- **User**: `~/.claude/CLAUDE.md`.
- **Project**: `./CLAUDE.md` or `./.claude/CLAUDE.md`, shared through git.
- **Local**: `./CLAUDE.local.md`, kept out of git with gitignore.

`/init` generates a starter file. With `CLAUDE_CODE_NEW_INIT=1`, it runs an interactive multi-phase flow that can also set up skills and hooks.

### Writing effective instructions
- Write instructions concrete enough to check, for example "2-space indentation" rather than "format nicely".
- Keep each file under about 200 lines.
- Use headers and bullets.
- Remove contradictions.
- `/doctor prompt-audit` (v2.1.283+) reports stale or conflicting instructions and proposes edits, without changing your files.

### Imports
`@path` imports other files. Paths are relative to the importing file, and nesting goes at most 4 hops deep. Escape spaces with a backslash. Quoted paths and paths inside code spans are not imported. Imports help organization but don't save context. Imports from outside the project need a one-time approval. Imports in user-scope files are trusted.

### Loading order
- Files in the working directory and its ancestors load at launch. The filesystem root is skipped.
- All files are concatenated, from the top directory down. At each level, CLAUDE.local.md comes after CLAUDE.md.
- Subdirectory files load when Claude touches a file in that subdirectory.
- HTML comments are stripped from what Claude sees.
- `--add-dir` directories load memory only when `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` is set.

### Rules (`.claude/rules/`)
- One topic per markdown file, discovered recursively.
- Rules without `paths` frontmatter load at launch.
- Rules with `paths` globs load only when matching files are read or edited. Brace expansion is capped at 1,000 patterns and 4 MiB.
- `paths` is the only frontmatter field that is read.
- Symlinks are supported. Targets outside the project count as external imports, and network paths are not followed.
- User rules in `~/.claude/rules/` load before project rules. Neither overrides the other.

### Large teams
- A managed CLAUDE.md, or the `claudeMd` key in managed settings, provides org guidance. Hard enforcement belongs in managed settings, such as `permissions.deny` or `sandbox.enabled`.
- `claudeMdExcludes` uses globs to skip irrelevant files in a monorepo. It cannot exclude the managed file.

### AGENTS.md
From v2.1.277, Claude reads AGENTS.md by default, but only when no CLAUDE.md, `.claude/CLAUDE.md` or CLAUDE.local.md exists in the working directory or above it. The **Project instructions** option in `/config` has four values: `claude-md-or-agents-md` (the default), `claude-md-and-agents-md`, `claude-md` and `managed-only`. It is set under `pluginConfigs` → `cc-plugin-agents-md@builtin`, which was called `agents-md@builtin` before v2.1.285. AGENTS.local.md, AGENTS.override.md and `.agents/` are not read. You can share the file with other tools through an `@AGENTS.md` import or a symlink. On Windows, use the import rather than a symlink. `/init` can also migrate Cursor and Copilot rules.

### Auto memory
- Claude saves four types of note: user, feedback, project and reference. It skips anything it can work out from the code.
- On by default for local sessions. Toggle it in `/memory` (`autoMemoryEnabled`), or set `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.
- Stored in `~/.claude/projects/<project>/memory/`, with one directory per git repo that all worktrees share. It stays on the local machine. `autoMemoryDirectory` changes the location.
- The `MEMORY.md` index loads at start, up to 200 lines or 25 KB. Topic files are read when needed. Memory files are exempt from transcript cleanup.

### Troubleshooting
- Check `/context all` → Memory files.
- Make instructions specific and remove conflicts.
- Adjust `includeGitInstructions` and `attribution` if your rules clash with the built-in git guidance.
- Use hooks for things that must happen.
- The `InstructionsLoaded` hook logs what loaded and why.
- The project-root CLAUDE.md is reloaded after `/compact`. Instructions given only in chat are lost.
- Oversized on-demand files are truncated. Size warnings start at about 40,000 characters per file with a 200K window. Files over 4 MiB are skipped.

> ⚠️ **Source inconsistency flagged:** to confirm a file loaded, the page points to `/context all` in several places, but the AGENTS.md section says to use `/memory` (because `/context` didn't list AGENTS.md before v2.1.280). The intro to "Set up a project CLAUDE.md" also has a missing command name in the rendered text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Fresh context window | Each session starts without memory | Waking up with a clean slate |
| 2 | CLAUDE.md | A markdown file of persistent instructions you write | A note you leave for Claude |
| 3 | Auto memory | Notes Claude writes itself across sessions | Claude's own diary |
| 4 | Context, not config | Memory guides behavior but doesn't enforce it | Advice, not a locked door |
| 5 | Managed policy CLAUDE.md | Org-wide file at an OS path, set by IT | School rules from the principal |
| 6 | User CLAUDE.md | `~/.claude/CLAUDE.md`, applies to all your projects | Your personal habits |
| 7 | Project CLAUDE.md | `./CLAUDE.md`, shared through git | The class rules |
| 8 | CLAUDE.local.md | Personal project notes, gitignored | A private sticky note |
| 9 | `/init` | Generates or improves a starter CLAUDE.md | Claude writing its own first note |
| 10 | `CLAUDE_CODE_NEW_INIT` | Interactive multi-phase `/init` | A guided setup interview |
| 11 | `/doctor prompt-audit` | Finds stale or conflicting instructions | A spelling check for your rules |
| 12 | `@path` import | Pulls another file into context | "See also page 5" |
| 13 | Import depth | At most 4 hops | Only 4 links in the chain |
| 14 | External import approval | One-time dialog for imports from outside the project | Asking before opening a stranger's letter |
| 15 | Ancestor loading | Working directory and parent folders load at launch | Reading every note on the way into the room |
| 16 | On-demand subdirectory loading | Nested files load when Claude touches that folder | Opening a drawer's note only when you open the drawer |
| 17 | HTML comment stripping | `<!-- -->` notes are hidden from Claude | Whispering to humans only |
| 18 | `--add-dir` memory | Needs `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` | Inviting a neighbor's notes in |
| 19 | `.claude/rules/` | Modular, topic-based instruction files | Separate folders for each subject |
| 20 | Path-scoped rule | A rule with `paths` globs that loads only for matching files | Rules for the kitchen apply in the kitchen |
| 21 | Brace expansion budget | 1,000 patterns / 4 MiB per rule | You can't list a million rooms |
| 22 | User-level rules | `~/.claude/rules/`, loaded before project rules | Your own rules travel with you |
| 23 | Symlinked rules | Shared rule sets linked into projects | One rulebook, many classrooms |
| 24 | `claudeMd` setting key | Inline managed CLAUDE.md in managed settings | A principal's note built into the system |
| 25 | `claudeMdExcludes` | Globs to skip CLAUDE.md files | "Ignore that other team's note" |
| 26 | AGENTS.md | Cross-tool instruction file, read when there's no CLAUDE.md | A note every robot can read |
| 27 | Project instructions setting | Chooses CLAUDE.md, AGENTS.md, both, or managed-only | Picking which notes to read |
| 28 | `cc-plugin-agents-md@builtin` | Built-in plugin that reads AGENTS.md | The reader for the shared note |
| 29 | Memory types | user, feedback, project, reference | Four diary sections |
| 30 | MEMORY.md | Index loaded at start (200 lines / 25 KB) | The diary's table of contents |
| 31 | Topic files | Detailed memories read on demand | Diary pages you flip to |
| 32 | `autoMemoryEnabled` | Setting that toggles auto memory | The diary on/off switch |
| 33 | `autoMemoryDirectory` | Custom location for auto memory | Keeping the diary in another drawer |
| 34 | `/memory` | Browse, edit and toggle memory files | The memory control panel |
| 35 | `InstructionsLoaded` hook | Logs which instruction files loaded and why | A sign-in sheet for notes |
| 36 | Compaction survival | Root CLAUDE.md is re-read after `/compact` | The fridge note stays after cleaning |

## Frameworks and mental models

**1. Which mechanism?**

| Need | Use |
|---|---|
| Always-true facts or conventions | CLAUDE.md |
| Guidance for one area or file type | Path-scoped rule |
| A multi-step procedure | Skill |
| Must happen every time | Hook |
| Must be blocked | Permissions / managed settings |
| Learned preferences | Auto memory |

**2. Load order (broad → specific, later = read last)**
```
Managed → User (~/.claude) → ancestor dirs top→down → cwd CLAUDE.md → cwd CLAUDE.local.md
                                   (subdirectory files: on demand)
```

**3. CLAUDE.md vs auto memory**

| | CLAUDE.md | Auto memory |
|---|---|---|
| Author | You | Claude |
| Content | Rules | Learnings |
| Loaded | Every session | First 200 lines / 25 KB of MEMORY.md |

**4. AGENTS.md decision**
```
CLAUDE.md / .claude/CLAUDE.md / CLAUDE.local.md in cwd or above?
  yes → read CLAUDE.md only (unless claude-md-and-agents-md)
  no  → read AGENTS.md
```

**5. Guidance vs enforcement (org)**

| Concern | Where |
|---|---|
| Block tools or paths | `permissions.deny` |
| Sandbox | `sandbox.enabled` |
| Style, compliance reminders | Managed CLAUDE.md |

**6. "Claude isn't following my rules" checklist**
```
Loaded? (/context all) → specific? → conflicts? → competing built-ins?
  → must-happen? make it a hook → still lost after /compact? put it in CLAUDE.md
```

## Short quotes
1. "The more specific and concise your instructions, the more consistently Claude follows them." — *CLAUDE.md vs auto memory*
2. "Treat CLAUDE.md as the place you write down what you'd otherwise re-explain." — *When to add to CLAUDE.md*
3. "target under 200 lines per CLAUDE.md file." — *Write effective instructions*
4. "Auto memory is machine-local." — *Storage location*
5. "Project-root CLAUDE.md survives compaction" — *Instructions seem lost after /compact*

## Q&A
1. **What are the two ways knowledge persists across sessions?** CLAUDE.md files (written by you) and auto memory (written by Claude).
2. **Are CLAUDE.md instructions enforced?** No. They're context. Use permissions or hooks for enforcement.
3. **Name the four CLAUDE.md scopes.** Managed policy, user, project and local.
4. **Where do personal, uncommitted project notes go?** `CLAUDE.local.md`, added to `.gitignore`.
5. **What does `/init` do if a CLAUDE.md already exists?** It suggests improvements rather than overwriting the file.
6. **Do imports reduce context cost?** No. Imported files load together with the file that imports them.
7. **How do you mention a path without importing it?** Wrap it in backticks.
8. **When do subdirectory CLAUDE.md files load?** When Claude reads, writes or edits a file in that subdirectory.
9. **What is the only frontmatter field a rule supports?** `paths`.
10. **Which wins when a user rule and a project rule conflict?** Neither is guaranteed to win. Keep them consistent.
11. **How do you skip other teams' CLAUDE.md files in a monorepo?** Use `claudeMdExcludes`, ideally in `.claude/settings.local.json`.
12. **When does Claude read AGENTS.md by default?** When there's no CLAUDE.md, `.claude/CLAUDE.md` or CLAUDE.local.md in the working directory or above it.
13. **Why prefer an `@AGENTS.md` import over a symlink on Windows?** Symlinks need admin rights or Developer Mode, and they can check out as plain text files.
14. **What are the four auto memory types?** user, feedback, project and reference.
15. **Where is auto memory stored?** `~/.claude/projects/<project>/memory/`, shared across the repo's worktrees.
16. **How much of MEMORY.md loads at start?** The first 200 lines or 25 KB, whichever limit comes first.
17. **How do you disable auto memory for one project?** Set `"autoMemoryEnabled": false` in the project settings.
18. **Why might instructions vanish after `/compact`?** They were given only in chat, or they live in nested or path-scoped files that haven't reloaded yet.
19. **How can you debug which instruction files loaded?** Use the `InstructionsLoaded` hook, or `/context all`.

## Flashcards

| Front | Back |
|---|---|
| User CLAUDE.md path | `~/.claude/CLAUDE.md` |
| Project CLAUDE.md paths | `./CLAUDE.md` or `./.claude/CLAUDE.md` |
| Managed CLAUDE.md on Linux | `/etc/claude-code/CLAUDE.md` |
| Personal project file | `CLAUDE.local.md` |
| Target CLAUDE.md length | Under 200 lines |
| Import syntax | `@path/to/file` |
| Max import depth | 4 hops |
| Audit command | `/doctor prompt-audit` |
| Interactive init env var | `CLAUDE_CODE_NEW_INIT=1` |
| Load memory from `--add-dir` | `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` |
| Rules folder | `.claude/rules/` |
| Rule scoping field | `paths` |
| Exclude CLAUDE.md files | `claudeMdExcludes` |
| Inline managed CLAUDE.md | `claudeMd` key in managed settings |
| Default Project instructions value | `claude-md-or-agents-md` |
| AGENTS.md plugin ID | `cc-plugin-agents-md@builtin` |
| Minimum version for reading AGENTS.md | v2.1.277 |
| Auto memory folder | `~/.claude/projects/<project>/memory/` |
| MEMORY.md load limit | 200 lines / 25 KB |
| Disable auto memory env var | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` |
| Custom memory location setting | `autoMemoryDirectory` |
| Verify loaded memory files | `/context all` → Memory files |
| Hook that logs loaded instructions | `InstructionsLoaded` |
| Size at which CLAUDE.md is skipped | Over 4 MiB |
| Hidden maintainer notes | Block-level HTML comments |
