# Fullscreen Rendering — Study Notes

> **Source:** [Fullscreen rendering – Claude Code Docs](https://code.claude.com/docs/en/fullscreen)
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
A research-preview renderer for the CLI. It draws on the terminal's alternate screen buffer (like `htop`) and renders only visible messages, so it removes flicker, keeps memory flat in long chats and adds mouse support. Biggest wins in slow-rendering terminals such as the VS Code terminal, tmux and iTerm2.

### Enabling it
- `/tui fullscreen` saves the `tui` setting and relaunches; `/tui default` goes back to classic; `/tui` alone shows the current renderer.
- The relaunch keeps the on-screen conversation (including rewinds), permission mode, effort, model, tool allow/deny flags, agent and system-prompt-append flags, and Chrome flag.
- It refuses to relaunch if a restriction can't be carried over (e.g. `--system-prompt` replacement, `--tools`, `--setting-sources`, session-only hook/SDK rules).
- Env var alternative: `CLAUDE_CODE_NO_FLICKER=1 claude`.

### Default renderer
A priority list decides: `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1` or `NO_FLICKER=0` → classic; `NO_FLICKER=1` → fullscreen; a previous failed start → classic; iTerm2 `tmux -CC` or SSH into Windows → classic; saved `tui` setting → that; then rules based on feature flags and first-use date (on/after May 6, 2026 → fullscreen). Classic users may see a startup offer at most three times; "Not now" stops it.

### What changes
Input box is pinned at the bottom (a quick tell that it's on). Search moves into the app: Ctrl+O transcript mode, `/` to search, `[` to dump into native scrollback. Selection is in-app and copies on release. Links: Cmd-click (macOS) / Ctrl-click elsewhere.

### Mouse
Click to place cursor, pick suggestions and menu options, toggle multi-selects, change `/config` values, scroll lists and scrollbars, expand collapsed tool output (including `!` shell output), open URLs/file paths. Drag/double/triple-click to select. Copy-on-select can be turned off in `/config`; then Ctrl+Shift+C (or Cmd+C on Kitty-protocol terminals). With a selection, Ctrl+C copies rather than cancels; Shift+arrows extend. UNC network paths are shown as plain text for credential safety. Clicking a file path can open it beside the conversation (git repo, ≥110 columns, not VS Code terminal, v2.1.335+).

### Scrolling
PgUp/PgDn half-screen, Ctrl+Home/Ctrl+End top/bottom, mouse wheel. MacBooks lack a working jump-to-bottom key by default — click the button, wheel down, or rebind `scroll:bottom`. Scrolling up pauses **auto-follow**; a "Jump to bottom" button shows new-message counts. Auto-scroll can be disabled in `/config`.
Wheel speed: `CLAUDE_CODE_SCROLL_SPEED` (0–20, fractions allowed) or the `/scroll-speed` dialog (max 10, saved to `~/.claude/settings.json`). `wheelScrollAccelerationEnabled` controls acceleration. iTerm2 needs "Enable mouse reporting". JetBrains terminal uses its own handling and ignores the speed var; upgrade to 2025.3+.

### Search and review
Ctrl+O toggles transcript mode with less-style keys (`/`, `n`/`N`, `j`/`k`, `g`/`G`, `{`/`}`, Ctrl+U/D, Space/b, `q`). `[` writes the whole conversation to native scrollback; `v` opens it in `$VISUAL`/`$EDITOR`. `/focus` gives a quieter view.

### Other features
`/diff` opens a live diff panel. `/clear` starts fresh; Ctrl+L (or Cmd+K) just redraws.

### tmux
Enable `set -g mouse on`. Don't use with iTerm2 `tmux -CC`. tmux ≤3.6 lacks synchronized output → maybe more flicker.

### Native selection
Mouse capture breaks the terminal's own copy-on-select. Claude copies via pbcopy / wl-copy, xclip, xsel / PowerShell Set-Clipboard, tmux buffer, or OSC 52 over SSH (iTerm2 must allow clipboard access). Hold a bypass key (Shift in most terminals, Option in iTerm2, Fn in Terminal.app) for native selection. `CLAUDE_CODE_DISABLE_MOUSE=1` turns capture off entirely; `CLAUDE_CODE_DISABLE_MOUSE_CLICKS=1` keeps the wheel only.

### Troubleshooting
Stale fragments (often Windows Terminal/ConPTY) → `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT=1`. If fullscreen crashes before a successful start (first frame + 10 s, or clean exit), the next session falls back to classic; after two failures it stays classic until update or `/tui fullscreen`. Counts are per version; `NO_FLICKER=1` sessions aren't counted.

### Research preview
Report issues via `/feedback`. Turn off with `/tui default` or unset the env var; force classic with `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`. `claude attach` background sessions always render fullscreen.

**Flag:** the fetched page has several dropped words/links (e.g. "In , Claude Code always uses the classic renderer…"), and the final paragraph is cut off mid-sentence, so some conditions (which mode always uses classic) are unclear from the capture.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Fullscreen rendering | Alternate renderer that draws only visible content | Only painting what you can see |
| 2 | Classic renderer | Original renderer using native scrollback | The old way of drawing |
| 3 | Alternate screen buffer | Separate terminal screen used by full-screen apps | A second chalkboard |
| 4 | Flicker | Screen flashing during redraws | Lights blinking on and off |
| 5 | Flat memory | Memory doesn't grow with chat length | Backpack stays the same weight |
| 6 | `/tui fullscreen` | Switch and save fullscreen | Flip to the new chalkboard |
| 7 | `/tui default` | Switch back to classic | Flip back |
| 8 | `tui` setting | Saved renderer choice | Remembering which board you like |
| 9 | `CLAUDE_CODE_NO_FLICKER` | Env var forcing fullscreen (1) or classic (0) | A sticky note saying "use the new board" |
| 10 | `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` | Forces classic | "Never use the second board" |
| 11 | Relaunch carry-over | Session state kept on switch | Taking your toys when moving rooms |
| 12 | Startup dialog | Offer to switch, max three times | Asking politely, not forever |
| 13 | Pinned input | Prompt fixed at bottom | Your writing spot doesn't move |
| 14 | Transcript mode | Ctrl+O review view | Reading the whole story book |
| 15 | `[` dump | Write conversation to native scrollback | Copying the story onto the normal page |
| 16 | `/focus` | Quiet view: last prompt, tool summary, answer | Just the highlights |
| 17 | Mouse capture | Claude handles clicks/wheel itself | Claude holds the mouse |
| 18 | Copy on select | Auto-copy when you release mouse | Picking up text copies it |
| 19 | Native selection bypass key | Hold Shift/Option/Fn to let terminal select | Asking the terminal to hold the mouse instead |
| 20 | Auto-follow | View tracks newest output | Eyes following the newest words |
| 21 | Jump to bottom button | Resume auto-follow; shows new count | "3 new messages – come see!" |
| 22 | `CLAUDE_CODE_SCROLL_SPEED` | Wheel multiplier up to 20 | How far one wheel click goes |
| 23 | `/scroll-speed` | Interactive speed dialog, max 10 | A dial to test the speed |
| 24 | `wheelScrollAccelerationEnabled` | Speed up fast spins | Spin fast, go further |
| 25 | OSC 52 | Escape sequence to set clipboard over SSH | Sending copied text by secret mail |
| 26 | `CLAUDE_CODE_DISABLE_MOUSE` | Turn off mouse capture | Give the mouse back to the terminal |
| 27 | `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | Keep wheel, ignore clicks | Scroll yes, click no |
| 28 | `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT` | Repaint every cell each frame | Redraw the whole picture to remove smudges |
| 29 | Failed-start fallback | Classic after a crash before successful start | If the new board broke, use the old one |
| 30 | `tmux -CC` | iTerm2 tmux integration; incompatible | A setup where the new board won't work |

## Frameworks and mental models

**1. Which renderer do I get? (top match wins)**
```
DISABLE_ALT_SCREEN=1 or NO_FLICKER=0 → classic
NO_FLICKER=1 → fullscreen
earlier failed start → classic
iTerm2 tmux -CC / SSH to Windows → classic
saved tui setting → that
feature-flag & first-use rules → fullscreen or classic
else → classic
```

**2. Before vs now**

| Task | Classic | Fullscreen |
|---|---|---|
| Find text | Cmd+F / tmux | Ctrl+O then `/` (or `[`) |
| Copy | Terminal drag | In-app, copies on release |
| Open link | Cmd-click | Cmd-click / Ctrl-click |

**3. Mouse dial**

| Setting | Wheel | Clicks | Native select |
|---|---|---|---|
| Default | ✔ | ✔ | Hold bypass key |
| `DISABLE_MOUSE_CLICKS=1` | ✔ | ✘ | Hold bypass key |
| `DISABLE_MOUSE=1` | ✘ (keys only) | ✘ | ✔ |

**4. Clipboard path**
```
local macOS → pbcopy | Linux → wl-copy/xclip/xsel | Windows/WSL → Set-Clipboard
tmux → also paste buffer | SSH → OSC 52
```

**5. Failed-start ladder**
```
1 failure → classic next time, retries fullscreen after
2 failures → classic until update or /tui fullscreen
success (frame + 10 s or clean exit) → counter reset
```

**6. Symptom → fix**

| Symptom | Fix |
|---|---|
| Leftover fragments | `ALT_SCREEN_FULL_REPAINT=1` |
| Wheel dead in iTerm2 | Enable mouse reporting |
| Wheel slow | `CLAUDE_CODE_SCROLL_SPEED` / `/scroll-speed` |
| Garbled screen | Ctrl+L |
| tmux flicker | Upgrade tmux or run outside |

## Short quotes
1. "only renders messages that are currently visible" — *Intro*
2. "If the input doesn't move while Claude is working, fullscreen rendering is active." — *What changes*
3. "Scrolling up pauses auto-follow so new output doesn't pull you back to the bottom." — *Auto-follow*
4. "Mouse capture is the most common friction point, especially over SSH or inside tmux." — *Keep native text selection*
5. "Fullscreen rendering is a research preview feature." — *Research preview*

## Q&A
1. **What problems does fullscreen solve?** Flicker, scroll jumps, growing memory; it also adds mouse support.
2. **How do you switch on/off?** `/tui fullscreen` / `/tui default`; `/tui` shows the current one.
3. **Env var to enable?** `CLAUDE_CODE_NO_FLICKER=1`.
4. **What does a relaunch preserve?** Visible conversation, permission mode, effort, model, tool/agent/system-prompt-append and Chrome flags.
5. **When does it refuse to relaunch?** When restrictions like `--system-prompt`, `--tools`, `--setting-sources` or session-only rules can't be passed on.
6. **How do you search the chat?** Ctrl+O, then `/`; `n`/`N` for matches.
7. **How do you use Cmd+F on the conversation?** Ctrl+O then `[` to write it to native scrollback.
8. **How do you copy text?** Select with the mouse; it copies on release (or Ctrl+Shift+C if copy-on-select is off).
9. **Why doesn't Ctrl+End work on a MacBook?** The key combo doesn't reach Claude Code; click the button, wheel down, or rebind `scroll:bottom`.
10. **How to fix slow wheel scrolling?** Set `CLAUDE_CODE_SCROLL_SPEED` or use `/scroll-speed`.
11. **Why is iTerm2 `tmux -CC` a problem?** Alternate screen and mouse tracking break there.
12. **How do you keep native text selection always?** `CLAUDE_CODE_DISABLE_MOUSE=1`.
13. **What fixes leftover text fragments on Windows Terminal?** `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT=1`.
14. **What counts as a successful start?** First frame drawn, then 10 s up or a clean exit.
15. **How do you force classic regardless of settings?** `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`.
16. **Why are UNC paths not clickable?** Opening them could leak Windows credentials.

## Flashcards

| Front | Back |
|---|---|
| Enable fullscreen | `/tui fullscreen` |
| Back to classic | `/tui default` |
| Show current renderer | `/tui` |
| Env var for fullscreen | `CLAUDE_CODE_NO_FLICKER=1` |
| Force classic | `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1` |
| Transcript mode | Ctrl+O |
| Search in transcript | `/` |
| Dump to scrollback | `[` |
| Open in editor | `v` |
| Half-page scroll | PgUp / PgDn |
| Jump to latest | Ctrl+End |
| Redraw screen | Ctrl+L |
| Scroll multiplier var | `CLAUDE_CODE_SCROLL_SPEED` (≤20) |
| `/scroll-speed` max | 10 |
| tmux mouse config | `set -g mouse on` |
| Disable mouse capture | `CLAUDE_CODE_DISABLE_MOUSE=1` |
| Wheel only, no clicks | `CLAUDE_CODE_DISABLE_MOUSE_CLICKS=1` |
| Full repaint var | `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT=1` |
| SSH clipboard method | OSC 52 |
| Bypass key in iTerm2 | Option |
| Quiet view | `/focus` |
| Startup offer limit | Three launches |
