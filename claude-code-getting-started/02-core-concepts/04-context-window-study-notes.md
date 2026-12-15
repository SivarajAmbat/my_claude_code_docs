# Explore the Context Window — Study Notes

> **Source:** [Explore the context window – Claude Code Docs](https://code.claude.com/docs/en/context-window)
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

### What the page is
The page is an interactive timeline simulation (the visual isn't in the captured text) of how the context window fills during one session. The context window is everything Claude "knows" in the session, including content you never see in the terminal.

### What the timeline shows
- **Before you type:** CLAUDE.md (or AGENTS.md), auto memory, MCP tool names and skill descriptions load. An output style or `--append-system-prompt` text may also load.
- **While Claude works:** every file read adds tokens, path-scoped rules attach when matching files are touched, and PostToolUse hooks fire after edits.
- **Follow-up prompt:** a subagent does the research in its own window, and only a summary plus a small metadata trailer returns.
- **End:** `/compact` replaces history with a structured summary, and most startup content reloads.

### What survives compaction
- Stays in effect: the system prompt and output style.
- Reloaded from disk: the root CLAUDE.md, unscoped rules, auto memory, and the plan-mode plan.
- Skill descriptions are rebuilt (v2.1.304+), and a fresh git status is read if the session had one.
- Reloaded on demand (and otherwise summarized away): path-scoped rules and nested CLAUDE.md files.
- Files: up to five of the most recently modified come back as text, or only as a path (shown as "Referenced file").
- Invoked skill bodies come back within per-skill and total caps. Large ones are truncated from the end and the oldest are dropped, so put key instructions at the top of SKILL.md.
- Background commands and subagents keep running.
- Context added earlier by hooks is summarized. SessionStart hooks matching the compact source run again.
- A rule that must survive compaction should lose its `paths:` or move into the root CLAUDE.md.

### When context fills up
Auto-compaction keeps long sessions going. You can act first:
- `/compact <focus>` to steer what the summary keeps.
- `/rewind` → "Summarize from here / up to here" for a partial summary.
- `/autocompact <tokens>` (e.g. `500k`) to change when auto-compaction kicks in.
- `/clear` between unrelated tasks.
- Delegate big reads to subagents.

You can also switch to a 1M-token model (the page lists Fable models, Sonnet 5+, Haiku 5.5, Opus 4.6+, Sonnet 4.6; select a `[1m]` variant). Idle sessions can also be compacted (see the linked page).

### Check your own session
The simulation's numbers are representative only. `/context` gives a live breakdown with tips and shows which memory files loaded. `/memory` edits them. `/context all` lists files per item (in a mode the captured text leaves unnamed).

> ⚠️ **Source notes:** several link labels are blank (e.g. "as you approach the ," "In , run /context all"), so the mode needed for `/context all` and the name of the compaction-limit page can't be confirmed from the text. The model list mixes naming generations (Fable, Sonnet 5, Opus 4.6) and is availability-dependent, so check it against the model config page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Context window | All tokens Claude can see in the session | Claude's backpack |
| 2 | Hidden context | Loaded content not shown in the terminal | Stuff in the backpack's secret pocket |
| 3 | Startup load | What loads before your first prompt | Packing the bag before school |
| 4 | CLAUDE.md load | Project instructions loaded at start | The fridge note goes in first |
| 5 | Auto memory load | Claude's saved learnings at start | Yesterday's diary |
| 6 | MCP tool names | Names only; schemas on demand | A menu, not the recipes |
| 7 | Skill descriptions | Short blurbs loaded at start | Book titles, not whole books |
| 8 | `--append-system-prompt` | CLI flag adding system text | An extra note taped to the bag |
| 9 | File read cost | Each read adds its content to context | Every book you open adds weight |
| 10 | Path-scoped rule | Rule that loads when matching files are touched | Kitchen rules appear in the kitchen |
| 11 | PostToolUse hook | Fires after edits, may add output | A bell after each step |
| 12 | Subagent isolation | Research happens in a separate window | A friend reads the books for you |
| 13 | Metadata trailer | Small info returned with a subagent summary | The receipt with the answer |
| 14 | Compaction | Replacing history with a structured summary | Turning notes into a cheat sheet |
| 15 | `/compact` | Manual compaction, optionally focused | "Summarize, and keep this part" |
| 16 | Reloaded from disk | Content re-read after compaction | Re-packing the must-have items |
| 17 | On-demand reload | Rules/nested CLAUDE.md come back when triggered | Fetched only when you enter that room |
| 18 | Referenced file | Only a path survives, not content | A sticky note saying "book is on shelf 3" |
| 19 | Five recent files | Max files restored after compaction | The top 5 books stay nearby |
| 20 | Skill body caps | Per-skill and total limits after compaction | Only so many pages fit |
| 21 | Top-first truncation | Keeps the start of SKILL.md | The first pages survive |
| 22 | Background tasks | Keep running through compaction | Laundry keeps going while you nap |
| 23 | SessionStart (compact) hook | Re-runs on compaction and re-adds output | A morning routine after every nap |
| 24 | Auto-compaction | Automatic pass near the limit | The bag zips itself when full |
| 25 | `/rewind` summarize | Summarize part of history | Squish only half the notebook |
| 26 | `/autocompact` | Set the token threshold for auto-compaction | Choose when the bag zips |
| 27 | `/clear` | Start fresh between tasks | Empty the backpack |
| 28 | 1M context model | Larger window via a `[1m]` variant | A bigger backpack |
| 29 | `/context` | Live usage breakdown | Weighing the backpack |
| 30 | `/memory` | Open and edit memory files | Editing the diary |

## Frameworks and mental models

**1. Session timeline**
```
Startup (CLAUDE.md, memory, MCP names, skill blurbs)
  → Work (file reads, rules, hooks)
    → Delegate (subagent → summary only)
      → Compact (summary + reloads)
```

**2. Compaction survival map**

| Fate | Items |
|---|---|
| Unchanged | System prompt, output style, background tasks |
| Reloaded | Root CLAUDE.md, unscoped rules, auto memory, plan, skill descriptions, git status |
| On demand | Path rules, nested CLAUDE.md |
| Partially restored | ≤5 recent files, capped skill bodies |
| Summarized | Hook-added context, conversation |
| Re-run | SessionStart hooks (compact) |

**3. Make it survive**: needs to persist → put it in the root CLAUDE.md or remove `paths:` · skill must keep its key steps → put them at the top of SKILL.md.

**4. Pressure-relief toolbox**

| Situation | Tool |
|---|---|
| Starting a big new task | `/compact focus …` |
| Only old part is noise | `/rewind` → summarize |
| Compacting too early/late | `/autocompact <n>` |
| Switching topics | `/clear` |
| Heavy research | Subagent |
| Need more room | 1M model |

**5. Measure, don't guess**: `/context` → `/context all` → `/memory` to edit what loaded.

## Short quotes
1. "holds everything Claude knows about your session" — *Intro*
2. "Truncation keeps the start of the file" — *What survives compaction*
3. "Old conversation crowds out the files you need next" — *When your context fills up*

## Q&A
1. **What loads before you type?** CLAUDE.md/AGENTS.md, auto memory, MCP tool names, skill descriptions, plus any output style or appended prompt.
2. **Why do file reads matter?** Each one adds its content to context.
3. **When do path-scoped rules load?** When Claude reads, writes or edits a matching file.
4. **How does a subagent save context?** Its reads stay in its own window. Only a summary and trailer return.
5. **What does `/compact` do?** It replaces the conversation with a structured summary.
6. **Which CLAUDE.md reloads after compaction?** The project-root one. Nested ones reload on demand.
7. **How many files are restored?** Up to five of the most recently modified.
8. **What does "Referenced file" mean?** Only the path survived. Claude can re-read it.
9. **How do you make a rule survive compaction?** Remove `paths:` or move it to the root CLAUDE.md.
10. **What happens to big skill bodies?** They're truncated to a cap, keeping the beginning. The oldest are dropped past the total budget.
11. **Do background tasks stop at compaction?** No. Claude is reminded they're still running.
12. **How do you compact only part of history?** `/rewind`, pick a message, choose a summarize option.
13. **How do you change the auto-compact threshold?** `/autocompact 500k` (or another value).
14. **When should you use `/clear`?** When switching to unrelated work.
15. **How do you see real usage?** `/context`. The page's numbers are only representative.

## Flashcards

| Front | Back |
|---|---|
| Live usage | `/context` |
| Per-file breakdown | `/context all` |
| Edit memory files | `/memory` |
| Focused compaction | `/compact focus on …` |
| Partial summary | `/rewind` → Summarize from/up to here |
| Threshold | `/autocompact <tokens>` |
| Fresh start | `/clear` |
| Files restored post-compact | Up to 5 |
| Path-only file label | Referenced file |
| Skill descriptions rebuilt since | v2.1.304 |
| Keep a rule through compaction | Drop `paths:` / root CLAUDE.md |
| SKILL.md priority | Most important at top |
| Hook re-run on compact | SessionStart (compact source) |
| Big reads go to | Subagent |
| Bigger window | `[1m]` model variant |
| MCP at startup | Names only |
| Extra system text flag | `--append-system-prompt` |
| Post-edit hook | PostToolUse |
