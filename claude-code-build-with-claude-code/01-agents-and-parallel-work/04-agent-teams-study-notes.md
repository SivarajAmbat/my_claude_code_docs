# Orchestrate teams of Claude Code sessions — Study Notes

> **Source:** [Orchestrate teams of Claude Code sessions – Claude Code Docs](https://code.claude.com/docs/en/agent-teams)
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

### What agent teams are
Several Claude Code sessions working together: one **lead** plans, assigns and synthesizes; **teammates** each have their own context and can message each other (and you) directly. **Experimental and off by default** — enable with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Known rough edges: resuming, task coordination, shutdown. Check first whether subagents or cross-session messaging are enough.

### When to use them
Best for parallel exploration: research/review, new modules owned separately, debugging with competing hypotheses, cross-layer (frontend/backend/tests) changes. They cost many more tokens and add overhead; avoid for sequential work, same-file edits or heavily dependent tasks.

### Compared with subagents
Subagents report back to their caller and are cheaper; teammates are fully independent, talk to each other and self-coordinate via a shared task list. Use subagents when only the result matters; teams when workers must discuss and challenge each other.

### Enabling
Set the env var in shell or `settings.json` `env`. Side effect: while enabled, any subagent Claude **names** launches as a teammate, so teams can form unasked. Teammates only spawn in interactive sessions — not with `-p` or the Agent SDK.

### First team
Describe the task and roles in plain language (e.g. UX, architecture, devil's advocate). Claude may use subagents instead — ask explicitly for a team if so. The agent panel lists teammates: ↑/↓ select, Enter open transcript & message, Esc clear (or interrupt the viewed teammate). Idle rows hide after 30 s once everyone is idle; >3 idle teammates collapse into an "N idle agents" row.

### Controlling the team
- **Display modes:** in-process (any terminal) or split panes (tmux or iTerm2 with `it2` + Python API). Setting `teammateMode`: `auto`, `tmux`, `iterm2`; or `claude --teammate-mode auto` (hidden experimental flag).
- **Models:** spawn prompt → subagent definition's model → `CLAUDE_CODE_SUBAGENT_MODEL` (if not inherit) → lead's model. Force mode skips the first two. `teammateDefaultModel` was removed (v2.1.234). Allowlists substitute permitted models.
- **Plan first:** put the lead in plan mode, then spawn; the teammate plans and sends an approval request — auto-approved unless you changed its mode.
- **Talk directly:** select in panel (x stops, Ctrl+T toggles task list) or click its pane. Built-in commands go to the lead; `/model`/`/fast` don't run from a teammate view.
- **Tasks:** pending → in progress → completed; dependencies show as blocked. Lead assigns or teammates self-claim; file locking prevents double claims.
- **Shutdown:** ask the lead to shut a named teammate down; the teammate may approve or reject.
- **Quality-gate hooks:** `TeammateIdle`, `TaskCreated`, `TaskCompleted` — exit code 2 sends feedback and blocks.

### How it works
Components: lead, teammates, task list, mailbox. Mailboxes are JSON files at `~/.claude/teams/{team}/inboxes/{agent}.json` (validated; a send counts only if the write succeeds). Team name = `session-` + first 8 chars of session ID. Config at `~/.claude/teams/{team}/config.json` (auto-generated, removed on normal exit, don't edit); task list at `~/.claude/tasks/{team}/` (kept, governed by `cleanupPeriodDays`). No project-level team config file exists.
- **Subagent definitions as roles:** name an agent type when spawning. Tools apply (plus SendMessage/Task tools for in-process); model applies; `disallowedTools`, `effort`, `autoCompactWindow` only in-process; body is appended (in-process) or replaces the prompt (split-pane); `skills` never apply; `mcpServers` only split-pane. Project definitions need folder trust to re-apply when a teammate is revived.
- **Permissions:** teammates start in the lead's mode (incl. bypass); can't set per-teammate modes at spawn. In-process teammates follow the lead in acceptEdits/auto/bypass. Split-pane teammates don't get `--allowedTools` — use `--settings` with `permissions.allow`. Prompts surface in the lead.
- **Messages:** SendMessage can't approve permissions for you; auto mode's classifier treats relayed approvals as untrusted.
- **Context:** teammates load CLAUDE.md, MCP servers and skills plus the spawn prompt — not the lead's history. Idle notifications carry final answers to the lead. No broadcast: one message per recipient.
- **Tokens:** scale with active teammates; in-process teammate cache lasts 5 min by default (1 h costs more).

### Use cases
Parallel PR review by lens (security/performance/tests); competing-hypotheses debugging where teammates try to disprove each other to beat anchoring bias.

### Best practices
Give rich spawn prompts; start with 3–5 teammates; 5–6 well-sized tasks each; tell the lead to wait for teammates; begin with research/review; give each teammate its own files; monitor and steer.

### Troubleshooting & limits
Hidden ≠ stopped; check `which tmux`/`it2`; turn teams off with the env var `0` (higher-precedence or managed settings may override); pre-approve permissions; replace teammates that stop early; clean orphaned `claude-swarm` tmux sessions with `tmux -L claude-swarm-<pid> kill-session -t claude-swarm`. Limits: no resume of in-process teammates, task status can lag, slow shutdown, one team per session, no nested teams, no background subagents from in-process teammates, fixed lead, no per-teammate modes at spawn, split panes need tmux/iTerm2.

> ⚠️ **Source inconsistency:** the subagent-comparison table says subagents only return results, but the same row adds that *named* subagents can message each other — blurring the contrast. Several sentences in the fetched text are missing links/keys (e.g. the key to cycle a teammate's permission mode, the env var for a 1-hour cache), so those details are omitted here.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agent team | Coordinated group of Claude sessions | A group project with classmates |
| 2 | Team lead | Main session that spawns, assigns and synthesizes | The group leader |
| 3 | Teammate | Independent Claude session with its own context | A classmate with their own desk |
| 4 | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | Env var that enables teams | The switch that unlocks group work |
| 5 | Shared task list | Common list of tasks with states | The chore chart |
| 6 | Task states | pending, in progress, completed (+ blocked) | Not started, doing, done, waiting |
| 7 | Self-claim | Teammate picks next free unblocked task | Grabbing the next chore yourself |
| 8 | File locking | Stops two agents claiming the same task | Only one hand on the toy at a time |
| 9 | Mailbox | Per-agent JSON inbox file | Each kid's cubby for notes |
| 10 | SendMessage | Tool for messaging an agent by name | Passing a note |
| 11 | Idle notification | Auto message to lead with final answer | "I'm done, here's my answer!" |
| 12 | In-process mode | Teammates inside your terminal | Everyone in one room |
| 13 | Split-pane mode | Each teammate in its own tmux/iTerm2 pane | Everyone in their own window |
| 14 | `teammateMode` | Setting choosing display mode | Picking one room or many windows |
| 15 | Agent panel | List of teammates under the prompt | The class roster |
| 16 | Plan approval | Teammate plans, lead approves before coding | Showing your drawing plan before painting |
| 17 | Shutdown request | Lead asks a teammate to exit | "Time to go home" |
| 18 | `TeammateIdle` hook | Runs when a teammate is about to idle | A teacher saying "not done yet" |
| 19 | `TaskCreated` / `TaskCompleted` hooks | Gates on task creation/completion | Checking chores before they go on/off the chart |
| 20 | Team config | Auto-managed `config.json` with members | The secret class list only the school edits |
| 21 | Subagent definition as role | Reuse an agent type for a teammate | Giving a classmate a ready-made job card |
| 22 | Teammate model order | Prompt → definition → env var → lead | Who picks the classmate's brain |
| 23 | Permission inheritance | Teammates start in lead's mode | Same rules as the leader |
| 24 | Competing hypotheses | Teammates try to disprove each other | A friendly science debate |
| 25 | Anchoring | Bias toward the first theory explored | Sticking to your first guess |
| 26 | Team size | Start with 3–5 teammates | Not too many cooks |
| 27 | Task sizing | 5–6 self-contained tasks per teammate | Chores that are just the right size |
| 28 | File conflicts | Overwrites when two edit one file | Two kids coloring the same page |
| 29 | `claude-swarm` | tmux session name for out-of-tmux panes | The leftover playroom to tidy up |
| 30 | One team per session | Sessions own exactly one team | One group per project |
| 31 | No nested teams | Teammates can't spawn teammates | Classmates can't start their own groups |
| 32 | Fixed lead | Leadership can't transfer | The leader stays the leader |

## Frameworks and mental models

**1. Subagents vs agent teams**

| | Subagents | Agent teams |
|---|---|---|
| Talk to | Caller | Each other + you |
| Coordination | Main agent | Self + shared tasks |
| Cost | Lower | Higher |
| Best for | Result-only tasks | Discussion & collaboration |

**2. Architecture**
```
           You
            │
        Team lead ──creates──> Task list <──claim── Teammates
            │                                      │
            └──────── Mailbox (JSON inboxes) ◄─────┘
```

**3. Should I use a team?**
```
Parallel exploration adds value? ── no ──> single session / subagents
        │ yes
Separate files & few dependencies? ── no ──> single session
        │ yes
        └──> Agent team (3–5 teammates)
```

**4. Display mode chooser**

| Situation | `teammateMode` |
|---|---|
| Any terminal | in-process (default) |
| Inside tmux/iTerm2 | `auto` |
| tmux installed, outside it | `tmux` |
| iTerm2 panes not opening | `iterm2` |

**5. Teammate model order:** spawn prompt → definition `model` → `CLAUDE_CODE_SUBAGENT_MODEL` → lead's model.

**6. Task lifecycle**
```
pending ──claim──> in progress ──finish──> completed
   ▲ blocked until dependencies complete (auto-unblocked)
```

**7. Sizing rule of thumb:** 3–5 teammates · 5–6 tasks each · tasks = one clear deliverable (function, test file, review).

## Short quotes
1. "Agent teams are experimental and disabled by default." — *intro*
2. "The lead's conversation history does not carry over." — *Context and communication*
3. "Three focused teammates often outperform five scattered ones." — *Choose an appropriate team size*
4. "Two teammates editing the same file leads to overwrites." — *Avoid file conflicts*
5. "teammates cannot spawn their own teammates" — *Limitations*

## Q&A
1. **How do you enable agent teams?** Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in env or `settings.json`.
2. **What does the lead do?** Spawns teammates, assigns tasks, coordinates and synthesizes results.
3. **Can you talk to a teammate directly?** Yes, via the agent panel (in-process) or its pane (split).
4. **Main difference from subagents?** Teammates message each other and self-coordinate; subagents report back to the caller.
5. **What surprising side effect does enabling teams have?** Named subagents launch as teammates, so teams can form unasked.
6. **Do teams work with `claude -p`?** No; teammates need an interactive session.
7. **What do split panes require?** tmux or iTerm2 (with `it2` and Python API enabled).
8. **How is a teammate's model chosen?** Prompt, then definition, then `CLAUDE_CODE_SUBAGENT_MODEL`, then the lead's model.
9. **How do you make teammates plan first?** Put the lead in plan mode before spawning.
10. **How are task race conditions avoided?** File locking on claims.
11. **Which hooks act as quality gates?** `TeammateIdle`, `TaskCreated`, `TaskCompleted` (exit 2 to block).
12. **Where are mailboxes stored?** `~/.claude/teams/{team}/inboxes/{agent}.json`.
13. **Should you edit the team config?** No; it's runtime state and gets overwritten.
14. **What context does a teammate start with?** CLAUDE.md, MCP servers, skills and the spawn prompt — not the lead's history.
15. **Can a teammate's message approve a permission prompt?** No.
16. **Recommended team size?** 3–5 teammates with 5–6 tasks each.
17. **The lead starts doing the work itself — fix?** Tell it to wait for teammates to finish.
18. **How do you turn teams off mid-session?** Set the env var to `0` in settings; it applies on save.
19. **Does `/resume` restore in-process teammates?** No; ask the lead to spawn new ones.
20. **Can you have nested teams or change the lead?** No to both.

## Flashcards

| Front | Back |
|---|---|
| Enable teams | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| Default state | Experimental, disabled |
| Display mode setting | `teammateMode` |
| One-session display flag | `claude --teammate-mode auto` |
| Split pane requirements | tmux or iTerm2 + `it2` |
| Panel: open teammate | ↑/↓ then Enter |
| Panel: stop teammate | x |
| Toggle task list | Ctrl+T |
| Task states | pending, in progress, completed |
| Prevent double claims | File locking |
| Mailbox path | `~/.claude/teams/{team}/inboxes/{agent}.json` |
| Task list path | `~/.claude/tasks/{team}/` |
| Team name format | `session-` + 8 chars of session ID |
| Lead's agent type | `team-lead` |
| Hook to keep teammate working | `TeammateIdle` (exit 2) |
| Removed setting | `teammateDefaultModel` (v2.1.234) |
| Skills from definition applied? | No |
| Split-pane allowedTools workaround | `--settings` with `permissions.allow` |
| Idle rows hide after | 30 s once all idle |
| Starting team size | 3–5 teammates |
| Tasks per teammate | 5–6 |
| Leftover tmux session | `claude-swarm` |
| Kill it | `tmux -L claude-swarm-<pid> kill-session -t claude-swarm` |
| Teams per session | Exactly one |
| Turn teams off | Env var set to `0` |
