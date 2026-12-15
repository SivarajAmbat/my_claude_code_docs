# Configure Your Terminal for Claude Code — Study Notes

> **Source:** [Configure your terminal for Claude Code – Claude Code Docs](https://code.claude.com/docs/en/terminal-config)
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

### Purpose
Claude Code works in any terminal without setup. This page is a symptom-based fix list for when the terminal isn't sending the right signals. It covers newlines, macOS Option keys, alerts, tmux, Windows Backspace, flicker, themes, pasting and Vim mode. Remapping Claude Code's own keys is covered on the keybindings page instead.

### Multiline prompts
Enter submits. **Ctrl+J** or **`\` then Enter** adds a newline in every terminal. Shift+Enter support varies:
- Works out of the box: Ghostty, Kitty, iTerm2, WezTerm, Warp, and Windows Terminal 1.25+. Other kitty-keyboard-protocol terminals (foot, Alacritty 0.16+) work from v2.1.269.
- Run `/terminal-setup` once: VS Code, Cursor, Devin Desktop, older Alacritty and Zed.
- Not available: gnome-terminal, older Windows Terminal and JetBrains IDEs.

`/terminal-setup` writes a keybinding and leaves existing bindings alone. Run it in the host terminal, not inside tmux or screen. In VS Code-family editors it also turns off `terminal.integrated.gpuAcceleration` (to prevent garbled text; set it back to `"auto"` to undo) and adjusts scroll sensitivity. In Zed it backs up `keymap.json` and merges the binding. If it can't do that safely, it prints the block for you to add, and symlinked keymaps need manual edits. You can swap Enter and Shift+Enter via the `chat:newline` / `chat:submit` keybinding actions.

### macOS Option key
Shortcuts like Option+Enter or Option+P (switch model) need the terminal to send Option as Meta:
- **Apple Terminal:** Profiles → Keyboard → "Use Option as Meta Key". `/terminal-setup` sets this only on macOS 26 and earlier, and also turns off the audible bell, except in screen-reader mode.
- **iTerm2:** set the Left and Right Option keys to "Esc+". `/terminal-setup` also allows clipboard access for `/copy`. Restart iTerm2 afterwards.
- **Others:** look for an Option-as-Alt/Meta setting.

### Bells and notifications
A notification fires when Claude finishes or waits for permission while you seem to be away.
- Ghostty, Kitty and iTerm2 get desktop notifications (iTerm2 needs its alert settings turned on).
- Apple Terminal may get a silent bell.
- Other terminals get nothing.

Set `"preferredNotifChannel": "terminal_bell"` to always send a bell. Keep it at `"auto"` for desktop notifications over SSH (v2.1.326+). In iTerm2, enable Notification Center Alerts and escape-sequence alerts. A **Notification hook** can play a sound in any terminal (for example `afplay` on macOS), and it runs alongside the built-in alert.

### Session status (OSC 7501)
Terminals that implement the OSC 7501 Program Status Protocol can show whether a session is working, waiting or done, with nothing to enable. If it doesn't show:
- check you're on v2.1.295+
- run outside tmux
- attach background sessions (v2.1.326+, or `claude respawn <id>`)
- unset `CLAUDE_CODE_DISABLE_TERMINAL_TITLE`

In such terminals, the status glyph in the tab title is omitted.

### tmux
By default inside tmux, Shift+Enter submits and notifications don't reach the outer terminal. Add `allow-passthrough on`, `focus-events on`, `extended-keys on` and `terminal-features 'xterm*:extkeys'` to `~/.tmux.conf`, then run `tmux source-file`. Detach, re-attach and restart Claude Code. Notifications only come from a visible pane. tmux older than 3.3 has no `allow-passthrough`.

### Windows Backspace
On Windows, a certain Backspace byte is read as Ctrl+Backspace (word delete). If every Backspace deletes a word, set the relevant environment variable so it erases one character.

### Theme
`/theme` or `/config` picks a theme. `auto` follows the terminal's light or dark background. Claude Code does not change the terminal's own colors.
**Custom themes** are JSON files in `~/.claude/themes/`. The file name is the slug, stored as `custom:<slug>`. Fields:
- `name`
- `base` — one of dark, light, dark/light-daltonized, dark/light-ansi; defaults to dark
- `overrides` — token → `#rrggbb` or `ansi:<name>`

Unknown or invalid values are ignored. Files hot-reload, but restart once if the folder was new. You can create a theme via "New custom theme…" and edit it with Ctrl+E.

### Fullscreen rendering
If the screen flickers or the scroll position jumps, switch with `/tui fullscreen` (saved as a preference) or set `CLAUDE_CODE_NO_FLICKER=1` (shell, PowerShell or settings `env`). In fullscreen, scrolling happens inside Claude Code, not in the terminal's scrollback. The note about some sessions always being plain text is incomplete in the source.

### Other items
- **Response width:** a setting can wrap prose at N columns in wide terminals. The setting name is missing in the fetched text.
- **Pasting:** pastes over 800 characters or more than 3 lines collapse to `[Pasted text #N +X lines]` but are still sent in full. For huge content, save it to a file and reference that, because the VS Code terminal can drop characters. Claude sees pasted text marked as pasted. Deleting into a placeholder removes all of it, and you can restore it with a yank. Paste content is cached in `~/.claude/paste-cache/` for history recall. Expired caches mean the placeholder is removed, or the submission is cancelled for shell or slash commands, or when the prompt would end up empty.
- **Vim mode:** turn it on via `/config` → Editor mode or in settings. It supports a subset of motions. Vim motions can't be remapped. Enter still submits in INSERT mode, so use Ctrl+J for a newline.

> ⚠️ **Source inconsistency flags:** The fetched text drops several values: the Backspace byte and env-var name, the response-width setting key, the paste-cache retention period, the vim settings key and the NORMAL-mode newline key. It also lists Option+Enter as a newline while saying elsewhere that Ctrl+J and `\`+Enter are the universal methods. Check these on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Symptom-first page | Fixes organized by what's broken | Find your owie, get the bandage |
| 2 | Ctrl+J | Universal newline in the prompt | The always-works new-line button |
| 3 | `\` + Enter | Alternative universal newline | Say "wait" then Enter |
| 4 | Shift+Enter | Newline where the terminal supports it | Works in some houses |
| 5 | Kitty keyboard protocol | Richer key reporting standard | A clearer way for keys to talk |
| 6 | `/terminal-setup` | Installs keybindings and settings in the host terminal | A handyman visit |
| 7 | GPU acceleration off | Prevents garbled text in VS Code | Slower but cleaner drawing |
| 8 | Zed keymap backup | `.bak` copy before merging | Photocopy before editing |
| 9 | `chat:newline` / `chat:submit` | Keybinding actions to swap Enter behavior | Switching which button does what |
| 10 | Option as Meta | macOS setting so Option acts as a modifier | Teaching Option to talk |
| 11 | iTerm2 "Esc+" | Option-key mode in iTerm2 | iTerm's version of Meta |
| 12 | Clipboard access | iTerm2 setting for `/copy` | Letting Claude use your clipboard |
| 13 | Notification event | Fired when done or waiting while you're away | A tap on the shoulder |
| 14 | `preferredNotifChannel` | Chooses the alert channel | How you want to be tapped |
| 15 | `terminal_bell` | Always send the bell character | Ding! |
| 16 | `auto` channel | Default; desktop notifications where possible | Let Claude choose |
| 17 | Notification hook | Run a command or sound on notify | Your own doorbell tune |
| 18 | OSC 7501 | Program-status protocol for tabs | A traffic light on the tab |
| 19 | `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | Disables title and status reporting | Turn off the traffic light |
| 20 | `allow-passthrough` | tmux lets escape sequences through | Open the door for messages |
| 21 | `extended-keys` | tmux passes modified keys | Let Shift+Enter through |
| 22 | `focus-events` | tmux reports focus | Knowing if you're looking |
| 23 | Backspace byte | Windows reads it as word delete | A key with two meanings |
| 24 | `/theme` | Picks the Claude Code color theme | Choosing crayons |
| 25 | `auto` theme | Follows light/dark background | Day/night mode |
| 26 | Custom theme JSON | `~/.claude/themes/<slug>.json` | Your own crayon box |
| 27 | `base` preset | Starting theme for overrides | The coloring book you start with |
| 28 | `overrides` | Token → color map | Recoloring parts |
| 29 | `ansi:<name>` | Use a standard ANSI color | Named crayon |
| 30 | `/tui fullscreen` | Switch renderer to stop flicker | Full-screen TV mode |
| 31 | `CLAUDE_CODE_NO_FLICKER=1` | Env var to enable fullscreen | A no-flicker switch |
| 32 | Paste placeholder | Collapses large pastes | A box label for a big pile |
| 33 | `~/.claude/paste-cache/` | Stores paste content for recall | The storage closet |
| 34 | Vim editor mode | Vim keys in the prompt | Typing like a wizard |

## Frameworks and mental models

**1. Newline decision tree**
```
Need a newline?
 ├─ Any terminal ──▶ Ctrl+J  or  \ + Enter
 └─ Want Shift+Enter?
      ├─ Ghostty/Kitty/iTerm2/WezTerm/Warp/WT≥1.25 ─▶ works
      ├─ VS Code/Cursor/Zed/old Alacritty ─▶ /terminal-setup
      └─ gnome-terminal/old WT/JetBrains ─▶ not available
```

**2. Symptom → fix**

| Symptom | Fix |
|---|---|
| Shift+Enter submits | `/terminal-setup` or tmux extkeys |
| Option shortcuts dead | Option-as-Meta / Esc+ |
| No alert | `preferredNotifChannel` or Notification hook |
| Flicker | `/tui fullscreen` |
| Backspace deletes word | Set the Backspace env var |
| Want Vim keys | `/config` → Editor mode |

**3. Notification ladder**
```
auto (desktop where supported) → terminal_bell (always ding) → Notification hook (custom sound/command)
```

**4. tmux checklist**

| Line | Enables |
|---|---|
| `allow-passthrough on` | Notifications to the outer terminal |
| `focus-events on` | Away detection |
| `extended-keys on` + `extkeys` | Shift+Enter |
| Then | source-file, detach/attach, restart Claude |

**5. Theme layering**
```
base preset (dark) ─▶ overrides {token: color} ─▶ custom:<slug> preference
```

**6. Paste handling**
```
>800 chars or >3 lines → [Pasted text #N] → full content sent
Huge? → write to file, reference path
```

## Short quotes
1. "Claude Code works in any terminal without configuration." — *intro*
2. "Both work in every terminal with no setup." — *Enter multiline prompts*
3. "Hooks run alongside the built-in notification rather than replacing it" — *Play a sound with a Notification hook*
4. "Claude Code does not control the terminal's own color scheme" — *Match the color theme*
5. "Pressing Enter still submits your prompt in INSERT mode, unlike standard Vim." — *Edit prompts with Vim keybindings*

## Q&A
1. **What are the two universal newline methods?** Ctrl+J, and `\` followed by Enter.
2. **Which terminals need `/terminal-setup` for Shift+Enter?** VS Code, Cursor, Devin Desktop, Alacritty before 0.16, and Zed.
3. **Why not run `/terminal-setup` inside tmux?** It has to write to the host terminal's config.
4. **What else does it change in VS Code?** It turns GPU acceleration off and adjusts mouse-wheel scroll sensitivity.
5. **How does Zed get updated safely?** It backs up `keymap.json`, merges the binding and verifies the result. If that fails, it prints the block for you.
6. **Why do Option shortcuts fail on macOS?** Most terminals don't send Option as Meta by default.
7. **iTerm2 Option setting?** Set the Left and Right Option keys to "Esc+".
8. **When does a notification fire?** When Claude finishes or waits for permission while you seem to be away.
9. **How do you force a bell everywhere?** `"preferredNotifChannel": "terminal_bell"`.
10. **Do Notification hooks replace the built-in alert?** No. They run alongside it.
11. **What does OSC 7501 give you?** Per-session working, waiting or done status in your terminal.
12. **Which tmux lines enable Shift+Enter?** `extended-keys on` and `terminal-features 'xterm*:extkeys'`.
13. **Where do custom themes live, and how are they named?** In `~/.claude/themes/<slug>.json`, stored as `custom:<slug>`.
14. **What happens to an invalid color token?** It's ignored.
15. **How do you stop flicker?** `/tui fullscreen` or `CLAUDE_CODE_NO_FLICKER=1`.
16. **What happens with a big paste?** It collapses to a placeholder and is still sent in full. For very large content, use a file.
17. **In Vim mode, how do you add a newline in INSERT mode?** Ctrl+J, because Enter submits.

## Flashcards

| Front | Back |
|---|---|
| Universal newline | Ctrl+J |
| Alt universal newline | `\` + Enter |
| Shift+Enter installer | `/terminal-setup` |
| Swap Enter behavior | `chat:newline` / `chat:submit` |
| macOS Option fix | Use Option as Meta Key |
| iTerm2 Option value | Esc+ |
| Always-ding setting | `preferredNotifChannel: terminal_bell` |
| Default channel | `auto` |
| Custom alert sound | Notification hook |
| Tab status protocol | OSC 7501 |
| Disable title/status | `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` |
| tmux notifications | `allow-passthrough on` |
| tmux Shift+Enter | `extended-keys on` + extkeys |
| Apply tmux config | `tmux source-file ~/.tmux.conf` |
| Theme command | `/theme` |
| Custom theme folder | `~/.claude/themes/` |
| Theme fields | name, base, overrides |
| Default base | dark |
| Edit custom theme | Ctrl+E in `/theme` |
| Fullscreen command | `/tui fullscreen` |
| No-flicker env | `CLAUDE_CODE_NO_FLICKER=1` |
| Paste collapse threshold | >800 chars or >3 lines |
| Paste cache dir | `~/.claude/paste-cache/` |
| Vim toggle | `/config` → Editor mode |
