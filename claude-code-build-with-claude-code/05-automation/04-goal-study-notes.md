# Keep Claude Working Toward a Goal — Study Notes

> **Source:** [Keep Claude working toward a goal – Claude Code Docs](https://code.claude.com/docs/en/goal)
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

### What `/goal` does
`/goal <condition>` sets a completion condition. After every turn a separate model checks it; if not met, Claude starts another turn instead of handing back control. The goal clears when met, judged impossible, or when a turn hits an error you must fix. Good fits: API migrations until everything compiles and tests pass, implementing acceptance criteria, splitting files under a size budget, draining an issue backlog.

### Compare ways to keep a session running
- **`/goal`** — next turn when the previous finishes (or an idle check-in/retry is due); stops when the evaluator says met/impossible, on a must-fix error, or `/goal clear`.
- **`/loop`** — next turn after a time interval; stops when you or the loop stop it.
- **Stop hook** — next turn after each turn; your script/prompt decides. Lives in settings and applies to every session in scope.
`/goal` is a session-only shortcut over a Stop hook. Auto mode removes per-tool prompts; `/goal` removes per-turn prompts — they complement each other. Completion is judged by a fresh model, not the worker.

### Using `/goal`
One goal per session; a new one replaces the old.
- **Set:** `/goal all tests in test/auth pass and the lint step is clean` — starts a turn immediately. A `◎ /goal active` indicator shows elapsed time. Permission mode is unchanged, so use auto mode for unattended runs. Verdicts appear in the transcript; Ctrl+O shows the reason.
- **Write a good condition:** the evaluator only reads the conversation (no commands, no files), so phrase it as something Claude's output can prove. Include one measurable end state, a stated check (e.g. `npm test` exits 0), and constraints (what mustn't change). Up to 4,000 characters. Add a bound like "or stop after 20 turns".
- **Status:** bare `/goal` shows condition, duration, turns evaluated, token spend and latest reason (or the last achieved goal).
- **Clear:** `/goal clear` (aliases include `stop` and others); `/clear` also removes it. Prints `Goal cleared:` or `No goal set`.
- **Resume:** an active goal returns with `--continue`/`--resume` (picker needs v2.1.239+); turn count and timer reset.
- **Non-interactive:** `claude -p "/goal ..." --permission-mode auto`. Default text output prints only at the end (looks stuck) — add `--output-format stream-json --verbose`. Ctrl+C stops it.

### How evaluation works
`/goal` wraps a session-scoped prompt-based Stop hook. After each turn, the condition plus conversation go to the small fast model, which returns **Not yet met** (reason guides next turn), **Met** (goal cleared, achieved entry), or **Impossible** (cleared, failed entry with reason). If Claude makes no tool calls for several turns in a row, the loop halts with a warning, goal still set.

### When a turn fails
- **Clears the goal** (warning "Goal cleared after an unrecoverable error… Run /goal again"): auth failure when Claude Code manages its own credentials (hosts like Desktop/cloud keep it active), disk too full to renew login, exhausted credits, context overflow compaction couldn't fix, unavailable model.
- **Retry/pause** (v2.1.269+ interactive): transient issues (overload, dropped connection) → "Goal still active" auto-retry, pausing after three; repeat-prone issues (rate limits, usage limits, hook ended turn) → "Goal paused". Sending a message starts the next turn right away.

### Background work defers evaluation
If a subagent or background shell is still running at turn end, evaluation is skipped until a turn ends with nothing running; finished background results arrive as a new turn. After 30 minutes of waiting a check-in is due (list tasks, read output, fix/stop stuck ones). Intervals then double, capped at 4× the first (default: 30 min, 1 h, then every 2 h). Check-ins are delivered at turn end (only way in `-p`) or, interactively, as self-started idle turns — max three idle check-ins between prompts (uncapped before v2.1.246; need v2.1.236+). `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` changes the base interval; a special value turns them off. Check-ins need v2.1.234+.

