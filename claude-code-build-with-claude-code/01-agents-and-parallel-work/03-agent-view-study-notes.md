# Manage multiple agents with agent view — Study Notes

> **Source:** [Manage multiple agents with agent view – Claude Code Docs](https://code.claude.com/docs/en/agent-view)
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

### What agent view is
`claude agents` opens one full-terminal screen listing all your background sessions: running, waiting on you, done. Each background session is a complete Claude Code conversation that keeps going with no terminal attached. Dispatch several independent tasks (bug fix, PR review, flaky test), work elsewhere, and step in only when a row needs you. Sessions run locally; for cloud coordination see Projects. **Research preview** — UI and shortcuts may change.

### Quick start loop
1. `claude agents` (accept workspace trust if asked).
2. Type a prompt and press Enter to dispatch.
3. **Space** = peek panel (latest output or pending question); type a reply + Enter.
4. **Enter / →** = attach to the full session; **←** on empty prompt = detach.
5. Pull an existing session in with `/bg`, or press **←** on an empty prompt.
The footer of a regular session shows `← for agents`, a waiting count (e.g. `← 2 agents`) or a finished count (`← 2 done`). `/config defaultToAgentsView=true` makes plain `claude` open agent view.

### Monitoring
Rows are grouped by state (pinned and needs-you on top), across all projects; narrow with `--cwd`. Each row shows name, activity summary and age.
- **State colors:** Working (animated), Needs input (yellow), Idle (dim), Completed (green), Failed (red), Stopped (grey).
- **Shapes:** ✻/animated ✽ = process running; ∙ = process exited (restarts on reply); ✢ = `/loop` sleeping.
- Scripts should use `claude agents --json`, not `~/.claude/jobs/` files.
- Notifications fire on needs-input/finish/fail. A separate supervisor keeps sessions alive across terminal close, sleep and updates — but not shutdown.
- **Row summaries:** updated locally at most every 15 s while working; a short model request writes a fresh summary at turn end (billed like the session).
- **PR labels:** `#1234` (GitHub) / `!1234` (GitLab); colored yellow (waiting/failing), green (ready), purple (merged), grey (draft/closed). Linking works via `gh` output or branch lookup with retries.

### Peek, reply and attach
Peek shows the question, result or status, linked PRs and wait time. Replies to a working session queue up (except `/model`, `/effort`, `/rename`, `/usage`); exactly `/stop` stops it. Numbered choices can be picked by number; permission dialogs need attaching. Attached sessions are always fullscreen; detach with ←, `/exit`, Ctrl+Z or double Ctrl+C — detaching never stops the session. Pressing ← in a session you started backgrounds it and opens agent view (waits ~10 s for running tools). Disable that with `leftArrowOpensAgents`.

### Organizing
Groups: Ready for review, Needs input, Working, Completed (finished+failed+stopped). Ctrl+S group by directory, Ctrl+T pin (keeps process alive), Shift+↑/↓ reorder, Ctrl+R rename, Ctrl+X stop / twice to delete. `/resume` brings back past sessions. Filters: `a:` agent, `s:` state (`s:blocked`), `n:` name, `o:` result, `#1234` or URL.

### Dispatching
From agent view: prompt; first word or `@name` picks a subagent; `@repo` targets a child repo; `/command`; `! cmd` runs a shell job; `#N` selects an existing PR session. `/model`, `/effort`, `/fast` set defaults for the next dispatches. From a session: `/background` (`/bg`) moves it; `/fork` copies it (with model, permission mode, effort, grants) to a new background session. From the shell: `claude --bg "prompt"` (not with `-p`), `--agent`, `--resume <id> --bg`, `--name`, `--exec 'pytest -x'` for shell jobs (output in memory, cleaned ~5 min after exit).

### File isolation
Dispatched sessions move into their own git worktree before editing (skipped when you backgrounded an existing session, already in a worktree, non-git without a `WorktreeCreate` hook, etc.). Disable with `worktree.bgIsolation: "none"`. In a Claude-made worktree, Claude commits, pushes and may open a draft PR — never pushes to main/master, force-pushes or merges — unless your instructions say you handle git. Deleting in agent view removes the worktree **including uncommitted changes**; `claude rm` keeps it if dirty.

### Settings, permissions, models
Sessions read settings from their directory and inherit your shell's PATH/provider. Put LLM-gateway variables in a settings `env` block. Permission mode: kept when backgrounding; otherwise like a new session, with rules preventing project settings from escalating. Dispatch defaults: `claude agents --permission-mode plan --model opus --effort high`. Config flags (`--settings`, `--add-dir`, `--plugin-dir`, `--mcp-config`, …) pass through to dispatched sessions.

### Shell management
`claude attach|logs|stop|respawn|rm <id>`, `claude respawn --all`, `claude daemon status|logs|stop --any [--keep-workers]`. State lives in `~/.claude/jobs/<id>/`, with `$CLAUDE_JOB_DIR/tmp` as a prompt-free scratch folder. JSON states: working, blocked (needs you), done, failed, stopped.

### Supervisor
Idle/unattached sessions are stopped after about an hour (pin to avoid); they resume on attach. If the supervisor dies, run `claude agents` within about a minute to keep sessions. Turn everything off with `disableAgentView` or `CLAUDE_CODE_DISABLE_AGENT_VIEW`.

### Troubleshooting & limits
Old version lists subagents instead (`claude update`); prompts under 4 chars rejected; after shutdown sessions show failed (<48 h) or stopped (>48 h); macOS folder/local-network permissions; gateway/auth fixes via supervisor restart. Limits: usage scales with session count, sessions are local, worktrees deleted with sessions.

> ⚠️ **Source inconsistency:** the fetched text has many dropped keys/links (e.g. "pressing  on an empty prompt", "Prefix a reply with  to send a Bash command"); I filled them from context (← and `!`). The Version history section is cut off. The JSON-field paragraph also says the `blocked`/`done` comparison with missing words. Verify against the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agent view | Screen listing all background sessions | A big board showing what every helper is doing |
| 2 | `claude agents` | Command that opens agent view | Opening the board |
| 3 | Background session | Full conversation running without a terminal | A helper who keeps working when you leave the room |
| 4 | Dispatch | Starting a new background session from a prompt | Sending a helper off with a job |
| 5 | Peek panel (Space) | Quick look at latest output/question | Peeking through the door |
| 6 | Attach / detach | Enter / leave the full session | Walking into / out of the helper's room |
| 7 | `/bg` (`/background`) | Move current session to background | "Keep going, I'll be back" |
| 8 | `/fork` | Copy session into a new background one | Making a clone who keeps working separately |
| 9 | Needs input | State waiting on you (yellow) | Helper with a hand raised |
| 10 | Ready for review | Group for sessions with PRs needing attention | Homework waiting for marking |
| 11 | Row summary | Model-written one-line status | A sticky note on each helper's door |
| 12 | PR label | `#N` / `!N` link colored by status | A traffic light for each pull request |
| 13 | Pin (Ctrl+T) | Keep a session on top and its process alive | Putting a star on your favorite helper |
| 14 | Filters | `a:` `s:` `n:` `o:` prefixes | Sorting helpers by what they're doing |
| 15 | `claude --bg` | Start a background session from the shell | Sending a helper without opening the board |
| 16 | Shell job (`--exec` / `!`) | PTY command row with no model | A machine running, no helper needed |
| 17 | Worktree isolation | Session edits a private git checkout | Each helper gets their own copy of the drawing |
| 18 | `worktree.bgIsolation` | Setting to turn isolation off | "Everyone draw on the same page" |
| 19 | Supervisor (daemon) | Background service hosting sessions | The babysitter who watches all helpers |
| 20 | `claude daemon status` | Shows supervisor health and version | Checking the babysitter is awake |
| 21 | `--keep-workers` | Stop supervisor but keep sessions | Changing babysitters without waking kids |
| 22 | `claude respawn` | Restart a session (e.g. new binary) | Waking a helper fresh |
| 23 | `claude rm` | Remove a session (safe worktree cleanup) | Sending a helper home |
| 24 | `claude agents --json` | Machine-readable session list | The board written as a list for robots |
| 25 | `blocked` vs `done` | Needs you vs. ready for next prompt | Hand raised vs. sitting quietly finished |
| 26 | Dispatch defaults | `--permission-mode`, `--model`, `--effort` on `claude agents` | Default rules for every new helper |
| 27 | `CLAUDE_JOB_DIR` | Per-session job folder env var | Each helper's own cubby |
| 28 | `defaultToAgentsView` | Make `claude` open agent view | The board opens first thing |
| 29 | `disableAgentView` | Turn the feature off | Taking down the board |
| 30 | Research preview | Early, changeable feature | A toy still being tested |

## Frameworks and mental models

**1. The core loop**
```
dispatch ──> watch row ──> peek (Space) ──> reply
                              │
                              └──> attach (Enter/→) ──> detach (←)
```

**2. Row states**

| State | Look | Meaning |
|---|---|---|
| Working | Animated | Running |
| Needs input | Yellow | Waiting on you |
| Idle | Dim | Ready for next prompt |
| Completed | Green | Success |
| Failed | Red | Error |
| Stopped | Grey | Stopped/ended |

**3. Three ways to start background work**

| From | How |
|---|---|
| Agent view | Type prompt + Enter |
| Inside a session | `/bg` (move) or `/fork` (copy) or ← |
| Shell | `claude --bg "…"` / `--exec` |

**4. PR label colors:** yellow = waiting/failing · green = ready to merge · purple = merged · grey = draft/closed.

**5. What survives what**

| Event | Sessions |
|---|---|
| Close terminal / agent view | Keep running |
| Sleep | Preserved, resume on wake |
| Auto-update | Supervisor migrates idle ones |
| ~1 h idle unattached | Process stopped, resumes on attach |
| Shutdown | Stop (failed <48 h, stopped >48 h) |

**6. Worktree safety rules:** Claude commits/pushes/drafts PR in its own worktree ✔ · never pushes main/master, force-pushes or merges ✘ · deleting in agent view wipes uncommitted changes ⚠.

## Short quotes
1. "Agent view is in research preview." — *intro*
2. "Detaching never stops a background session" — *Attach to a session*
3. "The files under ~/.claude/jobs/ are not a stable interface." — *Read session state from a script*
4. "Sessions are local" — *Limitations*

## Q&A
1. **How do you open agent view?** `claude agents`.
2. **What's the difference between peek and attach?** Peek (Space) shows the latest output and lets you reply; attach (Enter/→) opens the full conversation.
3. **How do you move the current session to the background?** `/bg` or ← on an empty prompt.
4. **`/bg` vs `/fork`?** `/bg` moves the session; `/fork` copies it while you keep the original.
5. **What does a yellow icon mean?** The session needs your input.
6. **What does ∙ mean?** The process exited; replying restarts it from the saved conversation.
7. **How do you start a background session from the shell?** `claude --bg "prompt"`.
8. **Can you combine `--bg` with `-p`?** No, it's rejected.
9. **How do you run a shell command as a row?** `claude --bg --exec '…'` or `! cmd` in the dispatch input.
10. **How are parallel edits isolated?** Each dispatched session moves into its own git worktree before editing.
11. **What will Claude never do in its worktree?** Push to main/master, force-push or merge.
12. **What happens to uncommitted changes when you delete in agent view?** They're removed with the worktree.
13. **How do you read session state from a script?** `claude agents --json --all`.
14. **`blocked` vs `done`?** Blocked needs you; done is ready for a next prompt.
15. **Why might a session be slow after attaching?** It was stopped after ~1 h idle and is restarting; pin to avoid.
16. **The supervisor stopped — what now?** Run `claude agents` within about a minute.
17. **How do you set defaults for dispatched sessions?** `claude agents --permission-mode … --model … --effort …`.
18. **How do you filter to sessions waiting on you?** `s:blocked`.
19. **How do you disable agent view?** `disableAgentView` setting or `CLAUDE_CODE_DISABLE_AGENT_VIEW`.
20. **What's the cost implication?** Ten parallel sessions use quota about ten times faster.

## Flashcards

| Front | Back |
|---|---|
| Open agent view | `claude agents` |
| Peek | Space |
| Attach | Enter or → |
| Detach | ← on empty prompt / `/exit` |
| Background current session | `/bg` |
| Copy session to background | `/fork` |
| Scope to one project | `claude agents --cwd <path>` |
| Shell background start | `claude --bg "…"` |
| Shell job | `claude --bg --exec 'cmd'` |
| Pin session | Ctrl+T |
| Stop / delete | Ctrl+X / twice |
| Group by directory | Ctrl+S |
| Rename | Ctrl+R |
| Waiting filter | `s:blocked` |
| GitHub vs GitLab label | `#1234` vs `!1234` |
| Green PR label | Checks passed, ready |
| JSON list | `claude agents --json --all` |
| Supervisor log | `~/.claude/daemon.log` |
| Restart supervisor safely | `claude daemon stop --any --keep-workers` |
| Disable isolation | `"worktree": {"bgIsolation": "none"}` |
| Open agent view by default | `/config defaultToAgentsView=true` |
| Per-session scratch | `$CLAUDE_JOB_DIR/tmp` |
| Idle stop time | About an hour unattached |
| Turn off feature | `CLAUDE_CODE_DISABLE_AGENT_VIEW` |
