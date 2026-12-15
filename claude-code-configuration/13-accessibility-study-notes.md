# Use Claude Code with a Screen Reader (Accessibility) — Study Notes

> **Source:** [Use Claude Code with a screen reader – Claude Code Docs](https://code.claude.com/docs/en/accessibility)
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

### What screen reader mode is
Claude Code has an opt-in screen reader mode. It swaps the visual terminal UI (boxes, spinners, in-place redraws) for plain, linear, labeled text that VoiceOver, NVDA and similar tools read top to bottom. You can chat, approve permissions and review diffs fully by ear. Other options cover magnifiers, reduced motion and colorblind themes.

> ⚠️ **Source inconsistency:** the intro paragraph of the captured page has missing words (setting names and links dropped mid-sentence, e.g. around `CLAUDE_CODE_ACCESSIBILITY` / `prefersReducedMotion` and the VS Code sentence). The meaning is recoverable from the settings table further down.

### Turn it on
Three ways, by how often you need it:
- **One session:** `claude --ax-screen-reader`
- **One shell:** `export CLAUDE_AX_SCREEN_READER=1` (PowerShell: `$env:CLAUDE_AX_SCREEN_READER = "1"`); add to your shell profile to persist.
- **Every session:** `"axScreenReader": true` in user settings (works in any terminal, VS Code's included).

Precedence: flag > env var > setting. Over SSH, configure the **remote** machine. The first line printed confirms the source, e.g. `[Screen Reader Mode: on via flag]`.

### Project settings can't turn it on
`axScreenReader` and `CLAUDE_AX_SCREEN_READER` in `.claude/settings.json` or `.claude/settings.local.json` are ignored. If a project asks for it, you get a startup line saying the mode is off because project settings can't enable it. Fix: use the flag, the shell variable or user settings. To silence the line without using the mode, set `"axScreenReader": false` in user settings or remove the keys from the project.

### Turn it off
Undo whatever turned it on. Setting `CLAUDE_AX_SCREEN_READER` (to 0) forces the mode off even if the setting is true.

### Accessibility settings (themed)
- Screen reader: `--ax-screen-reader`, `CLAUDE_AX_SCREEN_READER`, `axScreenReader`
- Timing: `CLAUDE_AX_STARTUP_QUIET_MS` (pause before first prompt, v2.1.217+), `CLAUDE_AX_PREPARK_MS` (cursor hold before writing a line, v2.1.233+)
- Magnifiers: `CLAUDE_CODE_ACCESSIBILITY=1` keeps a real terminal cursor visible that follows the caret and (v2.1.218+) highlighted menu rows
- Motion: `prefersReducedMotion`
- Color: `theme` with `dark-daltonized` / `light-daltonized`, or `/theme`
- Alerts: `preferredNotifChannel: "terminal_bell"` outside screen reader mode

### What your screen reader hears
Flat text: no box-drawing chrome, no color-only cues, no redraws of unchanged content, static spinners. Tables in replies become "Header: value" sentences. Diffs read line by line with `+`/`-`. Everything stays in scrollback. After the startup line, there's a 3-second pause (any key skips it). Each message starts with a searchable label: `you:`, `claude:`, `thinking:`, `tool:`, `tool error:`, `error:`, `warning:`, `Permission Required:`, `Cost:`.

Typing: the cursor stays on the input caret; only changed characters are written, so only those are echoed. Word/line deletions (Ctrl+W, Alt+D, Ctrl+U, Ctrl+K etc.) announce the deleted text. Cycling Shift+Tab announces the new permission mode once.

### Read earlier output without losing your place
Claude Code moves the cursor back to the prompt whenever it writes. Stop your reader from following the cursor — in NVDA, toggle with NVDA+6.

### Jump between turns
OSC 133 markers let the terminal's jump-to-prompt key move between turns: iTerm2 Cmd+Shift+Up; VS Code Ctrl+Up / Cmd+Up; Windows Terminal needs a `scrollToMark` binding. macOS Terminal ignores them; WezTerm doesn't get them — search for `you:` instead.

### Answer menus and prompts
Arrow-key menus become numbered lists followed by a "Select with numbers" prompt. Type a number + Enter; Escape cancels where offered; an invalid number repeats the valid range. Sliders become numbered lists too, and yes/no prompts take a typed answer.

### Hear when Claude needs you
The terminal bell rings when a reply finishes, a prompt needs an answer, or a tool that ran over 5 seconds finishes. Silence it in your terminal's settings.

### Known limitations
Not auto-enabled when a reader runs; mode changes via commands like `/plan` aren't announced; `claude attach` / agent view use the alternate screen (no scrollback; exit with Left Arrow on empty prompt or Ctrl+Z); costs only at exit; `-p` mode unchanged (already plain text).

### Report an issue
File an issue naming your assistive tech in the title, with OS, terminal and AT name/version.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Screen reader mode | Opt-in output mode of flat, labeled, linear text | Claude reads you a story instead of showing pictures |
| 2 | `--ax-screen-reader` | CLI flag enabling the mode for one session | A one-day pass |
| 3 | `CLAUDE_AX_SCREEN_READER` | Env var enabling (1) or forcing off (0) the mode per shell | A switch on this one room's wall |
| 4 | `axScreenReader` | User setting enabling the mode everywhere | A switch for the whole house |
| 5 | Precedence order | Flag beats env var beats setting | The loudest voice wins |
| 6 | Confirmation line | First output line naming how the mode was enabled | Claude says "I'm on because you asked this way" |
| 7 | Project-settings block | Project/local settings can't turn the mode on | A guest can't rewire your house |
| 8 | SSH rule | Configure the machine where Claude Code runs | Set the switch where the lamp is |
| 9 | `CLAUDE_AX_STARTUP_QUIET_MS` | Pause before the first prompt (default 3000 ms) | Waiting until your friend finishes talking |
| 10 | `CLAUDE_AX_PREPARK_MS` | Cursor hold before writing a changed line | Holding still before writing |
| 11 | `CLAUDE_CODE_ACCESSIBILITY` | Keeps a visible native cursor for magnifiers | A flashlight that shows where you are |
| 12 | `prefersReducedMotion` | Reduces spinners and animations | Stop the wiggly stuff |
| 13 | Daltonized themes | Colorblind-friendly color schemes | Colors everyone can tell apart |
| 14 | `/theme` | In-session command to pick a theme | The paint picker |
| 15 | `preferredNotifChannel` | `terminal_bell` gives a bell outside SR mode | A doorbell when Claude needs you |
| 16 | Message labels | Prefixes like `you:` and `claude:` | Name tags on every speaker |
| 17 | `Permission Required:` label | Marks a pending permission prompt | "Mom, can I?" sign |
| 18 | Table linearization | Tables read as "Header: value" sentences | Turning a grid into a sentence |
| 19 | Plain-text diffs | Added/removed lines with `+`/`-` | Plus means new, minus means gone |
| 20 | Scrollback | Terminal history kept for re-reading | A diary you can flip back through |
| 21 | Caret tracking | Cursor stays on input; only changes are echoed | Only hearing the letters you type |
| 22 | Deletion announcements | Deleted word/line text is spoken | Claude tells you what you erased |
| 23 | Permission mode announcement | Shift+Tab cycles are spoken once | "Now in plan mode!" |
| 24 | Cursor following (NVDA+6) | Toggles review cursor tracking | Stop the reader running back to the door |
| 25 | OSC 133 markers | Shell-integration markers at turn boundaries | Bookmarks between chapters |
| 26 | Numbered menus | Arrow menus become numbered choices | Pick door number 2 |
| 27 | Terminal bell | Alert when reply ends, prompt waits, or long tool ends | A ding when dinner's ready |
| 28 | Alternate screen | Fullscreen view without scrollback (attach/agent view) | A room with no memory |
| 29 | `-p` mode | Non-interactive plain output; unaffected | Already a plain story |
| 30 | Issue report | Include OS, terminal, AT name and version | Tell the doctor exactly what hurts |

## Frameworks and mental models

**1. Pick your enable method**

| How often? | Method |
|---|---|
| Just now | `--ax-screen-reader` |
| This shell / profile | `CLAUDE_AX_SCREEN_READER=1` |
| Always | `"axScreenReader": true` (user settings) |

**2. Precedence ladder**
```
--ax-screen-reader  (highest)
   ↓
CLAUDE_AX_SCREEN_READER  (1 = on, 0 = force off)
   ↓
axScreenReader (user settings)
   ✗ project/local settings — ignored
```

**3. Need → option matcher**

| Need | Option |
|---|---|
| Screen reader | Screen reader mode |
| Magnifier | `CLAUDE_CODE_ACCESSIBILITY=1` |
| Motion sensitivity | `prefersReducedMotion` |
| Color vision | daltonized `theme` |
| Alert when waiting | bell (`terminal_bell`) |

**4. Navigating the transcript**
```
Lost place?     → stop cursor following (NVDA+6)
Jump turns?     → terminal jump-to-prompt (OSC 133)
No markers?     → search scrollback for "you:"
Find a section? → search a label (tool:, error:, ...)
```

**5. Startup troubleshooting:** "project settings can't turn it on" → enable via flag/env/user settings, or set `axScreenReader: false` in user settings to hide the line.

**6. Bell triggers:** reply done · prompt waiting · tool > 5 s finished.

## Short quotes
1. "replaces its visual terminal interface with plain, linear text" — *intro*
2. "Screen reader mode is opt-in." — *intro*
3. "Claude Code leaves everything it prints in your terminal's scrollback" — *What your screen reader hears*
4. "Screen reader mode doesn't turn on automatically when a screen reader is running." — *Known limitations*

## Q&A
1. **What does screen reader mode change?** It replaces boxes, animations and redraws with linear, labeled text.
2. **Is it on by default?** No, it's opt-in.
3. **Three ways to enable it?** The flag, the env var, or the `axScreenReader` user setting.
4. **Which wins if several are set?** Flag, then env var, then setting.
5. **Why doesn't my project's settings file enable it?** Project and local settings are deliberately ignored for this.
6. **Using SSH — where do I set it?** On the remote machine running Claude Code.
7. **How do I confirm it's on?** Check the first line, e.g. `[Screen Reader Mode: on via env]`.
8. **How do I force it off despite a user setting?** Set `CLAUDE_AX_SCREEN_READER` to 0.
9. **How are tables read?** As "Header: value" sentences.
10. **How are diffs read?** Line by line with `+`/`-`.
11. **Why does my reader jump back to the prompt?** It follows the cursor; disable following (NVDA+6).
12. **How do I jump between turns?** The terminal's jump-to-prompt key via OSC 133, or search `you:`.
13. **How do I answer a menu?** Type the option number and press Enter.
14. **When does the bell ring?** Reply finished, prompt waiting, or a >5 s tool completed.
15. **What helps magnifier users?** `CLAUDE_CODE_ACCESSIBILITY=1`.
16. **How do I get colorblind-friendly colors?** `dark-daltonized` / `light-daltonized` via `theme` or `/theme`.
17. **Is `/plan` announced?** No — command-driven mode changes aren't announced (Shift+Tab is).
18. **How do I exit an attached session?** Left Arrow on an empty prompt, or Ctrl+Z if a dialog has focus.

## Flashcards

| Front | Back |
|---|---|
| One-session flag | `claude --ax-screen-reader` |
| Shell env var | `CLAUDE_AX_SCREEN_READER=1` |
| User setting | `"axScreenReader": true` |
| Precedence | flag > env > setting |
| Project settings effect | Ignored |
| Force off | `CLAUDE_AX_SCREEN_READER=0` |
| Startup pause | 3 s; `CLAUDE_AX_STARTUP_QUIET_MS` |
| Skip pause | Press any key |
| Magnifier cursor | `CLAUDE_CODE_ACCESSIBILITY=1` |
| Fewer animations | `prefersReducedMotion` |
| Colorblind themes | `dark-daltonized`, `light-daltonized` |
| Bell outside SR mode | `preferredNotifChannel: "terminal_bell"` |
| Your messages label | `you:` |
| Permission label | `Permission Required:` |
| Cost label | `Cost:` (at exit) |
| NVDA follow toggle | NVDA+6 |
| Turn markers | OSC 133 |
| iTerm2 jump | Cmd+Shift+Up |
| Windows Terminal jump | Bind `scrollToMark` |
| No markers in | macOS Terminal, WezTerm |
| Menus become | Numbered lists |
| Bell tool threshold | > 5 seconds |
| `-p` mode | Unchanged, already plain |
| Leave attach view | Left Arrow on empty prompt / Ctrl+Z |
| Min version for env screen reader var | v2.1.181 (per env-vars page) |
