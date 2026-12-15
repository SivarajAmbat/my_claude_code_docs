# Customize Your Status Line — Study Notes

> **Source:** [Customize your status line – Claude Code Docs](https://code.claude.com/docs/en/statusline)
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

### What it is
The status line is a custom bar at the bottom of Claude Code, driven by any shell command you choose. Claude Code pipes session data as JSON to the command's stdin and shows whatever it prints to stdout. Typical uses are context usage, cost, git branch and status, and telling sessions apart. It sits in its own row above the built-in footer badges. When it is on, some footer hints are hidden, such as `?` for shortcuts and the voice-dictation hint.

### Setting it up
- **`/statusline <description>`** — describe what you want in plain English. Claude writes a script in `~/.claude/` and updates your settings.
- **Manual** — add a `statusLine` object to `~/.claude/settings.json` with `"type": "command"` and a `command`, which can be a script path or an inline command (for example a `jq` one-liner).
- Optional fields:
  - `padding` — extra horizontal spacing, relative to the built-in spacing
  - `refreshInterval` — re-run every N seconds, for clocks or when the session is idle
  - `hideVimModeIndicator` — hides the built-in `-- INSERT --` text if your script shows the vim mode itself
- **Disable** — ask `/statusline` to remove or clear it, or delete the `statusLine` key.

### Manual walkthrough (Bash)
Write a script that reads stdin, pulls fields with `jq` (using `// 0` as a fallback for nulls) and echoes one line. Run `chmod +x` on it and point `statusLine.command` at it. Settings reload automatically when you save.

### How and when it runs
It runs locally and uses **no API tokens**. It hides during the help menu and permission prompts. It runs at session start or resume, then again on:
- a new assistant message
- `/compact` finishing
- a permission-mode change
- a vim-mode toggle
- a change to the command
- a `refreshInterval` tick
- a rate-limit `resets_at` time passing
- a prompt-cache `expires_at` time passing

Updates are debounced by 300 ms. A change to the command skips the debounce. A new trigger cancels a script that is still running.

### Output abilities
- Multiple lines (one per print)
- ANSI colors such as `\033[32m`
- OSC 8 clickable links (iTerm2, Kitty, WezTerm)
- Size to the terminal with the `COLUMNS` and `LINES` env vars, not `stty size`. Leave about 4 columns of margin, subtract twice the padding, and count emoji as 2 columns.

### Available data (grouped)
- **Identity:** `model.id`, `model.display_name`, `version`, `session_id`, `session_name`, `prompt_id`, `transcript_path`, `output_style.name`, `agent.name`
- **Workspace:** `workspace.current_dir` (preferred over `cwd`), `project_dir`, `added_dirs`, `git_worktree`, `repo.host/owner/name`
- **Cost/time:** `cost.total_cost_usd` (a client-side estimate that can differ from your bill and resets on `/clear`), `total_duration_ms`, `total_api_duration_ms`, lines added and removed
- **Context:** `context_window.used_percentage`, `remaining_percentage`, `context_window_size`, totals, `current_usage` breakdown, `exceeds_200k_tokens` (a fixed threshold)
- **Modes:** `fast_mode`, `effort.level`, `thinking.enabled`, `vim.mode`
- **Limits:** `rate_limits.five_hour` and `seven_day` (`used_percentage`, `resets_at`), plus `spend_limit` behind a Claude apps gateway
- **Prompt cache:** `prompt_cache.warm`, `hit_ratio`, `misses`, `ttl`, `expires_at`, `last_miss_cause` and more
- **PR/worktree:** `pr.number/url/review_state/kind` (GitLab MRs map here), `worktree.*`, which is present only in worktree sessions

### Detail notes
- `current_usage` is null before the first response and null or zero right after `/compact`, so treat it as empty.
- Spend-limit dollar fields come from a separate request about every 5 minutes, so they can lag behind the percentage. Read them with fallbacks.
- Prompt-cache stats count only the main conversation, not subagents. The same numbers appear in `/usage`.
- `rate_limits` appears only for Pro, Max and Ultra subscribers (or behind a gateway), and only after the first response.

### Example patterns
Context progress bar, colored git status, cost and duration, multi-line with threshold colors (green under 70%, yellow 70–89%, red 90%+), clickable repo link, rate-limit display, and caching slow git calls. For the cache, use a temp file keyed on `session_id`, not the PID, refreshed every 5 seconds. Examples are given in Bash, Python and Node.

### Windows
Commands run through Git Bash if it is installed, otherwise PowerShell. Use **forward slashes** in paths, because Git Bash eats backslashes and fails silently. You can run PowerShell scripts with `powershell -NoProfile -File ...`.

### Tips & troubleshooting
- Test by piping mock JSON into your script. Keep output short and cache slow work.
- **Blank line?** Check that the script is executable, writes to stdout, and that there are no backslash paths on Windows. Also check `disableAllHooks` and `allowManagedHooksOnly` (only managed status lines run then), and workspace trust (blank until accepted). Use `claude --debug`.
- The script must exit with code 0 and print something. Slow scripts block updates.
- `--` or empty values: fields are null before the first response, so add fallbacks.
- `/context` can read higher than `used_percentage` because it estimates messages since the last response.
- Links don't click: check terminal support (Terminal.app has none), set `FORCE_HYPERLINK=1`, and check SSH or tmux stripping. Use `printf '%b'`.
- Garbled output: simplify the escape codes.
- Notifications share the row (non-fullscreen). If they don't fit, they move below.

> ⚠️ **Source inconsistency flags:** The fetched text has blanks, such as the `padding` default and the `refreshInterval` minimum. The `used_percentage` formula note also looks garbled ("Before v2.1.336 …" is cut off). Check these values on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Status line | Custom bar fed by your shell command | A scoreboard under your game |
| 2 | stdin JSON | Session data piped into your script | A note slipped under the door |
| 3 | stdout | What the script prints, which gets shown | What you shout back |
| 4 | `/statusline` | Generates the script and settings from a description | Asking a friend to build the scoreboard |
| 5 | `statusLine` key | Settings object configuring it | The scoreboard's plug |
| 6 | `type: command` | Run a shell command | "Run this" |
| 7 | `padding` | Extra relative horizontal spacing | Extra cushion on the sides |
| 8 | `refreshInterval` | Timer-based re-runs | An alarm that refreshes it |
| 9 | `hideVimModeIndicator` | Hides the built-in INSERT text | Don't say it twice |
| 10 | Event triggers | Messages, compact, mode changes and more | Things that ring the bell |
| 11 | 300 ms debounce | Batches rapid updates | Wait till everyone stops talking |
| 12 | In-flight cancel | A new trigger kills a running script | Stop the old answer, start new |
| 13 | No token cost | Runs locally | Free to look at |
| 14 | ANSI colors | Escape codes for color | Crayons for text |
| 15 | OSC 8 | Escape sequence for clickable links | Text you can poke |
| 16 | `COLUMNS`/`LINES` | Terminal size env vars | How wide the paper is |
| 17 | `used_percentage` | Pre-computed context use | How full the backpack is |
| 18 | `current_usage` | Per-category token breakdown | What's in each pocket |
| 19 | `exceeds_200k_tokens` | Fixed 200k threshold flag | A "too big" light |
| 20 | `cost.total_cost_usd` | Client-side estimated cost | A guess of the bill |
| 21 | `rate_limits` | 5-hour and 7-day usage windows | How much playtime is left |
| 22 | `spend_limit` | Gateway dollar budget fields | Your allowance meter |
| 23 | `prompt_cache` | Cache warmth, hit ratio, misses | Is the oven still hot? |
| 24 | `last_miss_cause` | Likely reason for a cache miss | Why the oven went cold |
| 25 | `session_id` cache key | Stable per-session temp file name | Your name on your lunchbox |
| 26 | `workspace.repo` | Host/owner/name from origin | The repo's address |
| 27 | `pr.*` | Open PR/MR info | The homework you handed in |
| 28 | `worktree.*` | Worktree session details | Which desk you're at |
| 29 | Workspace trust | Must accept before it runs | Permission to enter the house |
| 30 | `FORCE_HYPERLINK=1` | Forces link-support detection | "Yes, links work here" |
| 31 | `allowManagedHooksOnly` | Only managed status lines allowed | Only the school's scoreboard |
| 32 | Forward slashes on Windows | Avoids Git Bash eating backslashes | Write paths the Bash way |

## Frameworks and mental models

**1. Data pipeline**
```
Claude Code event ─▶ (debounce 300ms) ─▶ your script
   stdin: JSON          stdout: lines ─▶ status row (exit 0 only)
```

**2. Setup path chooser**

| Situation | Route |
|---|---|
| Fast, no scripting | `/statusline <describe>` |
| Full control | Script + `statusLine.command` |
| Tiny display | Inline `jq` command |

**3. Field groups cheat map**

| Want to show | Field |
|---|---|
| Model | `model.display_name` |
| Folder | `workspace.current_dir` |
| Context | `context_window.used_percentage` |
| Cost | `cost.total_cost_usd` |
| Limits | `rate_limits.five_hour.used_percentage` |
| PR | `pr.number`, `pr.review_state` |

**4. Blank status line triage**
```
Trusted folder? → executable? → prints to stdout? → exit 0?
 → Windows slashes? → disableAllHooks / allowManagedHooksOnly? → claude --debug
```

**5. Threshold color rule (example pattern)**

| Context used | Color |
|---|---|
| < 70% | Green |
| 70–89% | Yellow |
| ≥ 90% | Red |

**6. Width budget**
```
max_width = COLUMNS − 4 − (2 × padding);  emoji = 2 columns
```

## Short quotes
1. "The status line runs locally and does not consume API tokens." — *How status lines work*
2. "Claude Code debounces updates at 300ms" — *When the status line updates*
3. "May differ from your actual bill." — *Available data (cost)*
4. "Until you accept the workspace trust dialog, the status line stays blank." — *Workspace trust required*
5. "Terminal.app does not support clickable links" — *OSC 8 links not clickable*

## Q&A
1. **How does the script get data?** As JSON on stdin.
2. **What gets displayed?** Whatever the script prints to stdout, but only if it exits with code 0.
3. **Fastest way to set one up?** `/statusline` followed by a plain-English description.
4. **Does it cost tokens?** No. It runs locally.
5. **Name four update triggers.** A new assistant message, `/compact`, a permission-mode change and a vim toggle. Others include a command change, `refreshInterval`, a rate-limit reset and a cache expiry.
6. **Why set `refreshInterval`?** For time-based data, or to keep it fresh while the session is idle.
7. **How do you size output to the terminal?** Read `COLUMNS`/`LINES` and leave about 4 columns of margin.
8. **Why prefer `workspace.current_dir` over `cwd`?** For consistency with `workspace.project_dir`. Both hold the same value.
9. **Is `total_cost_usd` your real bill?** No. It's a client-side estimate at list price.
10. **When is `rate_limits` present?** For Pro, Max and Ultra subscribers (or behind a gateway), after the first response.
11. **Why can spend dollars disagree with the percentage?** The dollar amounts are fetched separately about every 5 minutes.
12. **What should a cache file be keyed on?** `session_id`, not the process ID.
13. **What's the Windows path gotcha?** Git Bash eats backslashes, so use forward slashes.
14. **Why might `/context` show a higher number?** It adds an estimate for messages since the last API response.
15. **Links appear but aren't clickable. What do you try?** Set `FORCE_HYPERLINK=1`, check SSH or tmux, and use `printf '%b'`.
16. **Which managed settings can hide your status line?** `allowManagedHooksOnly`, and `disableAllHooks` set outside managed settings.
17. **Why is my status line blank in a new folder?** Workspace trust hasn't been accepted.

## Flashcards

| Front | Back |
|---|---|
| Settings key | `statusLine` |
| Type value | `command` |
| Generator command | `/statusline` |
| Input channel | stdin JSON |
| Required exit code | 0 |
| Debounce | 300 ms |
| Timer re-run | `refreshInterval` |
| Hide INSERT text | `hideVimModeIndicator` |
| Context % field | `context_window.used_percentage` |
| Cost field | `cost.total_cost_usd` |
| 5-hour limit | `rate_limits.five_hour.used_percentage` |
| Cache warmth | `prompt_cache.warm` |
| Terminal width | `COLUMNS` env var |
| Margin to leave | ~4 columns |
| Emoji width | 2 columns |
| Clickable link escape | OSC 8 |
| Force links | `FORCE_HYPERLINK=1` |
| Cache file key | `session_id` |
| Windows path rule | Forward slashes |
| Debug logging | `claude --debug` |
| Blank in new folder | Accept workspace trust |
| Null fallback in jq | `// 0` |
| Token cost | None (runs locally) |
