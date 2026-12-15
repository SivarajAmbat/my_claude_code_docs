# How Claude Code Works — Study Notes

> **Source:** [How Claude Code works – Claude Code Docs](https://code.claude.com/docs/en/how-claude-code-works)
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

### Big picture
Claude Code is an agentic assistant that runs in the terminal. It's built for coding, but it can do anything you'd do on a command line: docs, builds, searching, research.

### The agentic loop
Three phases that blend together: **gather context → take action → verify results**. How much of each depends on the task. A question may only need gathering. A bug fix loops through all three, sometimes many times. Claude chains many steps and corrects course as it goes, and you can interrupt at any time. Two parts drive it: **models** reason and **tools** act. Claude Code itself is the *agentic harness*: the layer that supplies tools and manages what the model sees.

### Models and tools
"Claude decides" means the model decides. Without tools, Claude can only write text. Tools let it act, and each result feeds the next decision. There are five built-in tool categories: file operations, search, execution, web, and code intelligence (code intelligence needs plugins). There are also orchestration tools such as subagents and asking you questions. Example: for "fix failing tests", Claude runs the tests, reads the errors, searches, reads source, edits, and re-runs. Skills, MCP, hooks and subagents extend this base.

### What Claude can access
Your project files (and others, if your permission mode allows), your terminal, git state, CLAUDE.md (or AGENTS.md), auto memory (the first 200 lines or 25KB of MEMORY.md, whichever comes first, loads at start), and configured extensions. Because it sees the whole project, it can make coordinated edits across many files. Inline assistants only see the current file.

### Environments vs interfaces
An *environment* is where code runs. An *interface* is where you type. There are three environments: **Local** (your machine, the default), **Cloud** (Anthropic VMs or self-hosted ones; good for offloading work and repos you don't have locally), and **Remote Control** (runs locally but is driven from a browser).

### Sessions
Sessions are saved locally as plaintext JSONL under `~/.claude/projects/`, and edited files are snapshotted. Each new session starts with a fresh context. Use auto memory and CLAUDE.md to carry knowledge forward. Sessions are tied to directories. Switching branches changes which files Claude sees, but not the conversation. Use worktrees for parallel sessions. `--continue`/`--resume` keep the same session ID and append to it. `--fork-session` (or `/branch`) copies the history into a new ID.

### Context window
The context holds the conversation, files, command output, CLAUDE.md, skills and system instructions. When it fills, Claude auto-compacts, and early detailed instructions can be lost. So put lasting rules in CLAUDE.md, add a "Compact Instructions" section, or run `/compact <focus>`. If one huge output refills context right after each compaction, Claude stops retrying after a few attempts and shows an error. MCP tool definitions are deferred (tool search), so only names cost context. Claude Code also injects its own context: CLAUDE.md, output style, "file changed on disk" notes, and commit/PR attribution lines (you can configure these through settings).

### Skills and subagents for context
Only skill descriptions load at start. The full body loads when used. `disable-model-invocation: true` hides a manual-only skill's description. Subagents have their own context (forks start with a copy of the conversation) and return only a summary.

### Safety: checkpoints and permissions
**Checkpoints:** file snapshots, separate from git. Press `Esc` twice to rewind. They survive resume. They can't undo remote effects such as databases, APIs or deploys. **Permission modes** (`Shift+Tab`): Auto (a classifier blocks risky actions; the default starting mode from v2.1.283, earlier only on some plans), Manual, Accept edits, Plan. Allow trusted commands in `.claude/settings.json`. Scopes run from organization down to personal.

### Working effectively
Ask Claude about itself. `/init` drafts a CLAUDE.md, and `/doctor` diagnoses and fixes setup. Iterate rather than restart. `Esc` stops Claude now. Typing and pressing Enter queues a correction that Claude reads after its current tool calls. Delegate the goal and context, not step-by-step orders.

> ⚠️ **Source note:** several flag pairs appear run together in the captured text (e.g. "claude --continueclaude --resume", "npm testgit status"), and some link labels are blank. The Auto-mode description is version- and plan-dependent, so check against your installed version.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agentic loop | Repeating gather → act → verify cycle | Look, do, check, repeat |
| 2 | Gather context | Reading and searching to understand the task | Looking around before building |
| 3 | Take action | Editing files or running commands | Actually building |
| 4 | Verify results | Running tests/checks to confirm | Testing if the tower stands |
| 5 | Agentic harness | Claude Code's layer giving the model tools and context | The robot suit around the brain |
| 6 | Model | The Claude LLM that reasons and decides | The brain |
| 7 | Tools | Capabilities that let the model act | The hands |
| 8 | File operations | Read, edit, create, rename files | Writing in notebooks |
| 9 | Search tools | Glob/regex search across the codebase | A magnifying glass |
| 10 | Execution tools | Shell commands, servers, tests, git | Pressing buttons on machines |
| 11 | Web tools | Web search and page fetching | Asking the library |
| 12 | Code intelligence | Type errors, definitions, references via plugins | X-ray glasses for code |
| 13 | Orchestration tools | Subagents, asking questions, etc. | Calling friends to help |
| 14 | AGENTS.md | Cross-agent instruction file that can stand in for CLAUDE.md | A note any helper can read |
| 15 | Auto memory | Learnings Claude saves itself; MEMORY.md head loads at start | Claude's own diary |
| 16 | Execution environment | Machine where code actually runs | Where the work happens |
| 17 | Interface | Where you prompt and watch | Where you talk |
| 18 | Remote Control | Local execution, browser UI | Remote for your home TV |
| 19 | Cloud environment | Anthropic or self-hosted VMs | Claude working at the office |
| 20 | Session transcript | JSONL log under `~/.claude/projects/` | A tape recording of the chat |
| 21 | Fresh context per session | New sessions don't inherit chat history | Every day starts with a clean board |
| 22 | Worktrees | Separate directories per branch for parallel sessions | Separate desks for separate projects |
| 23 | Resume | Reopen the same session ID and append | Continue the same book |
| 24 | Fork | Copy history into a new session ID | Photocopy the book and write in the copy |
| 25 | Compaction | Summarizing history when context fills | Squishing notes to fit the page |
| 26 | Compact Instructions | CLAUDE.md section guiding what compaction keeps | "Don't throw away these notes" |
| 27 | `/context` | Shows what's using context | A backpack weight check |
| 28 | Deferred MCP tools | Only names load until a tool is used | Menu names, not full recipes |
| 29 | Injected context | Output style, change notices, attribution Claude Code adds | Sticky notes Claude Code adds itself |
| 30 | Checkpoints | Local file snapshots for rewind | Save points in a video game |
| 31 | `Esc` `Esc` | Rewind to an earlier state | Go back to a save point |
| 32 | Permission modes | Auto / Manual / Accept edits / Plan | How much Claude can do without asking |
| 33 | Message queueing | Typing while Claude works to steer it | Whispering a hint mid-task |
| 34 | Delegate, don't dictate | Give goals and context, not steps | Tell the chef the dish, not each stir |

## Frameworks and mental models

**1. The loop**
```
  ┌─> Gather context ─> Take action ─> Verify ─┐
  └──────────────── (you can interrupt) ───────┘
```

**2. Task type vs loop depth**

| Task | Phases used |
|---|---|
| Question | Mostly gather |
| Bug fix | All three, repeated |
| Refactor | Heavy verification |

**3. Brain + hands + suit**: model = reasons · tools = act · harness (Claude Code) = provides tools and manages context.

**4. Environments**

| Env | Code runs | Best for |
|---|---|---|
| Local | Your machine | Default, full access |
| Cloud | Managed/self-hosted VMs | Offload, no local repo |
| Remote Control | Your machine | Web UI, local files |

**5. Resume vs fork**
```
resume/continue: same ID ──> append
fork-session/branch: new ID ──> original untouched
```

**6. Undo boundaries**

| Change | Undo with |
|---|---|
| Local file edits | Checkpoints (`Esc` ×2) |
| Remote effects (DB, deploy) | Can't undo, so prevent with permissions |

**7. Steering options:** `Esc` = stop now · type + Enter = queued correction · new prompt = iterate.

## Short quotes
1. "gather context, take action, and verify results" — *The agentic loop*
2. "Tools are what make Claude Code agentic." — *Tools*
3. "Sessions are independent." — *Work with sessions*
4. "Actions that affect remote systems (databases, APIs, deployments) can't be checkpointed." — *Undo changes with checkpoints*
5. "Delegate, don't dictate" — *Work effectively*

## Q&A
1. **What are the loop's three phases?** Gather context, take action, verify results.
2. **What's the agentic harness?** Claude Code's layer that gives the model tools and manages its context.
3. **Name the five tool categories.** File ops, search, execution, web, code intelligence.
4. **What does code intelligence need?** A code intelligence plugin for your language.
5. **How much auto memory loads at start?** The first 200 lines or 25KB of MEMORY.md, whichever comes first.
6. **Environment vs interface?** The environment is where code runs; the interface is where you interact.
7. **Where are transcripts stored?** As JSONL files under `~/.claude/projects/`.
8. **Does a new session remember the last one?** No. Use CLAUDE.md and auto memory for that.
9. **What happens to the conversation when you switch git branches?** It stays. Only the visible files change.
10. **Resume vs fork?** Resume appends to the same ID. Fork makes a new ID from a copy.
11. **How do you shape what compaction keeps?** A "Compact Instructions" section in CLAUDE.md, or `/compact <focus>`.
12. **Why don't MCP tools bloat context?** Their schemas load on demand; only names load up front.
13. **What can checkpoints not undo?** Remote side effects like databases, APIs and deployments.
14. **How do you rewind?** Press `Esc` twice, or ask Claude to undo.
15. **What does Accept edits allow?** File edits and common filesystem commands without asking.
16. **What does `/doctor` do?** Diagnoses (and can fix) install and config issues.
17. **Esc vs typing Enter while Claude works?** Esc stops it now. Enter queues a message it reads after the current tool calls.

## Flashcards

| Front | Back |
|---|---|
| Loop phases | Gather → act → verify |
| Reasons | Model |
| Acts | Tools |
| Harness | Claude Code layer around the model |
| Transcript format | Plaintext JSONL |
| Transcript path | `~/.claude/projects/` |
| Auto memory file | MEMORY.md |
| Parallel branch sessions | Git worktrees |
| New session ID from history | `--fork-session` / `/branch` |
| Check context use | `/context` |
| Focused compaction | `/compact focus on …` |
| Rewind | `Esc` twice |
| Cycle modes | `Shift+Tab` |
| Four modes | Auto, Manual, Accept edits, Plan |
| Auto default from | v2.1.283 |
| Allow trusted commands | `.claude/settings.json` |
| Starter CLAUDE.md | `/init` |
| Setup checkup | `/doctor` |
| Hide manual skill description | `disable-model-invocation: true` |
| Stop Claude now | `Esc` |
| Alternative to CLAUDE.md | AGENTS.md |
