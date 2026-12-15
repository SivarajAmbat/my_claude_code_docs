# Get Started with the Desktop App — Study Notes

> **Source:** [Get started with the desktop app – Claude Code Docs](https://code.claude.com/docs/en/desktop-quickstart)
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

### What the page is for
A walkthrough for installing the Claude desktop app and running a first Claude Code session from its **Code tab**. You point Claude at a folder on your computer, let it work, then review the changes — no terminal needed. A paid Claude plan is assumed.

### Downloads
- **macOS:** one universal build for Intel and Apple Silicon.
- **Windows:** x64, plus ARM64 on Windows 11 (Windows 10 on ARM64 has a separate download).
- **Linux (beta):** apt / `.deb` for Ubuntu and Debian (see the Linux page).

The page also routes you elsewhere if you already use Desktop, want the terminal CLI, use a Console API key or third-party provider, or want chat/Cowork help.

### Install and sign in
Run the installer (macOS/Windows) or follow the Linux steps, launch the app and sign in with an Anthropic account.

### Open the Code tab
The Code tab sits at the top of the sidebar (hover icons to see names). Common blockers: an **upgrade prompt** (needs a paid plan), an **online sign-in prompt** (finish it and restart), or a **403** (see auth troubleshooting). Claude Code is bundled — no Node.js or CLI install required.

### Start your first session
1. **Environment and folder:** pick the top Local environment, then *Open folder…* and choose a project. Other environment types: **Cloud** (keeps running if you close the app), **SSH** (remote machines; Desktop installs Claude Code there on first connect), **WSL** (Windows, inside a WSL 2 distro). Tip: start with a small, familiar project.
2. **Model:** choose from the model picker at the right of the row under the prompt box; changeable later.
3. **Task:** e.g. fix a TODO, add tests, or create a `CLAUDE.md`.
4. **Review:** the permission mode decides whether Claude waits. Auto / Accept edits apply changes and show a `+12 -1` style indicator; Manual shows a diff with approve/decline buttons per change.

### Now what?
Ideas to try next: interrupt (stop button) or steer (type a correction and press Enter mid-run); `@filename` for context; skills via `/` or **+ → Slash commands**; review changes in the diff view and comment on lines; switch permission modes (Auto, Manual, Accept edits, Plan); install plugins; rearrange panes and open the terminal with Ctrl+`; preview your app in the Browser pane; track PR CI; schedule tasks; run parallel sessions (optionally in Git worktrees), side chats, cloud sessions and connectors (GitHub, Slack, Linear).

### What's next
Links to the full Desktop reference, a CLI-comparison page, troubleshooting, best practices and common workflows.

> ⚠️ **Source oddity:** the fetched text has several gaps where link text was dropped (e.g. "You need a ___ to follow along", "type ___ or click +"). The meaning is clear from context, but the exact wording is missing.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude desktop app | Graphical app with chat, Cowork and Claude Code | A house with several rooms |
| 2 | Code tab | The part of Desktop where Claude Code lives | The workshop room |
| 3 | Universal macOS build | One installer for Intel and Apple Silicon Macs | One shoe that fits both feet |
| 4 | Windows ARM64 | Supported on Windows 11; Win10 ARM uses another download | A special plug for some laptops |
| 5 | Linux beta | apt/.deb install for Ubuntu and Debian | A test version for penguin computers |
| 6 | Paid plan requirement | Upgrade prompt appears without a subscription | You need a ticket to ride |
| 7 | 403 error | Auth failure when opening the Code tab | The door says "not allowed" |
| 8 | Bundled Claude Code | No Node.js or CLI needed for the Code tab | Batteries included |
| 9 | Session | One conversation with its own history | One play-date |
| 10 | Environment selector | First control under the prompt box; where Claude runs | Choosing which playground |
| 11 | Local environment | Runs on your own computer | Playing in your own room |
| 12 | Cloud environment | Runs remotely; survives closing the app | A friend keeps building while you sleep |
| 13 | SSH environment | Runs on a remote machine over SSH | Playing in a friend's house via phone line |
| 14 | WSL environment | Runs inside a WSL 2 Linux distro on Windows | A Linux room inside a Windows house |
| 15 | Project folder control | Picks which directory Claude works in | Pointing at which toy box |
| 16 | Model picker | Chooses the Claude model | Picking which helper |
| 17 | Permission mode | How much Claude does without asking | How much freedom the helper has |
| 18 | Manual mode | Claude asks before each edit/command | "Ask me first, every time" |
| 19 | Accept edits mode | File edits auto-applied | "You can tidy, but ask before big stuff" |
| 20 | Auto mode | A background classifier blocks risky actions | A lifeguard watching quietly |
| 21 | Plan mode | Claude proposes an approach first | Drawing the map before the trip |
| 22 | Change indicator (+12 -1) | Lines added/removed; click to open diff | A scoreboard of changes |
| 23 | Diff view | File-by-file review with line comments | Red pen marking homework |
| 24 | Interrupt vs steer | Stop now, or send a correction without stopping | Hit pause vs whisper a tip |
| 25 | @mention | Pulls a file into context | Handing Claude a page to read |
| 26 | Skills | Reusable prompts invoked by slash commands | Saved recipes |
| 27 | Plugins | Bundles of skills, agents, MCP servers | Expansion packs |
| 28 | Browser pane | Preview your running app inside Desktop | A little TV showing your app |
| 29 | PR monitoring | Watches CI and can auto-fix failures | A coach watching the scoreboard |
| 30 | Side chat | Ask questions without derailing the main thread | Whispering a side question |

## Frameworks and mental models

**1. First-session pipeline**
```
Install → Sign in → Code tab → Environment + Folder → Model → Prompt → Review/Accept
```

**2. Code-tab blocker triage**

| You see | Do this |
|---|---|
| Upgrade prompt | Get a paid plan |
| Sign in online | Finish sign-in, restart app |
| 403 | Auth troubleshooting page |

**3. Where should it run?**

| Need | Environment |
|---|---|
| Your files, quick start | Local |
| Keeps going after you close the app | Cloud |
| Code on a server/VM/container | SSH |
| Linux toolchain on Windows | WSL |

**4. Control dial (least → most autonomy)**
```
Manual → Plan → Accept edits → Auto
```
(Plan is really "think first", not more autonomy — it's a different axis.)

**5. Scale-up ladder**
```
One session → @context + skills → plugins/connectors → parallel sessions + worktrees → cloud/scheduled
```

## Short quotes
1. "Start with a small project you know well." — *Start your first session*
2. The Code tab works without installing "Node.js or the CLI". — *Open the Code tab*
3. Skills are "reusable prompts you can invoke whenever you need them". — *Now what?*

## Q&A
1. **Where is Claude Code inside Desktop?** In the Code tab at the top of the sidebar.
2. **Do you need the CLI or Node.js?** No, Desktop bundles Claude Code.
3. **Which Macs are supported?** Both Intel and Apple Silicon via one universal build.
4. **What if you get an upgrade prompt?** You need a paid plan.
5. **What should you do after an online sign-in prompt?** Finish it and restart the app.
6. **What are the four environment types?** Local, Cloud, SSH and WSL (Windows).
7. **What's special about Cloud sessions?** They keep running if you close the app.
8. **What happens on the first SSH connect?** Desktop installs Claude Code on the remote machine.
9. **Can an SSH task stop while you're disconnected?** Yes, with a Claude account it can stop when its sign-in expires.
10. **How do you see changes in Auto/Accept edits?** Click the `+N -M` indicator to open the diff view.
11. **What does Manual mode show?** A diff plus approve/decline buttons for each change.
12. **How do you redirect Claude without stopping it?** Type a correction and press Enter.
13. **How do you add a specific file?** Type `@filename`.
14. **What shortcut opens the terminal?** Ctrl+`.
15. **When is Plan mode useful?** Before a large refactor, so you can review the approach.
16. **What can Claude do with an open PR?** Monitor CI and fix failures automatically.

## Flashcards

| Front | Back |
|---|---|
| Code tab location | Top of the Desktop sidebar |
| Windows 10 on ARM64 | Needs a separate download |
| Linux install method | apt or .deb (beta) |
| Node.js needed? | No |
| 403 on Code tab | Auth troubleshooting |
| First control under prompt | Environment selector |
| Open a project | Project folder control → Open folder… |
| Cloud session perk | Survives closing the app |
| WSL session | Runs in WSL 2 distro with Linux paths |
| Model picker position | Right end of row under prompt box |
| `+12 -1` | Lines added/removed; click for diff |
| Stop immediately | Stop button |
| Steer mid-run | Type correction + Enter |
| Add file context | `@filename` |
| Browse skills | `/` or + → Slash commands |
| Auto mode | Classifier blocks risky actions |
| Accept edits | Auto-accepts file edits |
| Terminal shortcut | Ctrl+` |
| Parallel isolation | Git worktree per session |
| Side chat | Question without derailing main thread |
