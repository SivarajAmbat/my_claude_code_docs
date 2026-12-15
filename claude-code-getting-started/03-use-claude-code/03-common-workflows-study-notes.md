# Common Workflows — Study Notes

> **Source:** [Common workflows – Claude Code Docs](https://code.claude.com/docs/en/common-workflows)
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

### Purpose
The page is a cookbook of short, step-by-step prompt recipes for everyday development work. It also covers resuming sessions, worktrees, plan mode, subagents and piping into scripts. For deeper prompting strategy, it points to the Best practices page.

### Prompt recipes
- **Understand a new codebase:** `cd` into the project and run `claude`. Ask for an overview first, then narrow down to architecture, data models and auth. Ask about conventions and request a glossary.
- **Find relevant code:** ask for the files behind a feature, how they work together, and how a flow runs from start to end. Use the project's own terms. A code intelligence plugin adds go-to-definition and find-references.
- **Fix bugs:** share the error and the command that reproduces it. Ask for several fix options, then apply one. Say whether the bug is intermittent.
- **Refactor:** find legacy usage, get suggestions, refactor while keeping behavior the same, then run the tests. Work in small, testable steps.
- **Tests:** find code that isn't covered, scaffold tests, add edge cases, then run and fix. Claude copies your existing test style.
- **Pull requests:** summarize the changes, run "create a pr", then improve the description. A PR created via `gh pr create` or `glab mr create` is linked to the session, so `claude --from-pr <n>` finds it later.
- **Documentation:** find undocumented functions, generate docs (JSDoc, docstrings), add examples, and check them against your standards.
- **Non-code folders:** Claude works in note vaults and markdown folders too. It re-reads a file on every tool call, so it sees edits made outside Claude.
- **Images:** drag and drop, paste with `Ctrl+V` (`Alt+V` on Windows/WSL), or give a file path. Use images for errors, mockups and schemas. `Cmd/Ctrl+Click` on `[Image #1]` opens the image.

### @ references
- `@file` inlines a file's contents, up to the Read tool's token limit (25,000 by default). Text files over 256 KB are not included.
- `@dir` gives a listing, not contents. `@server:resource` pulls in MCP resources.
- @ references also pull in the CLAUDE.md files of the file's directory and its parents.
- Hooks that guard reads don't run for @ includes. To block paths, use Read deny rules, or set `CLAUDE_CODE_DISABLE_FILE_MENTIONS=1` (v2.1.299+, user or managed scope only).

### Scheduling
There are four options:
- **Cloud scheduled tasks** (claude.ai/code/routines): run even when your machine is off, and can be triggered by the API or GitHub events.
- **Desktop scheduled tasks:** run on your machine, with local access.
- **GitHub Actions:** for repo events and cron.
- **`/loop`:** quick polling inside an open session.

Scheduled prompts run on their own and can't ask questions, so define what success looks like and what to do with the results.

### Other workflows
- **Ask Claude about Claude Code:** it answers from the current docs. `/powerup` gives interactive lessons.
- **Resume:** `claude --continue` prints "No conversation found to continue" if there's nothing to resume. Also `--resume` and `/resume`.
- **Parallel worktrees:** `claude --worktree <name>`. The repo needs at least one commit.
- **Plan mode:** `claude --permission-mode plan`, or press `Shift+Tab` until "⏸ plan mode on" shows.
- **Subagents:** "use a subagent to investigate…" keeps the main context clean.
- **Scripts:** `git log --oneline -20 | claude -p "summarize…"` for CI, pre-commit hooks or batch jobs.

> ⚠️ **Source inconsistency flagged:** in the rendered text, the @-reference section mentions setting an environment variable without naming it at first. It is only named later as `CLAUDE_CODE_DISABLE_FILE_MENTIONS`. The same section's 25,000-token limit is attributed to a tool whose name is missing in the text (presumably Read). A few cross-links to other pages are also blank in the rendered text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Prompt recipe | A reusable sequence of prompts for a task | A cooking recipe for code |
| 2 | Broad-to-narrow exploration | Overview first, then specifics | Look at the map, then the street |
| 3 | Domain language | Using the project's own terms in prompts | Speaking the house language |
| 4 | Code intelligence plugin | Gives go-to-definition and find-references | A GPS for code |
| 5 | Reproduction command | The command that triggers the bug | "Do this and it breaks" |
| 6 | Multiple fix options | Ask for several approaches before applying one | Pick from a menu |
| 7 | Behavior-preserving refactor | Modernize code without changing what it does | Repainting without moving walls |
| 8 | Incremental refactoring | Small, testable steps | One brick at a time |
| 9 | Test scaffolding | Generated test structure that matches existing style | The skeleton of the tests |
| 10 | Edge-case tests | Boundaries, errors, unexpected inputs | Testing the weird stuff |
| 11 | "create a pr" | Claude drafts and opens a pull request | Claude hands in your homework |
| 12 | PR–session link | Sessions are linked when Claude creates the PR | A receipt stapled to the work |
| 13 | `claude --from-pr` | Find sessions linked to a PR | Find the work by its receipt |
| 14 | Doc generation | Add JSDoc or docstrings, with examples | Writing labels on boxes |
| 15 | Non-code folders | Claude works in notes and markdown folders | Tidying your notebook, not just code |
| 16 | Fresh reads | Claude re-reads files on each tool call | Always looks again |
| 17 | Image input | Drag, paste or path | Showing Claude a picture |
| 18 | `Alt+V` paste | Image paste on Windows/WSL | The Windows paste trick |
| 19 | `@file` reference | Inlines file contents immediately | "Here, read this page" |
| 20 | `@dir` reference | Gives a listing, not contents | Showing the bookshelf, not the books |
| 21 | MCP @ resource | `@server:path` pulls in external data | Grabbing a toy from a friend's house |
| 22 | 25K token / 256 KB limits | @ include caps | The backpack has a size limit |
| 23 | `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | Stops @ from inlining content | "Just tell me the address" |
| 24 | Read deny rule | Blocks paths even for @ includes | A locked drawer |
| 25 | Cloud scheduled tasks | Anthropic-hosted recurring runs | A robot that works while you sleep |
| 26 | Desktop scheduled tasks | Recurring runs on your machine | An alarm on your own computer |
| 27 | `/loop` | In-session polling | Checking again and again while you watch |
| 28 | Explicit success criteria | Required for autonomous scheduled prompts | Telling the robot when it's done |
| 29 | `/powerup` | Interactive feature lessons | A tutorial game |
| 30 | `claude --worktree` | Isolated parallel checkout and session | A second desk with its own copy |
| 31 | Plan mode | Claude reads and proposes before editing | Draw the plan before building |
| 32 | `Shift+Tab` | Cycles permission modes, including plan | The mode switch button |
| 33 | Subagent delegation | Research in a separate context window | Send a scout, get the report |
| 34 | `claude -p` piping | Non-interactive use in scripts and CI | Claude as a pipe in a machine |

## Frameworks and mental models

**1. Universal recipe shape**
```
Locate → Understand → Propose options → Apply → Verify
```

**2. Task → recipe matcher**

| Task | Starter prompt idea |
|---|---|
| New repo | Overview, then architecture, models, auth |
| Bug | Error + repro command → options → fix |
| Legacy code | Find deprecated usage → refactor → run tests |
| Coverage | Find untested code → scaffold → edge cases → run |
| PR | Summarize → create PR → enrich description |
| Docs | Find gaps → generate → check standards |

**3. Getting content into context**

| Method | Best for |
|---|---|
| `@file` | Exact file, immediately |
| `@dir` | Structure overview |
| Image paste or drag | Errors, mockups, diagrams |
| Subagent | Large exploration without bloating context |

**4. Scheduling picker**
```
Must run when the laptop is off? → Cloud scheduled task
Needs local files or uncommitted work? → Desktop scheduled task
Tied to repo events / CI? → GitHub Actions
Just while I'm here? → /loop
```

**5. Session-level workflow tools**

| Need | Tool |
|---|---|
| Continue later | `--continue` / `--resume` |
| Parallel without collisions | `--worktree` |
| Review before edits | Plan mode |
| Automation | `claude -p` |

## Short quotes
1. "Start with broad questions, then narrow down to specific areas" — *Get a quick codebase overview*
2. "Do refactoring in small, testable increments" — *Refactor code*
3. "Directory references show file listings, not contents" — *Reference files and directories*
4. "The task runs autonomously, so it can't ask clarifying questions." — *Run Claude on a schedule*
5. "Delegate the exploration so only the findings come back." — *Delegate research to subagents*

## Q&A
1. **How should you start exploring a new codebase?** Run `claude` from the root, ask for an overview, then narrow down.
2. **What helps Claude navigate code precisely?** A code intelligence plugin for your language.
3. **What should you include when reporting a bug?** The reproduction command, the steps, the stack trace, and whether it's intermittent.
4. **How should you refactor safely?** In small steps, keeping behavior the same, then running the tests.
5. **How does Claude match your test style?** It reads your existing test files.
6. **How can you find the session that made a PR?** `claude --from-pr <number>`, or paste the PR URL into the picker search.
7. **Can Claude work outside code repos?** Yes, for example in note vaults and markdown folders.
8. **How do you paste an image on Windows?** `Alt+V`.
9. **What does `@src/components` give Claude?** A file listing, not the contents.
10. **Do Read hooks run for @-included files?** No. Use Read deny rules or `CLAUDE_CODE_DISABLE_FILE_MENTIONS=1`.
11. **What is the size cap for @-including a text file?** 256 KB (with a 25,000-token default limit).
12. **Which scheduling option runs while your computer is off?** Cloud scheduled tasks.
13. **What makes a good scheduled-task prompt?** Explicit success criteria and clear instructions for what to do with the results.
14. **Where does Claude get answers about its own features?** The current Claude Code docs.
15. **What does a worktree session need?** A repo with at least one commit.
16. **How do you enter plan mode mid-session?** Press `Shift+Tab` until "plan mode on" appears.
17. **Why use a subagent for research?** It keeps file reads out of your main context and returns only a summary.

## Flashcards

| Front | Back |
|---|---|
| Start a session in a project | `cd project && claude` |
| Paste an image (Mac/Linux) | `Ctrl+V` |
| Paste an image (Windows/WSL) | `Alt+V` |
| Open a referenced image | `Cmd/Ctrl+Click` on `[Image #N]` |
| Inline a file | `@path/to/file` |
| @ directory gives | A listing, not contents |
| MCP resource reference | `@server:resource` |
| Disable @ content inlining | `CLAUDE_CODE_DISABLE_FILE_MENTIONS=1` |
| @ text file size cap | 256 KB |
| Find PR-linked sessions | `claude --from-pr <n>` |
| Cloud scheduling URL | claude.ai/code/routines |
| In-session polling | `/loop` |
| Interactive lessons | `/powerup` |
| Resume the last session | `claude --continue` |
| Parallel isolated session | `claude --worktree <name>` |
| Start in plan mode | `claude --permission-mode plan` |
| Toggle modes mid-session | `Shift+Tab` |
| Script usage | `… | claude -p "prompt"` |
| Delegating exploration | "use a subagent to investigate…" |
| Refactor rule of thumb | Small, testable increments |
