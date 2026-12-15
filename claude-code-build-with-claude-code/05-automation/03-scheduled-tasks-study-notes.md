# Run Prompts on a Schedule — Study Notes

> **Source:** [Run prompts on a schedule – Claude Code Docs](https://code.claude.com/docs/en/scheduled-tasks)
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

### Overview
Session-scoped scheduled tasks re-run a prompt on an interval inside an open Claude Code session — polling a deploy, babysitting a PR, checking a build, or reminding you later. For reacting to pushed events see Channels; for working toward a condition see `/goal`. Tasks belong to the session; `--resume`/`--continue` restores unexpired ones. For durable scheduling use cloud tasks, Desktop tasks or GitHub Actions.

### Compare scheduling options
- **Cloud:** runs on Anthropic infra, no machine or session needed, fresh clone (no local files), connectors per task, auto mode by default, min interval 1 hour.
- **Desktop:** runs on your machine, needs machine on but not an open session, local files, configurable permissions, min 1 minute (when Claude sets it) or 1 hour in forms.
- **`/loop`:** your machine, needs open session, inherits session MCP/permissions, min 1 minute, restored on resume with exceptions.

### `/loop`
Bundled skill; both interval and prompt are optional:
- interval + prompt → fixed cron schedule (`/loop 5m check the deploy`)
- prompt only → Claude picks the interval each iteration
- nothing / interval only → built-in maintenance prompt, or your `loop.md`

You can loop a skill (`/loop 20m /review-pr 1234`), but only skills Claude may invoke itself. Built-in commands (`/model`, `/clear`), skills with `disable-model-invocation: true` (including `/verify`), skills blocked by `skillOverrides`/deny rules, and MCP prompts arrive as plain text.

**Fixed interval:** units `s`, `m`, `h`, `d`; may lead (`30m`) or trail (`every 2 hours`). Seconds round up to a minute; awkward intervals like `90m` round to the nearest clean cron step and Claude tells you.

**Dynamic interval:** Claude chooses 1 minute–1 hour after each run based on activity, and prints the delay and reason. It may use the Monitor tool instead (streams background script output — often cheaper and quicker). Works on all providers; on Bedrock/AWS/Vertex/Foundry or with flag fetching off needs v2.1.248+.

**Maintenance prompt (bare `/loop`):** continue unfinished work → tend the branch's PR (comments, failed CI, conflicts) → cleanup passes (bug hunts, simplification). Respects permissions before pushing/deleting.

**`loop.md`:** replaces the default prompt only for bare `/loop`. `.claude/loop.md` (project, wins) or `~/.claude/loop.md` (user). Plain Markdown, edits apply next iteration, truncated past 25,000 bytes.

**Stopping:** self-paced loop → Esc on empty prompt (or Ctrl+C while idle, not in attached background sessions). Fixed-interval loop → ask Claude to cancel; Esc/Ctrl+C don't stop it. Uncancelled loops end after 30 days. Claude can end a loop itself via `ScheduleWakeup` with `stop: true`, or by not scheduling another wakeup.

**Detach:** in an attached background session, press Ctrl+C twice on an empty prompt to detach while the loop keeps running (v2.1.295+). Press Esc first to stop instead.

### One-time reminders
Use natural language ("remind me at 3pm…", "in 45 minutes, check…"). Claude creates a single-fire task pinned to a minute/hour that deletes itself afterward.

### Managing tasks
Ask in plain language, or the tools: `CronCreate` (5-field cron, prompt, recurring or once), `CronList` (IDs, schedules, next run, prompts), `CronDelete` (by 8-character ID). Max 50 tasks per session.

### How they run
Scheduler checks every second, enqueues at low priority, fires only between turns. Times are local timezone.

**Jitter:** to avoid everyone hitting the API at once, recurring tasks run late by up to half the gap (max 30 min) — except `*/5 * * * *`, which runs 15 s early (4m45s gaps) to stay within the 5-minute prompt cache. Evenly spaced tasks have a constant offset; uneven ones vary. Examples: every 10 min → 0–5 min late; every 30 → 0–15; hourly/daily → 0–30. One-shots at :00 or :30 may fire up to 90 s early; pick an off minute (e.g. `3 9 * * *`). Next run time appears under CronCreate/CronList rows (v2.1.299+).

**Expiry:** recurring tasks expire 30 days after creation (fire once more, then delete). Before v2.1.330 it was 7 days, and those tasks keep that limit.

### Cron reference
`minute hour day-of-month month day-of-week`; supports `*`, single values, steps, ranges, lists. Day-of-week 0–6 (Sun–Sat). No extended syntax (`L`, `W`, `?`) or name aliases. If both day fields are constrained, either matching counts (vixie-cron).

### Disabling
`CLAUDE_CODE_DISABLE_CRON=1` turns off the scheduler; `CronCreate` and `/loop` disappear, tasks stop. `CronList`/`CronDelete` remain while `.claude/scheduled_tasks.json` holds tasks.

### Limitations
Fires only while running and idle; no catch-up (one fire when idle again); backgrounding carries loops over; a crashed background session's self-paced loop stops; resume restores CronCreate tasks except expired/past ones; "Exit and stop tasks" drops them; restored tasks don't replay missed runs; background Bash/monitors aren't restarted; with flag fetching off, persisted tasks live in `.claude/scheduled_tasks.json` (symlinks error). Use cloud, GitHub Actions or Desktop tasks for unattended cron.

> **Inconsistency flag:** The page says the interval units are seconds/minutes/hours/days but the captured text dropped the `s`, `m`, `h` letters; the examples (`5m`, `30m`) confirm them. The cron wildcard examples and day-of-week digits were also stripped in my capture, so I filled in standard cron meanings — verify on the page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Session-scoped task | Scheduled prompt living inside one session | An alarm that only rings while the app is open |
| 2 | `/loop` | Bundled skill to repeat a prompt | "Do this again and again" button |
| 3 | Fixed interval | Interval converted to cron | A metronome |
| 4 | Dynamic interval | Claude picks 1 min–1 hr delay each time | Checking more often when things are busy |
| 5 | Maintenance prompt | Default prompt for bare `/loop` | Claude's chore list |
| 6 | `loop.md` | File replacing the default prompt | Your own chore list |
| 7 | Project vs user `loop.md` | `.claude/` wins over `~/.claude/` | Classroom rules beat home rules at school |
| 8 | Monitor tool | Streams background script output instead of polling | Listening instead of asking "are we there yet?" |
| 9 | Looping a skill | `/loop 20m /review-pr 1234` | Re-running a favorite game |
| 10 | `disable-model-invocation` | Skill flag blocking Claude-invoked runs | A toy only you can switch on |
| 11 | One-time reminder | Natural-language single-fire task | A sticky note with a time |
| 12 | `CronCreate` | Tool to schedule a task | Setting an alarm |
| 13 | `CronList` | Tool to list tasks | Looking at all alarms |
| 14 | `CronDelete` | Tool to cancel by ID | Turning an alarm off |
| 15 | Task ID | 8-character identifier | The alarm's name tag |
| 16 | 50-task cap | Max tasks per session | Only 50 alarms fit |
| 17 | Low-priority enqueue | Fires between turns, never mid-reply | Waiting until someone stops talking |
| 18 | Local timezone | Cron interpreted in your time | Your own clock |
| 19 | Jitter | Deliberate shift in run time | Not everyone leaves school at the same second |
| 20 | `*/5` exception | Runs 15 s early to keep cache warm | Leaving early so the soup stays hot |
| 21 | One-shot early fire | :00/:30 one-shots up to 90 s early | Arriving a little early to a round-hour party |
| 22 | 30-day expiry | Recurring tasks self-delete | Alarms that retire after a month |
| 23 | 5-field cron | minute hour dom month dow | A time recipe with five boxes |
| 24 | Vixie-cron OR rule | Either day field matching triggers | Either birthday or Sunday counts |
| 25 | `ScheduleWakeup stop:true` | Claude ends its own loop | Claude saying "I'm done" |
| 26 | Detach | Ctrl+C twice keeps background loop alive | Leaving the room, lights still on |
| 27 | `CLAUDE_CODE_DISABLE_CRON` | Env var disabling the scheduler | Unplugging every alarm clock |
| 28 | `.claude/scheduled_tasks.json` | Saved tasks file | The alarm notebook |
| 29 | No catch-up | Missed runs fire once, not repeatedly | Missing three buses, catching one |
| 30 | Cloud / Desktop tasks | Durable scheduling outside a session | Alarms that work even when the app is closed |

## Frameworks and mental models

**1. Pick a scheduler**

| Need | Use |
|---|---|
| Runs with laptop off | Cloud task |
| Local files, no open session | Desktop task |
| Quick polling right now | `/loop` |
| CI-based schedule | GitHub Actions |

**2. `/loop` input → behavior**
```
interval + prompt ─> fixed cron
prompt only       ─> Claude-chosen delay
nothing/interval  ─> loop.md if present, else maintenance prompt
```

**3. Stop matrix**

| Loop type | How to stop |
|---|---|
| Self-paced | Esc on empty prompt / Ctrl+C when idle |
| Fixed interval | Ask Claude to cancel (CronDelete) |
| Any forgotten loop | Auto-ends after 30 days |

**4. Jitter cheat table**

| Schedule | Offset |
|---|---|
| `*/5` | 15 s early |
| Every 10 min | 0–5 min late |
| Every 30 min | 0–15 min late |
| Hourly+ | 0–30 min late |
| One-shot at :00/:30 | Up to 90 s early |

**5. Maintenance prompt priority**
```
1. Unfinished work  ─> 2. PR care (comments, CI, conflicts) ─> 3. Cleanup passes
```

**6. Scheduled vs goal vs channel**
Time triggers → `/loop`; condition triggers → `/goal`; outside events → Channels.

## Short quotes
1. "A scheduled prompt fires between your turns, not while Claude is mid-response." — *How session-scoped scheduled tasks run*
2. "This bounds how long a forgotten loop can run." — *Recurring task expiry*
3. "Edits to loop.md take effect on the next iteration" — *Customize the default prompt*
4. "No catch-up for missed fires." — *Limitations*
5. "All times are interpreted in your local timezone." — *How session-scoped scheduled tasks run*

## Q&A
1. **What's the quickest way to repeat a prompt?** `/loop`, optionally with an interval.
2. **What happens with `/loop check the deploy` (no interval)?** Claude picks a delay between 1 minute and 1 hour each iteration.
3. **What runs on bare `/loop`?** Your `loop.md` if it exists, otherwise the built-in maintenance prompt.
4. **Which `loop.md` wins?** `.claude/loop.md` (project) over `~/.claude/loop.md`.
5. **How is `90m` handled?** Rounded to the nearest clean cron interval, and Claude reports the choice.
6. **How do you stop a fixed-interval loop?** Ask Claude to cancel it; Esc and Ctrl+C won't.
7. **Max tasks per session?** 50.
8. **Can a task interrupt Claude mid-reply?** No, it waits until the turn ends.
9. **Why is there jitter?** To spread API load across many sessions.
10. **Why does `*/5` run early instead of late?** So runs fall inside the 5-minute prompt cache window.
11. **How do you make a one-shot fire on time?** Avoid :00 and :30, e.g. `3 9 * * *`.
12. **When do recurring tasks expire?** 30 days after creation (7 days for tasks made before v2.1.330).
13. **What happens to missed runs?** Only one fire when Claude is idle again; no replay.
14. **How do you disable scheduling entirely?** Set `CLAUDE_CODE_DISABLE_CRON=1`.
15. **What isn't restored on resume?** Expired tasks, past one-shots, background Bash commands and monitors.
16. **Which skills can't run from a loop?** Built-in commands, `disable-model-invocation` skills, denied skills and MCP prompts.

## Flashcards

| Front | Back |
|---|---|
| `/loop 5m X` | Run X every 5 minutes via cron |
| Dynamic delay range | 1 minute to 1 hour |
| Project loop file | `.claude/loop.md` |
| `loop.md` size limit | 25,000 bytes |
| Schedule tool | `CronCreate` |
| List tool | `CronList` |
| Cancel tool | `CronDelete` |
| Task ID length | 8 characters |
| Session task cap | 50 |
| Cron fields | minute hour dom month dow |
| Recurring expiry | 30 days |
| Max recurring delay | Half the gap, ≤30 min |
| `*/5` offset | 15 s early |
| One-shot :00 risk | Up to 90 s early |
| Disable scheduler | `CLAUDE_CODE_DISABLE_CRON=1` |
| Saved tasks file | `.claude/scheduled_tasks.json` |
| Claude ends own loop | `ScheduleWakeup` with `stop: true` |
| Cloud min interval | 1 hour |
| `/loop` min interval | 1 minute |
| Detach background loop | Ctrl+C twice on empty prompt |