### Model and cost
Evaluation uses the small fast model; override with `ANTHROPIC_DEFAULT_HAIKU_MODEL` (which also changes the `haiku` alias, title generation and other background tasks). Runs on your configured provider, calls no tools, and its tokens are billed on top of main turns.

### Requirements
Same availability as hooks, since the evaluator is a hook. Unavailable when hooks are disabled via settings or managed-only hook policy.

> **Inconsistency flag:** The captured text lost several inline values — the other `clear` aliases, the value that disables check-ins, the retry-disable env var, and the exact settings keys under Requirements. Also, "Before v2.1.239, only idle check-ins backed off" partly conflicts with "idle check-ins require v2.1.236" — check the source for the exact history.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/goal` | Sets a completion condition for the session | "Keep going until the puzzle is done" |
| 2 | Completion condition | Verifiable end state Claude works toward | The finish line |
| 3 | Evaluator | Separate model judging the condition after each turn | A referee who isn't playing |
| 4 | Turn | One work cycle by Claude | One go at the game |
| 5 | Not yet met | Verdict: continue, with reason | "Not yet, try this next" |
| 6 | Met | Verdict: goal achieved and cleared | "You won!" |
| 7 | Impossible | Verdict: can't be done, goal cleared | "This game can't be won" |
| 8 | Stop hook | Settings-based hook after each turn | A rule that runs every time you stop |
| 9 | Prompt-based hook | Hook evaluated by a model | A referee reading the rules |
| 10 | `/loop` contrast | Time-driven vs condition-driven | Timer vs finish line |
| 11 | Auto mode | Auto-approves tool calls within a turn | No asking "may I?" each step |
| 12 | Goal indicator | `◎ /goal active` with elapsed time | A running stopwatch |
| 13 | Ctrl+O | Shows the reason behind a verdict | Peeking at the referee's notes |
| 14 | Measurable end state | Test result, exit code, empty queue | Something you can count |
| 15 | Stated check | How Claude proves it, e.g. `npm test` exits 0 | Showing your work |
| 16 | Constraints | Things that must not change | "Don't touch the other toys" |
| 17 | 4,000-character limit | Max condition length | The goal note must fit on one card |
| 18 | Turn/time bound | "stop after 20 turns" clause | A bedtime for the game |
| 19 | `/goal clear` | Removes the active goal | Calling off the game |
| 20 | Goal on resume | Restored with reset counters | Picking the game back up, clock reset |
| 21 | Non-interactive goal | `claude -p "/goal ..."` | Playing the game in a script |
| 22 | stream-json output | Shows progress during a long goal | Live commentary |
| 23 | No-progress stop | Halts if no tool use for several turns | Referee stops a stalled game |
| 24 | Unrecoverable error | Must-fix failure that clears the goal | The ball popped — get a new one |
| 25 | Auto retry | Transient errors retried, pause after 3 | Trying again after a hiccup |
| 26 | Goal paused | Waits on limits/hook stops | Timeout |
| 27 | Deferred evaluation | Skipped while background work runs | Waiting for the cake to bake |
| 28 | Check-in | Periodic nudge about background work | Peeking in the oven |
| 29 | `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` | Sets base check-in interval | How often to peek |
| 30 | `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Overrides small fast model | Swapping the referee |
| 31 | Evaluation cost | Billed on top of main turns | The referee gets paid too |

## Frameworks and mental models

**1. Keep-going options**

| Trigger for next turn | Tool |
|---|---|
| Condition not yet met | `/goal` |
| Time passes | `/loop` |
| Custom logic every session | Stop hook |
| Outside event | Channels |

**2. Evaluation loop**
```
Turn ends ─> background work? ─yes─> defer (check-ins)
                 │ no
                 v
        Evaluator(condition, transcript)
        ├─ Not yet met ─> next turn with reason
        ├─ Met ─────────> clear, "achieved"
        └─ Impossible ──> clear, "failed"
```

