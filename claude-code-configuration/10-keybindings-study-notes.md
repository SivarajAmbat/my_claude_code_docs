# Customize Keyboard Shortcuts (Keybindings) — Study Notes

> **Source:** [Customize keyboard shortcuts – Claude Code Docs](https://code.claude.com/docs/en/keybindings)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail and the full action tables.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Configuration file
Run `/keybindings` to create or open `~/.claude/keybindings.json`. The file is an object with optional `$schema` (for editor autocomplete) and `$docs` fields plus a `bindings` array. Each entry names a `context` and maps keystrokes to actions. Edits are picked up live — no restart.

### Contexts
A context is the part of the UI where a binding is active. Examples: `Global`, `Chat`, `Autocomplete`, `Confirmation`, `PermissionPrompt`, `Transcript`, `HistorySearch`, `Task`, `Select`, `Settings`, `Plugin`, `DiffDialog`, `DiffPanel`, `ModelPicker`, `EffortSlider`, `Footer`, `MessageSelector`, `Agents`, `Scroll`, plus mod-related contexts (`AbovePrompt*`, `Pane`, `PaneField`). An old `Doctor` context was removed in v2.1.205.

### Actions
Actions are named `namespace:action` (e.g. `chat:submit`, `app:toggleTodos`). Highlights by group:
- **App (Global):** `app:interrupt` Ctrl+C, `app:exit` Ctrl+D (double press), `app:toggleTodos` Ctrl+T, `app:toggleTranscript` Ctrl+O.
- **History:** Ctrl+R search, Up/Down to walk history.
- **Chat:** Enter submit, Ctrl+J newline, Shift+Tab cycle permission mode, Meta+P model picker, Meta+O fast mode, Meta+T thinking, Ctrl+G external editor, Ctrl+S stash, Ctrl+V paste image (Alt+V on Windows/WSL), Ctrl+L redraw, Ctrl+X Ctrl+K stop background agents, `chat:queueSubmit` (Ctrl+X Enter), `chat:sendNow` (Ctrl+Enter / Ctrl+X Ctrl+S). `command:<name>` lets any key run a slash command.
- **Confirmation / Permission:** Enter/Escape yes/no, Space toggle; report-unwanted and allow-blocked chords on Ctrl+X.
- **Task:** Ctrl+B backgrounds the running task.
- **Select / lists:** Down/J/Ctrl+N, Up/K/Ctrl+P, Home/End, PageUp/PageDown.
- **Others:** transcript, autocomplete, footer, diff viewer/panel, model picker and effort slider, plugin dialog, above-prompt band and panes, settings, agent view, voice (`voice:pushToTalk` = Space), and scroll/selection in fullscreen.

Several actions are kept only so old files stay valid (e.g. `confirm:previousField`, `permission:toggleDebug`, `footer:dismiss` do nothing).

### Keystroke syntax
- Modifiers joined with `+`: `ctrl`, `shift`, `alt`/`opt`/`meta`, `cmd`/`super`/`win`. `cmd` only works in terminals that report Super (Kitty protocol etc.), so prefer `ctrl`/`meta`.
- Key names are case-insensitive; use `shift+k` for capital K.
- Non-US layouts: write Ctrl shortcuts with Latin letters; matching depends on layout type and terminal support.
- **Chords:** space-separated keystrokes, each within 3 seconds.
- Special keys: `escape`, `enter`, `tab`, `space`, arrows, `pageup`, `home`, `backspace`, `wheelup`, etc.

### Unbinding
Set an action to `null`. To reuse a chord prefix (like `ctrl+x`) as a single key, you must null every chord using that prefix in every context that defines one.

### Reserved and conflicting keys
Not rebindable: Ctrl+C, Ctrl+D, Ctrl+M (=Enter), Ctrl+[ (=Escape), Ctrl+I (=Tab), Ctrl+H (backspace byte), Caps Lock. Watch for clashes with tmux (Ctrl+B), GNU screen (Ctrl+A) and Unix suspend (Ctrl+Z).

### Text fields and vim mode
In a dialog text field, plain printable keys type instead of firing bindings; non-printing keys, modified keys and chord continuations still fire. Vim mode is independent: it handles text editing, keybindings handle component actions. Escape in vim goes to NORMAL rather than `chat:cancel`; vim keys can't be remapped here (use `vimInsertModeRemaps`). Binding e.g. `ctrl+q` to `select:cancel` lets you cancel a question in one press.

### Validation
Problems (bad JSON, misspelled modifiers, a space next to `+`, unknown contexts/actions, reserved conflicts, duplicates) are logged as warnings to the debug log.

**Flag:** the page carries many version-specific notes (v2.1.2xx–v2.1.345), and some rendered text in the source appears garbled (missing words between action names), so double-check exact defaults against your version.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/keybindings` | Command that creates/opens the config file | The button to open your shortcut notebook |
| 2 | `~/.claude/keybindings.json` | User file holding custom bindings | The notebook itself |
| 3 | Hot reload | Changes apply without restart | New rules work right away |
| 4 | `$schema` | Optional schema URL for editor autocomplete | A helper that suggests words while you write |
| 5 | Binding block | A context plus a key→action map | One page of rules for one room |
| 6 | Context | UI area where bindings apply | Which room you're standing in |
| 7 | Global context | Bindings active everywhere | Rules for the whole house |
| 8 | Action | `namespace:action` command name | The name of the trick |
| 9 | `chat:submit` | Send the message (Enter) | Pushing "send" |
| 10 | `chat:newline` | Newline without sending (Ctrl+J) | Going to the next line without mailing the letter |
| 11 | `chat:cycleMode` | Cycle permission modes (Shift+Tab) | Switching how careful Claude must be |
| 12 | `chat:externalEditor` | Open prompt in your editor (Ctrl+G) | Writing in your favourite notebook |
| 13 | `chat:stash` | Save the draft aside (Ctrl+S) | Putting your drawing in a drawer |
| 14 | `chat:queueSubmit` | Queue a message without interrupting | Waiting your turn to talk |
| 15 | `chat:sendNow` | Send queued messages immediately | "Say it now!" |
| 16 | `command:<name>` | Bind a key to a slash command | A button that types a command for you |
| 17 | `task:background` | Send the running task to background (Ctrl+B) | Letting Claude work in the other room |
| 18 | `app:toggleTodos` | Show/hide Claude's to-do list (Ctrl+T) | Peeking at the chore chart |
| 19 | `app:toggleTranscript` | Verbose transcript (Ctrl+O) | Seeing everything Claude said and did |
| 20 | Modifier | ctrl, shift, meta/alt, cmd | Keys you hold to change other keys |
| 21 | `meta` | Alt on Win/Linux, Option on macOS | The "other" helper key |
| 22 | Chord | Space-separated key sequence, 3 s gap max | A secret knock: knock, then knock again |
| 23 | Chord prefix | First key of chords (e.g. ctrl+x) | The first knock that makes the door wait |
| 24 | `null` unbind | Remove a default binding | Erasing a rule |
| 25 | Reserved shortcut | Keys that can't be rebound | Rules glued down |
| 26 | Terminal conflict | Keys also used by tmux/screen/shell | Two people answering to the same name |
| 27 | Text-field passthrough | Plain keys type in fields instead of firing | When writing, letters are just letters |
| 28 | Vim mode | Separate editing layer for input | A different way to move your pencil |
| 29 | `vimInsertModeRemaps` | Setting for things like `jj`→Escape | A special vim shortcut list |
| 30 | Validation warnings | Errors written to the debug log | A teacher marking mistakes in a log |

## Frameworks and mental models

**1. Anatomy of the file**
```
keybindings.json
└─ bindings[]
   └─ { context: "Chat",
        bindings: { "ctrl+e": "chat:externalEditor", "ctrl+s": null } }
```

**2. Where does a key go?**

| Situation | Result |
|---|---|
| Focused text field, plain printable key | Types the character |
| Non-printing / modified key / chord step | Matches bindings |
| Main prompt | Matches active contexts first; types only if unbound |
| Agent view | Agents binding wins over Global on same key |

**3. Binding lifecycle**
```
edit file → auto-detect → validate → (warning in debug log?) → active
```

**4. Safe-key choice**

| Want it to work everywhere? | Use |
|---|---|
| Yes | `ctrl+…` or `meta+…` |
| Only in Kitty-protocol terminals | `cmd+…` / `super+…` |
| Avoid | Ctrl+B (tmux), Ctrl+A (screen), Ctrl+Z, reserved keys |

**5. Reclaiming a chord prefix**
```
null every "ctrl+x …" chord in Chat, Task, PermissionPrompt,
DiffPanel, Pane, PaneField → then "ctrl+x": <action> works
(miss one → prefix still waits for a chord)
```

**6. Vim vs keybindings split**

| Layer | Handles |
|---|---|
| Vim mode | Cursor, motions, INSERT/NORMAL |
| Keybindings | Component actions (submit, todos, …) |

## Short quotes
1. "Changes to the keybindings file are automatically detected and applied without restarting Claude Code." — *Configuration file*
2. "Actions follow a namespace:action format" — *Available actions*
3. "Press each keystroke within 3 seconds of the one before it." — *Chords*
4. "Set an action to null to unbind a default shortcut" — *Unbind default shortcuts*
5. "keybindings and vim mode operate independently" — *Vim mode interaction*

## Q&A
1. **How do you open the keybindings file?** Run `/keybindings`; it lives at `~/.claude/keybindings.json`.
2. **Do you need to restart after editing?** No, changes apply automatically.
3. **What is a context?** The UI area (Chat, Global, Select…) where a binding block applies.
4. **What format do action names use?** `namespace:action`, e.g. `chat:submit`.
5. **How do you insert a newline without sending?** Ctrl+J (`chat:newline`).
6. **How do you bind a key to a slash command?** Map it to `command:<name>`, e.g. `"meta+g": "command:compact"`.
7. **How do you remove a default shortcut?** Set it to `null`.
8. **What's a chord and its timing rule?** A space-separated key sequence; each key within 3 seconds.
9. **Why might a `cmd+` binding not work?** Most terminals don't send the Super modifier.
10. **Which keys can never be rebound?** Ctrl+C, Ctrl+D, Ctrl+M, Ctrl+[, Ctrl+I, Ctrl+H, Caps Lock.
11. **Why avoid Ctrl+B in tmux?** It's the tmux prefix; you'd need to press it twice.
12. **How do you free `ctrl+x` for a single-key binding?** Null every default ctrl+x chord in every context that defines one.
13. **Does Escape cancel input in vim mode?** No, it switches INSERT→NORMAL.
14. **How do you map `jj` to Escape?** Use the `vimInsertModeRemaps` setting, not keybindings.
15. **What happens with a typo like `ctl+k`?** The binding is ignored and a warning goes to the debug log.
16. **What's wrong with `ctrl+ k`?** The space turns it into a chord that never fires.

## Flashcards

| Front | Back |
|---|---|
| Config file path | `~/.claude/keybindings.json` |
| Open/create command | `/keybindings` |
| Submit | Enter (`chat:submit`) |
| Newline | Ctrl+J |
| Cycle permission mode | Shift+Tab |
| Model picker | Meta+P |
| Toggle fast mode | Meta+O |
| External editor | Ctrl+G |
| Stash prompt | Ctrl+S |
| Background task | Ctrl+B |
| Toggle to-dos | Ctrl+T |
| Verbose transcript | Ctrl+O |
| History search | Ctrl+R |
| Unbind syntax | `"key": null` |
| Chord timeout | 3 seconds |
| `meta` on macOS | Option |
| Push-to-talk default | Space (`voice:pushToTalk`) |
| Run slash command via key | `command:<name>` |
| Reserved: Ctrl+M acts as | Enter |
| tmux prefix conflict | Ctrl+B |
| Where validation errors go | Debug log |
| Stop all background agents | Ctrl+X Ctrl+K (press twice) |
