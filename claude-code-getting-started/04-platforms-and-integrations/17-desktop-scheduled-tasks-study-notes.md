# Schedule Recurring Tasks in Desktop — Study Notes

> **Source:** [Schedule recurring tasks in Claude Code Desktop – Claude Code Docs](https://code.claude.com/docs/en/desktop-scheduled-tasks)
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

### What scheduled tasks are
A scheduled task automatically starts a new session at chosen times — e.g. daily reviews, dependency checks, morning briefings. The Scheduled page shows **local** tasks (run on your machine, only while the app is open and the computer awake) and **cloud** tasks (formerly "routines"; run with the computer off, can trigger on API calls or GitHub events). This page covers local tasks. Older apps say *Routines* / *New routine*.

### Comparing options
Cloud vs Desktop vs `/loop`: cloud needs no machine but gets a fresh clone and no local files; Desktop needs the machine on but not an open session and has local file access; `/loop` needs an open session and is for quick polling. Minimum intervals: cloud 1 hour; Desktop 1 hour in forms, 1 minute when Claude sets it; `/loop` 1 minute. Local tasks run against your working directory as-is (uncommitted changes included) unless you tick **Worktree** in the Edit form.

### Creating a task (Desktop 1.1.5368+)
Code tab → **Scheduled** → **New task**. The UI varies; three paths are described:
- **Standard dialog:** name (becomes a lowercase kebab-case folder name; must be unique), instructions, then Advanced settings → General → turn on **Only on this computer** (unavailable if a repo/GitHub/API trigger is set — those mean cloud), pick **Local folder**, pick a schedule preset, choose permission mode and model, **Create** (trust prompt if needed).
- **Dialog with "Only on this computer" at the top:** toggle it first; a blank local form appears with Name, Description, instructions, Working folder, Trigger.
- **Full-page form:** choose Local; fill name, description, instructions (with mode/model/folder) and schedule.
Model "Default · Set by admin" means an org-managed model; catch-up runs may use the account default instead. You can also just ask Claude ("daily code review at 9am"; "remind me at 3pm tomorrow" makes a one-time task).

### Schedule options
Hourly, Daily, Weekdays, Weekly in the create form; **Manual** and **Custom** (cron, local time, numeric days, Sunday = 0, ≥ 1 hour) via the Edit form. Claude in a session can set sub-hourly or one-off schedules.

### How runs work
Desktop checks every minute while open and starts a fresh session independent of your manual sessions. A fixed per-task delay of a few minutes staggers traffic. Sleeping through a time skips it — "Keep computer awake" prevents idle sleep (lid close still sleeps). Runs can be skipped if the model's usage is exhausted on your plan.

### Finding a run's session
Task detail page → History row, or the sidebar's Scheduled group (enable via Group and sort → Show → Scheduled in the current layout).

### Missed runs
On launch/wake, Desktop looks back 7 days and runs **one** catch-up for the latest missed slot, discarding older ones, with a notification. So write time-aware guardrails in prompts.

### Permissions
Each task has its own permission mode; allow rules from `~/.claude/settings.json` apply. Stalled runs wait in their session. Tip: click Run now right after creating, approve prompts with "always allow"; revoke later from the detail page. An always-allow file edit only upgrades that one session — set the task to Accept edits instead. MCP tools that always ask can't be always-allowed and will stall each time.

### Managing
Detail page: Run now, Active/Paused, Edit, history (skipped reasons: asleep, previous run still going, too many tasks), Always allowed panel, Delete (sessions archived; folder `~/.claude/scheduled-tasks/<task-name>/` remains). Also manageable by asking Claude, letting a task call `update_scheduled_task` (with approval), or editing `SKILL.md` (YAML frontmatter name/description + prompt body; schedule/folder/enabled are not stored there). Completed one-time tasks: sort icon → Include completed.

> ⚠️ **Source oddity:** the Desktop minimum interval is stated as both 1 hour (forms) and 1 minute (Claude-set) — consistent once read carefully, but easy to misread. Also, "formerly routines" refers to cloud tasks, yet the UI fallback text renames the whole page as Routines.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Scheduled task | Auto-starts a new session on a schedule | An alarm clock that starts work |
| 2 | Local task | Runs on your machine while app open + awake | A chore done only when you're home |
| 3 | Cloud task | Runs remotely even when computer is off | A friend doing chores while you sleep |
| 4 | Routines | Former name for cloud scheduled tasks | The old nickname |
| 5 | `/loop` | In-session polling schedule in the CLI | Checking the oven every minute |
| 6 | Minimum interval | Shortest allowed repeat | How often the alarm may ring |
| 7 | Worktree option | Isolated Git checkout per run | A clean desk every time |
| 8 | Only on this computer | Toggle that makes a task local | "Do it at my house" |
| 9 | Kebab-case name | Lowercase-hyphen folder name | Name tag with dashes |
| 10 | Local folder | Directory the task runs in | Which toy box to use |
| 11 | Trigger card | Where schedule is set | The alarm-setting dial |
| 12 | Presets | Hourly/Daily/Weekdays/Weekly | Ready-made alarm times |
| 13 | Manual schedule | Runs only on Run now | A button you press yourself |
| 14 | Custom cron | Cron expression in local time | Secret code for alarm times |
| 15 | Sunday = 0 | Cron day numbering rule | Week starts at zero |
| 16 | One-time task | Fires once, then disables | A single reminder |
| 17 | Default · Set by admin | Org-managed default model | The school picked your helper |
| 18 | Deterministic delay | Fixed few-minute offset per task | Always arriving a bit late, the same amount |
| 19 | Keep computer awake | Setting to prevent idle sleep | Leaving the light on |
| 20 | Skipped run | Missed due to sleep, overlap, load | Alarm rang while nobody was home |
| 21 | Catch-up run | One run for the latest missed slot (7-day window) | Doing only the most recent missed chore |
| 22 | Prompt guardrails | Time checks written into instructions | "If it's late, just leave a note" |
| 23 | Per-task permission mode | Autonomy set per task | Each chore has its own rules |
| 24 | Always allow | Saved approval for future runs | A standing permission slip |
| 25 | Always-ask MCP tools | Can't be pre-approved; stall runs | A door that always needs a knock |
| 26 | Run now | Start immediately | Ring the alarm now |
| 27 | Active / Paused | Enable or suspend schedule | On/off switch |
| 28 | `SKILL.md` | On-disk prompt file with YAML frontmatter | The chore's instruction card |
| 29 | `~/.claude/scheduled-tasks/` | Task folder location | The drawer of instruction cards |
| 30 | `update_scheduled_task` | MCP tool letting a task edit itself | The chore rewriting its own card |
| 31 | Include completed | Shows finished one-time tasks | Show crossed-off chores |

## Frameworks and mental models

**1. Which scheduler?**

| Need | Choose |
|---|---|
| Runs with computer off / GitHub or API triggers | Cloud task |
| Needs local files/tools | Desktop local task |
| Quick polling during a session | `/loop` |

**2. Local task lifecycle**
```
Create → (Run now to pre-approve) → Due? → fresh session → History
                                 ↳ asleep → skipped → on wake: 1 catch-up (≤7 days)
```

**3. Schedule options by form**

| Option | Create form | Edit form | Ask Claude |
|---|---|---|---|
| Hourly/Daily/Weekdays/Weekly | ✅ | ✅ | ✅ |
| Manual / Custom cron | ❌ | ✅ | ✅ |
| Sub-hourly / one-off | ❌ | ❌ | ✅ |

**4. Avoiding permission stalls**
```
Create → Run now → watch prompts → "always allow" each → set mode to Accept edits if editing files
(Always-ask MCP tools will still stall.)
```

**5. Where task settings live**

| Setting | Location |
|---|---|
| Name, description, prompt | `SKILL.md` |
| Schedule, folder, enabled | Edit form / ask Claude |

## Short quotes
1. Local tasks fire "only... while the app is open and your computer is awake". — *Intro*
2. "If your computer sleeps through a scheduled time, the run is skipped." — *How scheduled tasks run*
3. "A daily task that missed six days runs once on wake." — *Missed runs*
4. "Sunday is 0, not 7." — *Schedule options*

## Q&A
1. **Local vs cloud task?** Local uses your machine and files; cloud runs with the computer off and supports API/GitHub triggers.
2. **What's the minimum Desktop version?** 1.1.5368.
3. **What does the task name become?** A unique lowercase kebab-case folder name.
4. **Why might "Only on this computer" be unavailable?** A repo, GitHub event or API trigger makes it a cloud task.
5. **How do you get Manual or Custom schedules?** Via the Edit form after creation.
6. **What cron rules apply?** Local time, numeric days/months, Sunday = 0, no more than hourly in the form.
7. **Can Claude schedule every 30 minutes?** Yes — Claude isn't held to the hourly form limit.
8. **How often does Desktop check schedules?** Every minute while open.
9. **Why do runs start a few minutes late?** A deterministic per-task delay staggers API traffic.
10. **What happens after a week asleep?** One catch-up run for the latest missed time.
11. **How do you prevent permission stalls?** Run now once and choose "always allow"; set Accept edits for file edits.
12. **Which tools always stall?** MCP tools marked to ask every call.
13. **What does Delete leave behind?** Archived sessions and the task folder on disk.
14. **What isn't in `SKILL.md`?** Schedule, folder and enabled state.
15. **How do you see a finished one-time task?** Sort icon → Include completed.

## Flashcards

| Front | Back |
|---|---|
| Former name of cloud tasks | Routines |
| `/loop` min interval | 1 minute |
| Cloud min interval | 1 hour |
| Desktop form min interval | 1 hour |
| Local-task toggle | Only on this computer |
| Isolate runs | Worktree checkbox (Edit form) |
| Daily at 9am cron | `0 9 * * *` |
| Sunday in cron | 0 |
| Catch-up lookback | 7 days |
| Catch-up count | Exactly one |
| Prevent idle sleep | Keep computer awake |
| Lid closed? | Still sleeps |
| Task folder | `~/.claude/scheduled-tasks/<task-name>/` |
| Prompt file | `SKILL.md` |
| Self-update tool | `update_scheduled_task` |
| Pause a task | Status → Paused |
| Skipped-run reasons | Asleep, previous run running, other tasks running |
| One-time task via chat | "remind me at 3pm tomorrow…" |