**3. Good-condition checklist**

| Ingredient | Example |
|---|---|
| Measurable end state | all tests in test/auth pass |
| Stated check | `npm test` exits 0 |
| Constraint | no other test file modified |
| Bound | or stop after 20 turns |

**4. Failure handling**

| Error type | Result |
|---|---|
| Auth / credits / disk / overflow / model missing | Goal cleared |
| Overload / dropped connection | Auto-retry (pause after 3) |
| Rate/usage limit, hook ended turn | Goal paused |

**5. Check-in backoff (default)**
```
30 min ─> +1 h ─> every 2 h (cap = 4× base)
Idle check-ins: max 3 between prompts
```

**6. Division of labor**
Auto mode = no per-tool prompts; `/goal` = no per-turn prompts; together = unattended.

## Short quotes
1. "completion is decided by a fresh model rather than the one doing the work" — *Compare ways to keep a session running*
2. "It doesn't run commands or read files independently" — *Write an effective condition*
3. "A goal doesn't change your permission mode." — *Set a goal*
4. "Evaluation tokens are billed in addition to main-turn spend." — *Evaluation model and cost*
5. "One goal can be active per session." — *Use /goal*

## Q&A
1. **What does `/goal` do?** Keeps Claude taking turns until an evaluator judges the condition met or impossible.
2. **Who checks the condition?** A separate small fast model, after every turn.
3. **What can the evaluator see?** Only the conversation; it calls no tools and reads no files.
4. **How many goals at once?** One per session; a new one replaces the old.
5. **Do you need a separate prompt after setting a goal?** No, setting it starts a turn immediately.
6. **Does `/goal` approve tool calls?** No; pair it with auto mode for unattended runs.
7. **What makes a strong condition?** A measurable end state, a stated check, constraints and optionally a bound.
8. **How do you see progress?** Run `/goal` with no arguments; Ctrl+O shows verdict reasons.
9. **How do you cancel?** `/goal clear` (or `/clear`).
10. **What happens on resume?** The goal returns with turn count and timer reset.
11. **Why does a `-p` goal look stuck?** Text output prints only at the end; use `--output-format stream-json --verbose`.
12. **Which errors clear the goal?** Self-managed auth failure, disk full for login renewal, no credits, unfixable context overflow, unavailable model.
13. **What happens on a rate limit?** The goal pauses and names the cause.
14. **What if a subagent is still running?** Evaluation is deferred; check-ins start after 30 minutes.
15. **How to change the evaluator model?** Set `ANTHROPIC_DEFAULT_HAIKU_MODEL` (affects other background tasks too).
16. **When is `/goal` unavailable?** Whenever hooks are disabled by settings or managed policy.
17. **How does `/goal` differ from a Stop hook?** It's session-only and typed inline; a Stop hook lives in settings for every session in its scope.

## Flashcards

| Front | Back |
|---|---|
| Set a goal | `/goal <condition>` |
| Check status | `/goal` |
| Cancel | `/goal clear` |
| Three verdicts | Not yet met, Met, Impossible |
| Condition max length | 4,000 characters |
| Evaluator's inputs | Condition + conversation |
| Does evaluator run tools? | No |
| Underlying mechanism | Session-scoped prompt-based Stop hook |
| Show verdict reason | Ctrl+O |
| Active indicator | `◎ /goal active` |
| Unattended pairing | Auto mode |
| Headless goal | `claude -p "/goal ..." --permission-mode auto` |
| See live progress in `-p` | `--output-format stream-json --verbose` |
| Retries before pause | 3 |
| First check-in | 30 minutes |
| Check-in cap | 4× base interval |
| Idle check-in limit | 3 between prompts |
| Check-in env var | `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` |
| Evaluator model override | `ANTHROPIC_DEFAULT_HAIKU_MODEL` |
| On resume | Goal restored, counters reset |
