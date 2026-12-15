# Run agents in parallel — Study Notes

> **Source:** [Run agents in parallel – Claude Code Docs](https://code.claude.com/docs/en/agents)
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

### The five approaches
The page compares five ways Claude Code can work on several tasks at once. They differ in how hands-on you are and whether work runs locally or in the cloud:
- **Subagents** — helpers inside one session that do a side task in their own context and hand back a summary. Good when a side task would bury the main chat in logs or search output.
- **Agent view** — one screen (`claude agents`) to launch and watch background sessions. Research preview.
- **Agent teams** — a lead coordinating several sessions with a shared task list and direct messaging. Experimental, off by default.
- **Projects** — one long-running conversation (claude.ai/code or desktop) where Claude spawns parallel "threads" in the cloud (or locally via Remote Control). Public beta on Pro, Max, Ultra, Team and Enterprise.
- **Dynamic workflows** — a script drives many subagents and cross-checks their results; for audits, big migrations or multi-angle research.

All workers are Claude sessions; other tools are brought in as tools Claude can call.

> ⚠️ **Source inconsistency:** the intro sentence says "five ways ... :" but the list after the colon is empty in the fetched text (likely a rendering glitch). The five are named in the table.

### Supporting tools (not agent styles themselves)
- **Worktrees** — separate git checkout per session so parallel edits don't collide. Agent-view sessions move into their own worktree before editing; subagents can get one too.
- **Cross-session messaging** — Claude can list and message your other sessions (local, other machine, cloud).
- **`/batch`** — a skill that splits one big change into 5–30 worktree-isolated subagents.

### Things that look similar but aren't
- **Background bash command** — one shell command that doesn't block; no agent.
- **Forked subagent** — a subagent that inherits your full conversation. Start with `/subtask`; `/fork` copies the whole session into a new background session. With agent view off, `/fork` is the forked-subagent command and `/subtask` is unavailable.
- **Cloud scheduled task** — runs on a schedule in the cloud, not parallel work.

Parallel work multiplies token usage — see the Costs page.

### Choose an approach
Three questions: who coordinates (Claude in one chat, you, a lead Claude, or a script)? Do workers need to talk? Do they touch the same files? Agent teams do **not** use worktrees, so split file ownership by teammate.

### Check on running work
`claude agents` (agent view), `@` + first letter of a named background subagent, `/tasks` (everything in the background of this session, including finished subagents), `/workflows` (workflow runs and phases). Custom subagents live in `.claude/agents/` or `~/.claude/agents/`.

### Learn more
Links to guides on subagents, agent view, agent teams, dynamic workflows and worktrees.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Parallel work | Running several tasks at the same time | Many helpers doing chores at once |
| 2 | Subagent | Delegated worker with its own context that returns a summary | A friend who reads the big book and tells you the ending |
| 3 | Own context | A separate working memory for the worker | Their own notepad, not yours |
| 4 | Agent view | Dashboard for background sessions via `claude agents` | A wall of TV screens showing every helper |
| 5 | Research preview | Early feature that may change | A toy still being tested |
| 6 | Agent team | Lead plus teammates sharing tasks and messages | A class project with a group leader |
| 7 | Lead | The session that plans and assigns team work | The team captain |
| 8 | Shared task list | Common list of team to-dos | The chore chart on the wall |
| 9 | Experimental / off by default | Must be enabled to use | A secret door you have to unlock |
| 10 | Projects | Ongoing conversation spawning cloud threads | A big school project that keeps going all term |
| 11 | Thread | A parallel session inside a project | One kid working on one part of the project |
| 12 | Remote Control | Run threads on your own computer on request | Letting the helper use your home desk |
| 13 | Dynamic workflow | Script orchestrating many subagents with cross-checks | A recipe that tells lots of cooks what to do |
| 14 | Cross-checking | Verifying findings against each other | Two kids checking each other's math |
| 15 | Worktree | Separate git checkout per session | Each kid gets their own copy of the coloring book |
| 16 | Cross-session messaging | Sessions sending each other notes | Passing notes between classrooms |
| 17 | `/batch` | Skill splitting a big change into 5–30 isolated subagents | Cutting a giant pizza into slices for everyone |
| 18 | Background bash command | Non-blocking shell command, no agent | Starting the washing machine and walking away |
| 19 | Forked subagent | Subagent that inherits full conversation | A helper who heard everything you said so far |
| 20 | `/subtask` | Starts a forked subagent (agent view on) | "You, help with this, you know the story" |
| 21 | `/fork` | Copies session into a new background session | Photocopying your whole notebook for a twin |
| 22 | Cloud scheduled task | Session run on a timer in the cloud | An alarm that wakes a helper far away |
| 23 | Token usage | Model usage that grows with parallelism | More helpers eat more snacks |
| 24 | `/tasks` | Lists background items; attach or stop | Roll call for helpers |
| 25 | `/workflows` | Lists workflow runs, phases, agent counts | Progress chart for the recipe |
| 26 | `@` mention status | Check a named background subagent | Calling a helper by name |
| 27 | `.claude/agents/` | Where custom subagent files live | The drawer of helper name tags |
| 28 | File partitioning | Giving each teammate different files | Each kid colors a different page |

## Frameworks and mental models

**1. Who coordinates?**

| Coordinator | Approach |
|---|---|
| Claude, inside one chat | Subagents |
| You, checking back later | Agent view |
| A lead Claude | Agent teams |
| A script | Dynamic workflows |
| Claude, over days/weeks in cloud | Projects |

**2. Who talks to whom**
```
Subagent ──result──> parent conversation
Agent-view session ──result──> you
Teammate <──messages──> teammate (+ shared task list)
Your own sessions <──cross-session messaging──> each other
```

**3. Same files? decision**
```
Touching same files?
  ├─ subagents / your sessions ──> give each a worktree
  └─ agent team ──> no worktrees → split file ownership
```

**4. Status command cheat table**

| Running thing | Check with |
|---|---|
| Background sessions | `claude agents` |
| Named background subagent | `@` + first letter |
| Anything in this session | `/tasks` |
| Workflows | `/workflows` |

**5. Lookalikes that aren't agent styles:** background bash · forked subagent · cloud scheduled task.

## Short quotes
1. "In every approach the workers are Claude sessions." — *intro*
2. "Running several sessions or subagents at once multiplies token usage." — *intro*
3. "Agent teams don't isolate teammates in worktrees" — *Choose an approach*

## Q&A
1. **What are the five approaches?** Subagents, agent view, agent teams, projects, dynamic workflows.
2. **When are subagents best?** When a side task would flood the main chat with output you won't reuse.
3. **How do you open agent view?** `claude agents`.
4. **What's the status of agent teams?** Experimental and disabled by default.
5. **Where do project threads run?** In the cloud, or locally through Remote Control on request.
6. **Which plans have projects?** Pro, Max, Ultra, Team and Enterprise (public beta).
7. **What do dynamic workflows add?** A script holds the plan and results get cross-checked.
8. **What does a worktree solve?** Parallel sessions editing the same files.
9. **What does `/batch` do?** Splits a large change into 5–30 worktree-isolated subagents.
10. **Is a background bash command an agent?** No, it's just a non-blocking shell command.
11. **`/subtask` vs `/fork`?** `/subtask` starts a forked subagent; `/fork` copies the session into a new background session (unless agent view is off).
12. **How do agent teams avoid file conflicts?** By giving each teammate different files.
13. **Where do agent-view sessions report?** Only to you.
14. **What lists finished subagents too?** `/tasks`.
15. **Where are custom subagents stored?** `.claude/agents/` or `~/.claude/agents/`.
16. **What's the cost catch?** Token usage multiplies with parallel work.

## Flashcards

| Front | Back |
|---|---|
| Open agent view | `claude agents` |
| Subagent returns… | A summary to its parent |
| Agent teams default | Disabled (experimental) |
| Projects run where? | Cloud, or local via Remote Control |
| Dynamic workflows are driven by… | A script |
| Isolate file edits | Worktrees |
| `/batch` size | 5–30 subagents |
| Forked subagent command | `/subtask` |
| Copy session to background | `/fork` |
| Agent view off → fork command | `/fork` |
| List background items | `/tasks` |
| List workflow runs | `/workflows` |
| Check named subagent | `@` + first letter |
| Custom subagent folders | `.claude/agents/`, `~/.claude/agents/` |
| Teammates communicate via | Direct messages + shared task list |
| Agent teams + worktrees? | No — partition files |
| Sessions talking to each other | Cross-session messaging |
| Parallelism cost | Multiplies tokens |
