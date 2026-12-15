# Create custom subagents — Study Notes

> **Source:** [Create custom subagents – Claude Code Docs](https://code.claude.com/docs/en/sub-agents)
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

### What subagents are
Specialized helpers that run a side task in their own context window, with their own system prompt, tool set and permissions, and return only a summary. Their requests count toward the same usage limits as your main chat. Benefits: save context, enforce tool limits, reuse configs, specialize behavior, and save money by routing to cheaper models like Haiku. Claude picks a subagent based on its **description**, so keep descriptions short — if non-built-in descriptions add up to more than 15,000 tokens you get a warning. Put detail in the system prompt (only loaded when the subagent runs).

Subagents live inside one session. For many parallel sessions see agent view; for coordinated sessions see agent teams.

### Built-in subagents
- **Explore** — fast, read-only codebase search (Bash and MCP allowed; no Edit/Write/NotebookEdit). Claude picks a thoroughness level: quick, medium or very thorough.
- **Plan** — read-only research for designing plans; inherits the parent model.
- **general-purpose** — every tool, for multi-step tasks that both explore and change code.
- Others: `claude` (catch-all; default for dispatched background sessions), `statusline-setup` (Sonnet, for `/statusline`), `claude-code-guide` (Haiku, Claude Code questions), `web-fetch` (Haiku, reads web pages).
- Explore and Plan skip CLAUDE.md and the git status snapshot to stay cheap.
- Disable: deny rule `Agent(Name)`; deny `Agent` entirely; `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`; in SDK/non-interactive mode `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`.

> ⚠️ **Source inconsistency:** the fetched page says Explore runs on the Opus model (subscription/Console/gateway) but "stays on Fable" on cloud providers, and a garbled fragment mentions defining your own Explore with `model: haiku`. Several sentences in the fetched text are cut off mid-way (missing links/terms), so some details here are inferred. Check the live page.

### Quickstart
Subagents are Markdown files with YAML frontmatter. Easiest path: ask Claude to write one (e.g. a read-only `code-improver` on Sonnet in `~/.claude/agents/`). Then ask Claude to use it; the transcript shows a row like `code-improver(...)`. In current versions `/agents` just reminds you to edit the folders; v2.1.197 and earlier had an interactive wizard.

### Scope and priority
Managed settings (1) > `--agents` CLI JSON (2) > project `.claude/agents/` (3) > user `~/.claude/agents/` (4) > plugin `agents/` (5). Project folders are found by walking up to the repo root (closest wins). Folders are scanned recursively but identity comes only from `name` (except plugins, where subfolders become part of the scoped name, e.g. `my-plugin:review:security`). `/doctor` flags duplicate names. `--agents` also accepts a JSON file path in `-p` mode (v2.1.281+). Plugin subagents ignore `hooks`, `mcpServers` and `permissionMode` for security.

### Writing files
Files are hot-reloaded within seconds (not in `--add-dir` folders or with `--disable-slash-commands`). The body becomes the system prompt — subagents don't get Claude Code's own system prompt. `--append-subagent-system-prompt(-file)` adds text to every subagent. `isolation: worktree` gives a private repo copy, with checks blocking commands that touch the main checkout.

### Frontmatter reference (key fields)
Required: `name` (≤256 chars, no `:`) and `description`. Optional: `tools`, `disallowedTools`, `model`, `permissionMode`, `maxTurns`, `autoCompactWindow` (≥100000), `skills`, `mcpServers`, `hooks`, `memory`, `background`, `omitClaudeMd`, `effort`, `isolation`, `color`, `initialPrompt`, `experimental.cacheTtl` (5m/1h). Unknown fields are silently ignored — use `claude --debug`. Files with no name, bad YAML, or no description are skipped; `claude plugin validate` checks a folder.

### Choosing a model and effort
Order: per-invocation parameter → `model` field → `CLAUDE_CODE_SUBAGENT_MODEL` → parent's model. Force one model on all with `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`. Nested subagents default to their parent subagent's model. Family aliases follow the parent's version when same family. Allowlists substitute a permitted model. Thinking is inherited (no per-subagent setting). Effort: `effort` field / per-call parameter, but `CLAUDE_CODE_EFFORT_LEVEL` beats both; `CLAUDE_CODE_SUBAGENT_EFFORT` is a fallback.

### Controlling capabilities
Tools are inherited then filtered: some are always removed (e.g. AskUserQuestion, EnterPlanMode, Workflow); background subagents lose most built-ins but keep MCP tools. `disallowedTools` applies first, then `tools`. `mcp__server__*` patterns cover whole servers (watch double underscores in names). `Agent(worker, researcher)` restricts which types a `--agent` main thread can spawn (Task was renamed Agent in v2.1.63). Inline `mcpServers` are scoped to the subagent and need folder trust (v2.1.238+). `permissionMode` values: default, acceptEdits, auto, dontAsk, bypassPermissions (only if parent too), plan. `skills` preloads up to 32 skills. `memory` (user/project/local) gives a persistent directory and auto-loads part of `MEMORY.md`; `project` is the recommended default. `PreToolUse` hooks give conditional rules (e.g. block SQL writes, exit code 2).

### Hooks
Frontmatter hooks run only while the subagent is active (project-level ones need folder trust). `Stop` becomes `SubagentStop`. In settings, `SubagentStart`/`SubagentStop` match by agent name.

### Working with subagents
- Delegation is automatic from descriptions; "use proactively" encourages it.
- Explicit: natural language → `@"name (agent)"` → whole session via `claude --agent name` or `"agent"` setting (CLI wins).
- Custom subagents spawned from main start in the **background** by default; set `CLAUDE_CODE_FORK_SUBAGENT=0` to let Claude wait. Permission prompts surface in main; Esc denies one call.
- Finished rows clear from the panel; `/tasks` keeps them briefly.
- API errors return partial output (foreground) or a failure message (background); fallback models show a ⚠ line.
- Output scanning neutralizes text that imitates system tags and flags permission-related mentions — it doesn't delete anything.

### Patterns and limits
Isolate noisy work, parallel research, chaining. Use main chat for iterative or latency-sensitive work. Nesting up to 3 layers (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`). At least 20 concurrent subagents by default (variable name not shown in fetched text).

### Context, resuming, compaction
Fresh context: own prompt, task message, CLAUDE.md (unless Explore/Plan/web-fetch or `omitClaudeMd`), git status, preloaded skills, sibling roster. Output style doesn't carry over. Resume via agent ID or name (SendMessage); transcripts persist separately and are cleaned after `cleanupPeriodDays` (30). Subagents auto-compact; `autoCompactWindow` can make one compact earlier.

### Forks
`/subtask <task>` starts a fork: full conversation, same prompt/tools/model, shared prompt cache; only the final result comes back. Panel keys: ↑/↓, Enter, x, Esc. Forks can't spawn forks. Stop with `Agent(fork)` deny or fork mode off.

### Examples
Code reviewer (read + Bash), debugger (adds Edit), data scientist (Sonnet), read-only DB validator with a hook.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Subagent | Specialized helper with its own context returning a summary | A friend who does homework in another room and tells you the answer |
| 2 | description | Field Claude uses to decide when to delegate | The helper's name tag saying what they're good at |
| 3 | System prompt (body) | Markdown after frontmatter; the subagent's instructions | The helper's job card |
| 4 | Explore | Built-in read-only search agent | The kid who finds things but doesn't touch them |
| 5 | Plan | Built-in read-only planning agent | The kid who draws the map |
| 6 | general-purpose | Built-in agent with every tool | The kid who can do everything |
| 7 | Scope priority | Managed > CLI > project > user > plugin | Teacher's rules beat house rules |
| 8 | `--agents` | Session-only JSON subagent definitions | Helpers hired for one day |
| 9 | Plugin-scoped name | `plugin:sub:name` identifiers | Last name showing which family the helper is from |
| 10 | Hot reload | Edits picked up within seconds | Changing the job card while they work |
| 11 | `tools` / `disallowedTools` | Allowlist / denylist of tools | Which toys they may / may not use |
| 12 | `model` | Model alias, full ID or inherit | Which brain the helper uses |
| 13 | Model order | Invocation → field → env var → parent | Who gets to choose the brain first |
| 14 | `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | Forces one model on all subagents | Everyone wears the same uniform |
| 15 | `effort` | Reasoning effort level for the subagent | How hard the helper thinks |
| 16 | `permissionMode` | Permission mode the subagent runs in | How often the helper asks "may I?" |
| 17 | `skills` | Preloads full skill content | Giving the helper a manual before starting |
| 18 | `memory` | Persistent per-agent memory directory | The helper's diary they keep between visits |
| 19 | `MEMORY.md` | Index file partly loaded into the prompt | The diary's first page |
| 20 | `mcpServers` | Subagent-scoped MCP servers | Special tools only this helper borrows |
| 21 | `isolation: worktree` | Runs in a temporary git checkout | A sandbox copy to play in |
| 22 | `maxTurns` | Turn cap; output marked partial | "You can take 10 steps, then stop" |
| 23 | `omitClaudeMd` | Skip user/project CLAUDE.md | Not reading the fridge notes |
| 24 | PreToolUse hook | Script that can block a tool call | A guard checking each move |
| 25 | SubagentStart/Stop | Settings hook events for subagents | A bell when a helper arrives or leaves |
| 26 | `@"name (agent)"` | Explicit one-task invocation | Calling a helper by name |
| 27 | `claude --agent` | Run the whole session as a subagent | The helper becomes the boss for the day |
| 28 | Background subagent | Runs concurrently; prompts surface in main | Helper working while you keep playing |
| 29 | Fork mode | Lets Claude start forks; default on | Claude can clone its brain on its own |
| 30 | Fork (`/subtask`) | Subagent inheriting full conversation | A twin who remembers everything |
| 31 | Spawn depth | Up to 3 nested layers by default | Helpers hiring helpers, three levels |
| 32 | Concurrent limit | ≥20 running subagents per session | Only so many helpers in the room |
| 33 | Resume | Continue a subagent with full history by ID/name | Picking up the story where you left off |
| 34 | Output scanning | Neutralizes instruction-like text in reports | Checking notes for fake teacher signatures |
| 35 | Auto-compaction | Summarizing context as it fills | Squishing notes to fit the page |

## Frameworks and mental models

**1. Scope priority ladder**
```
1 Managed settings  (org)        ← wins
2 --agents JSON     (session)
3 .claude/agents/   (project)
4 ~/.claude/agents/ (user)
5 plugin agents/    (plugin)     ← loses
```

**2. Model resolution order**

| Step | Source |
|---|---|
| 1 | Per-invocation `model` parameter (alias only) |
| 2 | `model` field (incl. `inherit`) |
| 3 | `CLAUDE_CODE_SUBAGENT_MODEL` |
| 4 | Parent's model |

**3. Tool filtering pipeline**
```
Parent tools → always-removed list → background filter → disallowedTools → tools allowlist → final pool
```

**4. How to invoke (escalating)**

| Strength | Method |
|---|---|
| Suggestion | Name it in natural language |
| One task | `@"name (agent)"` |
| Whole session | `claude --agent name` / `"agent"` setting |

**5. Subagent vs main conversation**

| Use main when… | Use subagent when… |
|---|---|
| Lots of back-and-forth | Output is verbose |
| Phases share context | Need tool restrictions |
| Quick targeted change | Work is self-contained |
| Latency matters | A summary is enough |

**6. Fork vs non-fork**

| | Fork | Non-fork |
|---|---|---|
| Context | Full history | Fresh + task prompt |
| Prompt/tools | Parent's | Definition file |
| Model | Parent's | Model order |
| Cache | Shared | Separate |

**7. Memory scopes:** `user` → `~/.claude/agent-memory/<name>/` · `project` → `.claude/agent-memory/<name>/` (recommended) · `local` → `.claude/agent-memory-local/<name>/`.

## Short quotes
1. "Subagents work within a single session." — *intro*
2. "Claude uses each subagent's description to decide when to delegate tasks." — *intro*
3. "Each subagent starts with a fresh, isolated context window." — *Manage subagent context*
4. "A fork can't spawn further forks." — *How forks differ*
5. "There is no per-subagent thinking setting." — *Extended thinking in subagents*

## Q&A
1. **Why use a subagent?** To keep noisy side work out of the main context and return only a summary.
2. **Which two frontmatter fields are required?** `name` and `description`.
3. **What happens to an unknown field?** Silently ignored; find it with `claude --debug`.
4. **What's the scope priority?** Managed > `--agents` > project > user > plugin.
5. **Which fields do plugin subagents ignore?** `hooks`, `mcpServers`, `permissionMode`.
6. **Do you need to restart after editing a file?** Usually no — except `--add-dir` folders or `--disable-slash-commands`.
7. **How is a subagent's model chosen?** Invocation param → `model` field → `CLAUDE_CODE_SUBAGENT_MODEL` → parent.
8. **How do you force one model on all subagents?** Set the model variable plus `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`.
9. **`tools` vs `disallowedTools` order?** Denylist first, then allowlist; a tool in both is removed.
10. **Does `disallowedTools: Bash(git push *)` only block pushes?** No, it removes all of Bash; use a permission rule instead.
11. **How do you disable Explore?** Deny `Agent(Explore)` or set `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`.
12. **What does `memory: project` do?** Gives a shareable persistent folder and loads up to 200 lines/25KB of `MEMORY.md`.
13. **How do you make a subagent read-only for SQL?** `PreToolUse` hook script that exits 2 on write keywords, plus a read-only DB user.
14. **Do custom subagents run in the foreground by default?** No, background; set `CLAUDE_CODE_FORK_SUBAGENT=0` to let Claude wait.
15. **How deep can subagents nest?** Three layers by default; change with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`.
16. **What doesn't a non-fork subagent see?** Conversation history, invoked skills, files read, output style.
17. **How do you continue a subagent's work?** Ask Claude to resume it; it keeps full history via its agent ID.
18. **What's a fork?** A subagent with the whole conversation; start with `/subtask`.
19. **What does output scanning do?** Escapes fake system tags and flags permission mentions; it never removes text.
20. **How long are subagent transcripts kept?** Per `cleanupPeriodDays`, 30 days by default.

## Flashcards

| Front | Back |
|---|---|
| Project subagent folder | `.claude/agents/` |
| User subagent folder | `~/.claude/agents/` |
| Session-only subagents | `--agents '{...}'` |
| Description token warning | >15,000 tokens combined |
| Explore tools | Read-only + Bash + MCP |
| Disable Explore & Plan | `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1` |
| Remove all built-ins (SDK) | `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1` |
| Name rules | ≤256 chars, no `:`, unique |
| Old name for Agent tool | Task (renamed v2.1.63) |
| Restrict spawnable types | `tools: Agent(worker, researcher)` |
| Whole-server MCP tools | `mcp__github__*` |
| Isolated repo copy | `isolation: worktree` |
| Preload skills cap | 32 names |
| Memory scopes | user / project / local |
| Stop hook in subagent becomes | `SubagentStop` |
| Explicit mention | `@"code-reviewer (agent)"` |
| Run session as agent | `claude --agent code-reviewer` |
| Let Claude wait | `CLAUDE_CODE_FORK_SUBAGENT=0` |
| Background while waiting | Ctrl+B |
| Nesting depth var | `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` |
| Default concurrent limit | At least 20 |
| Start a fork | `/subtask <task>` |
| Block forks only | `"Agent(fork)"` in `permissions.deny` |
| Cache lifetime option | `experimental.cacheTtl: 5m / 1h` |
| Validate agents folder | `claude plugin validate` |
