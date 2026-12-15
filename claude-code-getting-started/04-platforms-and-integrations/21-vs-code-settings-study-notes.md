# VS Code extension settings and shortcuts — Study Notes

> **Source:** [VS Code extension settings and shortcuts – Claude Code Docs](https://code.claude.com/docs/en/vs-code-settings)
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

### Where settings live
Extension settings live in VS Code settings (Cmd/Ctrl+, → search "Claude Code"), and every key starts with `claudeCode.`. Permission rules, hooks and env vars are shared with the CLI in `~/.claude/settings.json` or managed settings. "Minimum version" means the extension version, which matches the bundled Claude Code version.

### Common settings
- **New Look** (`claudeCode.newLook`, v2.1.333+): on by default for fresh installs at v2.1.339+. Change it on the User tab, then run *Developer: Reload Window* in each window. Some controls differ between looks (grouping is "Move to Group…" vs "Add to group", plugin actions are under More actions vs gear/trash icons, and so on).
- **Panel location:** *Open in Side Bar* or *Open in New Tab*, and the last choice becomes the default. New editor groups are locked (`lockEditorGroups`) so your files open elsewhere.
- **Fonts:** `chat.fontSize` and `chat.fontFamily` (VS Code 1.104+) for conversation text. `chat.editor.fontSize` for diffs (and code under New Look). `chat.editor.fontFamily` for code and tool output. These also style VS Code's built-in chat.
- **Excluded and gitignored files:** selections in files matching `files.exclude`, `search.exclude` or gitignore (with `search.useIgnoreFiles` and `respectGitIgnore` on) send only the path. This applies to the chat panel only, not the CLI in the terminal, where you need a Read deny rule.
- **Suggested prompts:** gray italic suggestions; press Tab to use one. Each suggestion costs usage. Turn off with `promptSuggestions` (v2.1.326+).

### Settings groups (selected keys)
- **Permission/context:** `initialPermissionMode` (`default`/`manual`, `plan`, `acceptEdits`, `bypassPermissions`), `allowDangerouslySkipPermissions` (sandboxes with no internet only), `attachOpenFile`, `attachSelection`, `respectGitIgnore`, `autosave`, `showFixActions` (v2.1.331). From v2.1.225, `initialPermissionMode` is read from *user* settings only. In remote windows (WSL/SSH/container), set it in remote settings.
- **Appearance:** `newLook`, `useTerminal`, `preferredLocation` (sidebar/panel), `lockEditorGroups`, `openSessionsInActiveGroup`, `focusView`, `scrollToBottomOnSend`, `pinPrompt`, `showMessageTimestamps`, `promptSuggestions`, `contextUsageThreshold` (50), `spinnerVerbs`, `hideOnboarding`.
- **Keyboard/session:** `useCtrlEnterToSend`, `escapeStopsClaude`, `enableNewConversationShortcut` (off), `enableReopenClosedSessionShortcut` (on), `archiveInactiveSessions` (1/2/7/14, 0 = off), `continueAfterReload`.
- **Startup:** `environmentVariables` (list of name/value), `usePythonEnvironment`, `disableLoginPrompt`, `claudeProcessWrapper`. A config-dir variable set here must be an absolute path.

### Command menu (`/`)
Slash commands, `/skills`, Instructions (CLAUDE.md), Memory, Output styles, Permissions, Hooks, Sandbox, and Enable Remote Control for all sessions. You can only edit rules and hooks from user, project or local files, not managed or plugin sources.

### Commands and shortcuts (highlights)
- Focus Input: Cmd+Esc (Mac) / Alt+Y (Win, v2.1.335+) / Ctrl+Esc (Linux).
- Open in New Tab: Cmd+Shift+Esc / Shift+Alt+Y / Ctrl+Shift+Esc.
- Prev/Next prompt: Cmd+Option+↑/↓ or Ctrl+Alt+↑/↓ (New Look, v2.1.339).
- Toggle Focus View: Ctrl+Option+F / Ctrl+Alt+F.
- Insert @-Mention: Option/Alt+K. Dictation: Cmd/Ctrl+D (`claude-vscode.toggleDictation`, not in the Palette).
- Add Cell to Chat, Resolve Merge Conflicts (v2.1.331), Accept/Reject Change at Cursor, Review Session Changes.
- New Session Cmd/Ctrl+N (opt-in), Reopen Closed Session Cmd/Ctrl+Shift+T, Rename/Group/Mark Unread, Show Logs, Logout.
- You can bind a key to `claude-vscode.sidebar.open` with a `prompt` arg to prefill a chat.

### Screen readers
Works out of the box from v2.1.236. It announces finished replies (code blocks are summarized as line counts), requests, status changes and errors. Hidden headings mark each turn. *Focus Last Message* jumps to the newest message. Left/Right arrows change where an approval is saved (v2.1.268).

### CLI with VS Code
- The extension and CLI share history and settings. The bundled copy does **not** add `claude` to your PATH, so install the CLI separately.
- Integrated terminal: connects automatically. External terminal: run `/ide`. "No available IDEs detected" means the extension is missing or the folder isn't open in VS Code.
- `claude --resume` continues a panel chat in the CLI. `useTerminal` makes the icon launch the CLI.
- **IDE MCP server `ide`:** listens on 127.0.0.1 on a random port (10000–65535). Uses unencrypted `ws://` (loopback, so TLS adds nothing). A fresh token goes in `~/.claude/ide/<port>.lock` (0600 permissions) and is sent as the `X-Claude-Code-Ide-Authorization` header.
- Only two tools are visible to the model: `mcp__ide__getDiagnostics` (read-only) and `mcp__ide__executeCode` (Jupyter, always confirmed through a Quick Pick). Chat-panel diagnostics use `mcp__claude-vscode__getDiagnostics`, so name both in rules.
- To limit editor context sent by the CLI, turn off both attach settings, or add a Read deny rule (e.g. for `.env`).

### Links
- `vscode://anthropic.claude-code/open` with optional `prompt` (URL-encoded, not auto-sent) and `session`.
- `vscode://anthropic.claude-code/install-plugin?plugin=…&marketplace=…`. The marketplace must be a *source* (owner/repo, https or SSH), not a name. It defaults to `anthropics/claude-plugins-official`. Nothing installs until a scope is chosen.

### Disable or uninstall
Extensions view → Disable (or Disable (Workspace)) or Uninstall.

*Source note:* the shell-command block for the open URL shows four commands but only two tab labels (PowerShell, CMD). The macOS `open` and Linux `xdg-open` labels appear to have been lost in rendering.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `claudeCode.` prefix | Namespace of all extension settings | Claude's labeled drawer |
| 2 | Shared settings | Permissions, hooks, env in `~/.claude/settings.json` | A rulebook both helpers read |
| 3 | `newLook` | Chat design toggle, needs a reload | New paint, refresh to see it |
| 4 | `preferredLocation` | Sidebar or editor-tab panel | Where Claude sits |
| 5 | `lockEditorGroups` | Keeps your files out of Claude's tab group | Claude's own table |
| 6 | Chat font settings | `chat.fontSize` and family settings | Bigger or smaller letters |
| 7 | Excluded-file filter | Sends only the path for ignored files | Claude sees the box label, not inside |
| 8 | `promptSuggestions` | Gray next-prompt hints that cost usage | Claude guesses your next question |
| 9 | `initialPermissionMode` | Starting mode for new chats; user scope only | How careful Claude starts |
| 10 | `allowDangerouslySkipPermissions` | Unlocks Bypass mode, for sandboxes only | The "no rules" key — be careful |
| 11 | `autosave` | Saves files before Read/Edit/Write | Saving before Claude looks |
| 12 | `showFixActions` | "Fix with Claude Code" on errors | A fix-it button on mistakes |
| 13 | `useTerminal` | Launch the CLI instead of the panel | Talk in the terminal |
| 14 | `contextUsageThreshold` | When the context meter shows (50%) | When the backpack gauge appears |
| 15 | `escapeStopsClaude` | Esc stops a turn | The pause button |
| 16 | `archiveInactiveSessions` | Auto-archive days (0 = off) | When old chats go to the attic |
| 17 | `continueAfterReload` | Resume an interrupted step | Keep going after a nap |
| 18 | `environmentVariables` | Env for panel sessions | Notes in Claude's pocket |
| 19 | `claudeProcessWrapper` | Custom launcher or binary | A different engine starter |
| 20 | Command menu | `/` menu for Memory, Hooks, Sandbox… | The control room |
| 21 | Focus Input | Toggle focus between editor and Claude | Switching who you're talking to |
| 22 | Dictation | Cmd/Ctrl+D voice input | Talking instead of typing |
| 23 | Screen reader support | Announcements and hidden headings | Claude reads aloud |
| 24 | `/ide` | Connect an external-terminal CLI to VS Code | Introducing the CLI to the editor |
| 25 | IDE MCP server | Local `ide` server on loopback | A private phone line |
| 26 | Lock file token | `~/.claude/ide/<port>.lock`, 0600 | Secret password in a locked drawer |
| 27 | `mcp__ide__getDiagnostics` | Reads the Problems panel | Claude reads the red squiggles |
| 28 | `mcp__ide__executeCode` | Runs Jupyter code after confirmation | Claude asks before pressing Run |
| 29 | Open URL | `vscode://anthropic.claude-code/open` | A link that opens Claude |
| 30 | Install-plugin URL | Deep link to a plugin install | A gift link for a plugin |

## Frameworks and mental models

**1. Where does a setting go?**

| Kind | Location |
|---|---|
| UI/behavior of the extension | VS Code settings (`claudeCode.*`) |
| Permissions, hooks, env | `~/.claude/settings.json` / managed |
| Remote window permission mode | VS Code remote settings |

**2. CLI connection**
```
Integrated terminal → claude → auto-connect
External terminal   → claude → /ide → VS Code
```

**3. IDE server security stack**
```
127.0.0.1 only → random port → per-activation token → 0600 lock file → auth header
```

**4. Diagnostics tool names**

| Surface | Tool |
|---|---|
| CLI | `mcp__ide__getDiagnostics` |
| Chat panel | `mcp__claude-vscode__getDiagnostics` |

**5. Limiting editor context**

| Goal | Action |
|---|---|
| Nothing auto-sent | Turn off Attach Selection and Attach Open File |
| One sensitive file | Read deny rule for its path |

**6. Jupyter execution gate**
```
Allowlist lets Claude propose → cell appended → Quick Pick Execute/Cancel → runs
```

## Short quotes
1. "Use it only in sandboxes with no internet access." — *Permission and context settings* (`allowDangerouslySkipPermissions`)
2. "Jupyter execution always asks first." — *Confirm Jupyter notebook cell runs*
3. "The prompt is pre-filled but not submitted automatically." — *Open a Claude Code tab from other tools*

## Q&A
1. **How do I find extension settings?** Cmd/Ctrl+, and search "Claude Code". Keys start with `claudeCode.`.
2. **How do I apply a New Look change?** Toggle it on the User tab, then run Developer: Reload Window in each window.
3. **Do chat font settings affect anything else?** Yes, VS Code's built-in chat too.
4. **Are gitignored selections sent?** In the chat panel only the path is sent. The terminal CLI may receive the text.
5. **Do suggested prompts cost anything?** Yes, each one uses a request that counts against usage.
6. **Why is my workspace `initialPermissionMode` ignored?** From v2.1.225 only user settings are read.
7. **When is Bypass mode safe?** Only in sandboxes without internet, with `allowDangerouslySkipPermissions` on.
8. **Focus Input shortcut on Windows?** Alt+Y (v2.1.335+).
9. **Does the extension add `claude` to my PATH?** No, install the standalone CLI.
10. **"No available IDEs detected"?** Check that the extension is installed and the folder is open in VS Code.
11. **Why no TLS on the IDE server?** It's loopback-only, and anyone able to sniff the traffic could read the lock-file token anyway.
12. **Which IDE tools can the model see?** getDiagnostics and executeCode.
13. **Can Claude run notebook cells silently?** No, every run needs Execute in a Quick Pick.
14. **How do I prefill a prompt via link?** `vscode://anthropic.claude-code/open?prompt=...` (URL-encoded).
15. **"Invalid plugin installation URL"?** Use the marketplace's source, not its name.
16. **How do I continue a panel chat in the CLI?** `claude --resume` in the same folder.

## Flashcards

| Front | Back |
|---|---|
| Settings prefix | `claudeCode.` |
| New Look min version | v2.1.333 |
| Chat font min VS Code | 1.104 |
| Context meter default threshold | 50% |
| Auto-archive options | 1, 2, 7, 14 days, 0 = off |
| Bypass unlock key | `allowDangerouslySkipPermissions` |
| Launch CLI from icon | `useTerminal` |
| Focus Input (Mac) | Cmd+Esc |
| Open in New Tab (Linux) | Ctrl+Shift+Esc |
| Dictation command | `claude-vscode.toggleDictation` |
| Reopen closed session | Cmd/Ctrl+Shift+T |
| New session shortcut needs | `enableNewConversationShortcut` |
| Screen reader min version | 2.1.236 |
| Connect external CLI | `/ide` |
| IDE server port range | 10000–65535 |
| Lock file path | `~/.claude/ide/<port>.lock` |
| Auth header | `X-Claude-Code-Ide-Authorization` |
| Panel diagnostics tool | `mcp__claude-vscode__getDiagnostics` |
| Open-tab URL | `vscode://anthropic.claude-code/open` |
| Default plugin marketplace | `anthropics/claude-plugins-official` |
