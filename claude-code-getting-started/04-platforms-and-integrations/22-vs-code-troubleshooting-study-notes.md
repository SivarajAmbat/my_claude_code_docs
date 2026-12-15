# Troubleshoot the VS Code extension — Study Notes

> **Source:** [Troubleshoot the VS Code extension – Claude Code Docs](https://code.claude.com/docs/en/vs-code-troubleshooting)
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

### First move
Update the extension in the Extensions view, then run **Developer: Reload Window**.

### Error lookup
The page opens with a big index that maps messages to fixes: 403 after login, "Not logged in", gateway messages that say to finish in the terminal, provider credentials that work in the terminal but not VS Code, SSL errors, "process exited with code N", the 60000 ms startup timeout, "Could not locate the Claude CLI on PATH", connection-ended errors, missing platform build, invalid settings JSON, invisible characters removed from prompts, Remote Control usage-fix issues, a blank panel, "still open somewhere else", "was not reopened", dictation or Cloud tab failures behind proxies, feedback turned off, and `claude` not found in the integrated terminal.

### Missing button or command
It may need New Look or a newer extension version. The extension version equals the bundled Claude Code version.

### Install, startup and sign-in
- **Can't install:** allow the browser to open the editor, or search with Cmd/Ctrl+Shift+X. As a last resort, download a `.vsix` and run *Extensions: Install from VSIX*.
- **No Claude icon:** open a file, trust the workspace (Restricted Mode blocks the extension), confirm VS Code is 1.94.0+, and turn off conflicting AI extensions.
- **Blank panel:** update to v2.1.309+, reload, follow any "couldn't load" notice, then use *Claude Code: Show Logs*, scrub private data and file an issue.
- **Unexpected sign-in:** for "Not logged in · Please run /login", use the auto-opened screen or reload. If you rely on `ANTHROPIC_API_KEY` in your shell, install the CLI, run `claude` and approve the key, then launch VS Code from that shell with `code .`.
- **No response:** run the standalone CLI to see a fuller error.

### Session problems
- **"Still open somewhere else":** end the other process (terminal or other window), or wait about 10 minutes, before *Open here anyway*. Using it in two places can mix up messages.
- **Blank resumed chat:** a startup message appears after about 1 s, and messages load when ready (at most about 20 s).
- **"was not reopened":** it failed twice, so a new chat opened. Click *Open it anyway*. Freezes: reload. From v2.1.301 it falls back after two failures.
- **Plan mode off after resume:** switch to Plan before your next message. Restore works from v2.1.246, with extra conditions (setting-chosen mode, process wrapper, ExitPlanMode denied, `denyInsteadOfPrompting`) needing v2.1.335.
- **No "Run in background" under a subagent:** it usually already runs in the background. Nested subagents can be stopped from the agent map card.
- **Claude can't see terminal or tabs:** no shell integration (CMD, or default-policy Windows PowerShell), so use `@terminal`. Also check Attach Open File, third-party provider or telemetry off, or a process wrapper set.

### Keyboard shortcuts
- **Cmd+Esc dead on macOS Tahoe+:** Game Overlay takes it. Turn it off under System Settings › Keyboard › Keyboard Shortcuts › Game Controllers, or rebind Focus Input (bind every duplicate row).
- **Ctrl+J adds a new line:** add `"ctrl+j": null` to the `Chat` context entry in `~/.claude/keybindings.json` (v2.1.309+), then reload.

### Proxy, math, reinstall
- **TLS-inspecting proxy** breaks dictation and the Cloud tab. Get the proxy root CA as PEM, set `NODE_EXTRA_CA_CERTS` in the `env` block of `~/.claude/settings.json` (absolute path, doubled backslashes on Windows, and on the remote system for WSL/SSH/containers), reload, and retry (v2.1.307+).
- **LaTeX shown as code:** use v2.1.301+ and ask Claude to resend the formula in a math block.
- **Extension comes back after uninstall:** the CLI's `/ide` reinstalls it (the integrated terminal did too before v2.1.318). Set the auto-install key to false in `~/.claude.json`.

### Leftover data after uninstall
Sessions are in `~/.claude/projects` (use `claude purge`). Settings in `~/.claude/settings.json`. `claudeCode.*` lines in VS Code user settings JSON. The saved login (`/logout` or `claude auth logout`, which also drops MCP logins and plugin secrets). The extension's `globalStorage/anthropic.claude-code` folder.

### Report a problem
`/bug` or `/feedback`, or Report a problem in the command menu (v2.1.229+). It is sent only on first-party Anthropic sign-in. A redacted local archive is saved under `~/.claude/feedback-bundles/` (v2.1.284+). Org policy or `DISABLE_FEEDBACK_COMMAND` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` turns feedback off.

*Source notes:* (a) the storage-removal tabs are labeled only "Windows PowerShell" but show macOS, Linux and Windows commands. (b) The auto-install key name in `~/.claude.json` and the "Disconnect Remote Control" steps were lost where links were stripped. (c) Two env var names are run together as `DISABLE_FEEDBACK_COMMANDCLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`. I read it as two separate variables.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Reload Window | VS Code command that restarts the UI | Turning it off and on again |
| 2 | Error lookup table | Maps messages to fix sections | A dictionary of oopsies |
| 3 | Version parity | Extension version = bundled Claude Code version | Same birthday |
| 4 | VSIX install | Manual install from a package file | Bringing the toy from home |
| 5 | Restricted Mode | Untrusted workspace that blocks the extension | Claude isn't allowed in a stranger's house |
| 6 | Workspace trust | Marking a folder safe | Saying "this house is OK" |
| 7 | Extension conflicts | Other AI extensions interfering | Two kids grabbing the same toy |
| 8 | Show Logs | Opens the extension debug log | Reading the diary for clues |
| 9 | `ANTHROPIC_API_KEY` inheritance | VS Code must launch from the shell that has the key | Carrying the key from that room |
| 10 | `code .` | Launch VS Code from a shell | Opening the door from here |
| 11 | Session lock | "Still open somewhere else" guard | Only one person holds the pen |
| 12 | Open here anyway | Override the lock | Grabbing the pen, carefully |
| 13 | Resume startup delay | Blank chat while the process starts (≤20 s) | Waiting for the oven to warm |
| 14 | "was not reopened" | Two failed loads, so a new chat opens | Gave up after two tries |
| 15 | Plan mode restore | Resumed chats keep plan mode under some conditions | Remembering you were planning |
| 16 | Background subagent | Runs without blocking, so no Run-in-background button | Already playing outside |
| 17 | Shell integration | VS Code feature needed to read terminal commands | Ears for the terminal |
| 18 | Game Overlay | macOS feature stealing Cmd+Esc | Someone else grabbed your button |
| 19 | `keybindings.json` | Claude Code key config (`~/.claude/`) | Your button map |
| 20 | `"ctrl+j": null` | Unbinds Ctrl+J in the Chat context | Unplugging one button |
| 21 | TLS-inspecting proxy | Network middlebox re-signing traffic | A mailroom opening letters |
| 22 | `NODE_EXTRA_CA_CERTS` | Env var pointing to an extra trusted CA | Telling Claude to trust the mailroom's stamp |
| 23 | PEM file | Text certificate format | The stamp's picture |
| 24 | Math block | Renders LaTeX as equations | Pretty formulas |
| 25 | Auto-reinstall | CLI `/ide` re-adds the extension | A boomerang toy |
| 26 | `claude purge` | Deletes a project's local session data | Shredding old notes |
| 27 | `claude auth logout` | CLI sign-out | Handing back your badge |
| 28 | globalStorage folder | Extension's private storage | Claude's locker |
| 29 | `/bug` / `/feedback` | Open a problem report | Telling the teacher |
| 30 | Feedback bundle | Redacted local archive in `~/.claude/feedback-bundles/` | A sealed envelope of clues |
| 31 | Feedback disabled | By policy or env vars | The suggestion box is locked |

## Frameworks and mental models

**1. Universal first aid**
```
Update extension → Developer: Reload Window → Show Logs → CLI for detail → report
```

**2. Missing Claude icon checklist**

| Check | Fix |
|---|---|
| No file open | Open one |
| Restricted Mode | Manage Workspace Trust |
| Old VS Code | Upgrade to ≥1.94.0 |
| Conflicts | Turn off other AI extensions |

**3. Terminal and tab visibility blockers**

| Cause | Workaround |
|---|---|
| No shell integration | `@terminal` |
| Attach Open File off | Turn it on |
| Provider or telemetry off | Not available |
| Process wrapper set | Not available |

**4. Proxy certificate fix**
```
Get root CA (PEM) → env.NODE_EXTRA_CA_CERTS = absolute path → reload → retry/Reconnect
```

**5. Clean uninstall map**

| Leftover | Remove with |
|---|---|
| Sessions | `claude purge` |
| Shared settings | Edit `~/.claude/settings.json` |
| Extension settings | Delete `claudeCode.*` in user JSON |
| Login | `/logout` / `claude auth logout` |
| UI state | Delete globalStorage folder |

## Short quotes
1. "The VS Code extension doesn't work in Restricted Mode." — *Claude icon not visible*
2. "Using a conversation in two places can mix up its messages" — *A conversation is still open somewhere else*
3. "Uninstalling the extension leaves Claude Code's data on your computer" — *Remove data after you uninstall*

## Q&A
1. **What should I try first?** Update the extension and reload the window.
2. **Can't find the extension in the marketplace?** Download the `.vsix` and use Install from VSIX.
3. **Icon missing?** Open a file, trust the workspace, check VS Code ≥1.94.0, and turn off other AI extensions.
4. **Blank chat panel?** Update to v2.1.309+, reload, then check Show Logs.
5. **My shell API key isn't used. Why?** VS Code didn't inherit it. Approve the key in the CLI, then launch with `code .` from that shell.
6. **Claude doesn't respond — how do I see the real error?** Run `claude` in a terminal.
7. **"Still open somewhere else"?** Close the other process, or wait about 10 minutes, then Open here anyway.
8. **Resumed chat blank?** Wait. Messages appear when ready, within about 20 s.
9. **Plan mode lost after resume?** Switch to Plan before sending.
10. **Why can't Claude see my CMD terminal?** CMD lacks shell integration, so use `@terminal`.
11. **Cmd+Esc dead on macOS?** Turn off Game Overlay or rebind Focus Input.
12. **Stop Ctrl+J adding a line?** Add `"ctrl+j": null` to the Chat context in `~/.claude/keybindings.json`.
13. **Dictation fails behind a corporate proxy?** Set `NODE_EXTRA_CA_CERTS` to the proxy CA PEM.
14. **Extension reappears after uninstall?** The CLI's `/ide` reinstalls it. Turn off auto-install in `~/.claude.json`.
15. **Where do bug reports go?** To Anthropic if you're signed in first-party, and always as a redacted local archive.
16. **Why is Report a problem missing?** Org policy or env vars turned feedback off.

## Flashcards

| Front | Back |
|---|---|
| First troubleshooting step | Update + Developer: Reload Window |
| Manual install command | Extensions: Install from VSIX |
| Blocks the extension | Restricted Mode |
| Blank panel fix version | v2.1.309+ |
| Debug log command | Claude Code: Show Logs |
| Launch VS Code from shell | `code .` |
| Wait time for stale session lock | ~10 minutes |
| Resumed chat max wait | ~20 seconds |
| Fallback after failed loads | New chat after 2 failures |
| Plan restore base version | v2.1.246 |
| macOS Cmd+Esc thief | Game Overlay |
| Keybindings file | `~/.claude/keybindings.json` |
| Proxy CA env var | `NODE_EXTRA_CA_CERTS` |
| Proxy fix min version | v2.1.307 |
| Math rendering min version | v2.1.301 |
| Delete project sessions | `claude purge` |
| CLI logout | `claude auth logout` |
| Feedback bundle folder | `~/.claude/feedback-bundles/` |
| Report command | `/bug` or `/feedback` |
