# Use the VS Code extension — Study Notes

> **Source:** [Use the VS Code extension – Claude Code Docs](https://code.claude.com/docs/en/vs-code-guide)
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

### Parts of the extension
Seven UI parts: the Activity Bar Claude icon (opens the sessions list), the sessions list (per open folder), the editor Claude icon (opens chat when a file is open), the chat panel (as a tab or in the sidebar), the Session history button, the prompt box, and a Status Bar entry (opens chat even with no file open). You can also use **Claude Code: Open in New Tab** from the Command Palette.

### Chatting
- Prompt box controls: `+` attach, `/` command menu, model name (model and thinking), X to drop selected lines, mode name (permissions), and a send arrow that becomes **Stop** while Claude works. Background work may keep going after Stop.
- Enter sends, Shift+Enter adds a new line.
- **Adding context:** `@name` for files or folders (fuzzy, e.g. `@auth`), or Explorer right-click → *Add to Chat*. Option/Alt+K inserts a line ref like `@app.ts#5-10`. `@terminal:<title>` (underscores for spaces) adds terminal output. You can also paste images or attach files.
- **Opt out of auto context:** turn off Attach Selection (v2.1.300+) or Attach Open File (v2.1.271+). These also apply to the CLI in the integrated terminal.
- **Terminal and tab reading (v2.1.339+):** Claude can look up recent integrated-terminal commands and your open tabs. Manual and Accept edits ask first. Auto, Plan and Bypass may not, unless a Read deny rule exists. Secret masking is best effort, and Read rules, hooks and the sandbox don't filter terminal text.
- **Controlling it:** use ask/deny permission rules on `mcp__claude-vscode__getTerminalCommands` and `mcp__claude-vscode__getOpenEditors`.
- **Queueing:** send while Claude works and the message is queued, with your selection kept.
- **Model and effort:** click the model name or use `/model`. A "max" effort level lasts for the session only; other levels become your default for that model. **Ultracode** plans multi-agent workflows (needs dynamic workflows). Extended thinking can be toggled off via `/` → Thinking.
- **Responses:** `/copy`, Bookmark and `/bookmarks`, `/export`, Cmd/Ctrl+F search, `/btw` side questions, and Focus view to collapse tool rows.
- **Diagrams:** Mermaid rendering from v2.1.334.
- **Context indicator** appears past 50% use, and `/compact` compacts early. A **clock icon** shows when the prompt cache expires, after which responses may be slower and cost more.

### Control and review edits
- Modes: **Auto** (a second model reviews actions), **Manual** (ask before edits and most shell commands), **Plan** (propose, then wait), **Accept edits** (edit most workspace files freely).
- **Plan review:** `/plan fix the auth bug`. The plan opens as Markdown that you can comment on inline, then accept or send feedback.
- **Proposed edit diffs:** keep the diff open and *unsaved* until you click Yes or No. Saving can accept it by accident, and closing it loses your tweaks. Per-change Accept/Reject works for up to 100 changes, and you can type straight into the diff.
- **After the fact:** *Review Session Changes* opens a read-only diff. Files changed only by shell commands are left out.
- **Rewind:** hover over a prior message → curved arrow → *Rewind code to here*.
- Ask Claude to commit or open a PR. For Jupyter, save the notebook first.

### Sessions and background tasks
- Resume through Session history. If a session is missing, check Archived (auto-archived after 14 idle days), another folder, or the Cloud tab (the "Web" tab before v2.1.333).
- Resuming a cloud session downloads a copy, and changes don't sync back to claude.ai.
- Parallel work: Open in New Tab or New Window. `/fork` tries another approach with the same history. Tab dots: **blue** = needs permission, **orange** = finished while hidden.
- `/tasks` opens the agent map of subagents and background tasks. From v2.1.286, background subagents survive Stop. *Run in background* frees Claude's turn.
- Rename, archive or delete sessions. Delete needs New Look and v2.1.339, can't be undone, and leaves files as they are.
- Groups via right-click. Filters (v2.1.271+): by status, plus an **Active** toggle.
- After a reload: editor-tab chats return. Sidebar chats return only if there was activity in the last 10 minutes. An interrupted step within the last hour auto-continues unless disabled.

### Connect tools
- **MCP:** `/mcp` → Add server (stdio or HTTP, pick a scope) → check that it shows *Connected* in a new chat. Servers in `.vscode/mcp.json` must be added via `/mcp` too.
- **Plugins:** `/plugins` → Install → choose scope.
- **Chrome:** `@browser go to localhost:3000 and check the console for errors`. Claude shares your browser's logged-in state. Use `/chrome` to manage.

*Source note:* several sentences are cut off where links were stripped (e.g. "To stop that," and "Check on subagents" begins mid-sentence). Consult the live page for those details.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Activity Bar icon | Opens the sessions list | The drawer of old chats |
| 2 | Sessions list | Past and running chats for the open folder | A list of your stories |
| 3 | Status Bar entry | Opens chat even with no file open | A back door |
| 4 | Prompt box | Where you type, attach and pick model/mode | The mailbox slot |
| 5 | Stop button | Arrow turns into Stop while Claude works | The brake pedal |
| 6 | @-mention | `@name` adds a file or folder to context | Pointing at a toy |
| 7 | Line reference | Option/Alt+K inserts `@file#5-10` | Pointing at exact lines |
| 8 | `@terminal:` | Adds a named terminal's output | Showing Claude the screen |
| 9 | Attach Selection / Open File | Settings for auto-sent context | Whether Claude peeks automatically |
| 10 | getTerminalCommands | Tool to read recent terminal commands | Claude reads your scratchpad |
| 11 | getOpenEditors | Tool to list open tabs | Claude sees which books are open |
| 12 | Ask/deny rules | Permission rules gating those tools | "Ask me" vs "never" |
| 13 | Secret masking | Best-effort hiding of secrets in terminal output | Covering passwords with tape (might miss some) |
| 14 | Queued message | Prompt sent mid-turn waits its turn | Standing in line |
| 15 | Effort level | How much the model reasons; max is session-only | How hard to think |
| 16 | Ultracode | Plans multi-agent workflows per task | Calling in a team |
| 17 | `/btw` | Side question kept out of the conversation | Whispering a quick question |
| 18 | Focus view | Collapses tool calls and thinking | Tidying the desk |
| 19 | Context indicator | Shows context-window use above 50% | The backpack fullness meter |
| 20 | Prompt cache clock | Shows when the cache expires | Timer before the snack goes stale |
| 21 | Auto mode | A second model reviews actions | A hall monitor checks instead of you |
| 22 | Plan mode / `/plan` | Proposes a plan, waits for approval | Draw the map before the trip |
| 23 | Accept edits | Edits most workspace files without asking | Free pass for writing |
| 24 | Proposed-edit diff | Editable diff awaiting Yes/No | A draft you can fix before signing |
| 25 | Review Session Changes | Read-only diff of the session's edits | Looking back at all the changes |
| 26 | Checkpoint rewind | Undo edits back to a message | Time machine |
| 27 | Archived sessions | Auto-archived after 14 idle days | Old toys in the attic |
| 28 | Cloud tab | Resume claude.ai cloud sessions locally (no sync back) | Bringing work home from the office |
| 29 | `/fork` | Branch the conversation | Trying the other path |
| 30 | Tab dot colors | Blue = needs you; orange = done | Traffic lights for chats |
| 31 | `/tasks` agent map | Lists subagents and background tasks | A map of all helpers |
| 32 | Run in background | Lets Claude continue while work runs | "Keep cooking, I'll call you" |
| 33 | Session groups and filters | Organize and narrow the list | Folders and sieves |
| 34 | Continue after reload | Interrupted step resumes within an hour | Picking up where you left off |
| 35 | `/mcp` | Add or manage MCP servers | Plugging in new tools |
| 36 | `@browser` | Chrome automation with your logins | Claude surfs for you |

## Frameworks and mental models

**1. Three review checkpoints**
```
Before ──> Plan mode (/plan)
During ──> Proposed-edit diff (Yes/No)
After  ──> Review Session Changes / Rewind
```

**2. Permission modes**

| Mode | Asks before edits? |
|---|---|
| Manual | Yes, plus most shell commands |
| Accept edits | No for workspace edits |
| Plan | Doesn't edit until approved |
| Auto | A second model reviews instead of you |

**3. Ways to add context**

| What | How |
|---|---|
| File/folder | `@name` or Explorer → Add to Chat |
| Lines | Option/Alt+K |
| Terminal | `@terminal:Title_With_Underscores` |
| Image/file | Paste or `+` |

**4. Diff etiquette**
```
Diff open → don't save, don't close → tweak → click Yes/No in chat
```

**5. Finding a missing session**

| Check | Why |
|---|---|
| Archived | 14-day auto-archive |
| Other folder | Lists are per folder |
| Cloud tab | Started on claude.ai |

**6. Reload behavior**

| Where the chat was | After reload |
|---|---|
| Editor tab | Returns |
| Sidebar | Returns if active within 10 min |

## Short quotes
1. "Terminal output can include secrets or the contents of files you keep from Claude." — *Let Claude read your terminal commands*
2. "If you save the diff, you can accept the edit by accident." — *Review a proposed edit*
3. "You can't undo a delete, and files that Claude changed stay as they are." — *Rename, archive, or delete a session*
4. "changes don't sync back to claude.ai." — *Resume cloud sessions from claude.ai*

## Q&A
1. **How do I add a file to my prompt?** Type `@` plus part of its name, or right-click it in Explorer → Add to Chat.
2. **Shortcut for a line reference?** Option+K (Mac) / Alt+K (Win/Linux).
3. **How do I include terminal output?** `@terminal:` plus the terminal title, with underscores for spaces.
4. **How do I stop auto-sending my selection?** Turn off Attach Selection (v2.1.300+).
5. **Which modes ask before reading the terminal?** Manual and Accept edits. Auto, Plan and Bypass may not.
6. **Do Read deny rules filter terminal text?** No. Neither do hooks or the sandbox, so use an ask rule.
7. **How do I block tab listing?** Deny `mcp__claude-vscode__getOpenEditors`.
8. **Does max effort persist?** No, it lasts only for the session. Other levels become your default for that model.
9. **How do I plan before editing?** `/plan <task>`, then comment on the Markdown plan and accept it.
10. **Why keep a diff unsaved?** Saving can accept it by accident, and closing loses your adjustments.
11. **How do I undo Claude's edits?** Rewind from a prior message's curved-arrow button.
12. **When are sessions archived?** After 14 days of inactivity by default.
13. **Do cloud session changes sync back?** No, you get a local copy.
14. **What do tab dots mean?** Blue = waiting for permission. Orange = finished while hidden.
15. **How do I see background tasks?** `/tasks` opens the agent map.
16. **How do I add an MCP server?** `/mcp` → Add server → stdio or HTTP → scope, then confirm it shows Connected.
17. **How does Claude use Chrome?** `@browser <task>`. It shares your login state.

## Flashcards

| Front | Back |
|---|---|
| Send / new line | Enter / Shift+Enter |
| Line-reference shortcut | Option/Alt+K |
| Terminal mention syntax | `@terminal:Title` |
| Terminal-reading min version | 2.1.339 |
| Tool for terminal commands | `mcp__claude-vscode__getTerminalCommands` |
| Tool for open tabs | `mcp__claude-vscode__getOpenEditors` |
| Side-question command | `/btw` |
| Export conversation | `/export` |
| Context indicator shows from | 50% use |
| Compact early | `/compact` |
| Plan in one step | `/plan <task>` |
| Per-change diff buttons limit | Up to 100 changes |
| Branch a conversation | `/fork` |
| Blue dot | Needs permission |
| Orange dot | Finished while hidden |
| Agent map | `/tasks` |
| Auto-archive default | 14 days |
| Sidebar reload window | 10 minutes |
| Interrupted-step continue window | 1 hour |
| Mermaid diagrams min version | 2.1.334 |
| Chrome management | `/chrome` |
| Cloud tab old name | Web tab (before v2.1.333) |
