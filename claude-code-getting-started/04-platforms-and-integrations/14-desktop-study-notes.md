# Desktop Application (Code tab reference) — Study Notes

> **Source:** [Desktop application – Claude Code Docs](https://code.claude.com/docs/en/desktop)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> ⚠️ **Coverage:** this page is very large; the fetch was cut at ~100,000 characters (end of troubleshooting). Some headings arrived without their intro text. Notes focus on main themes; SSH/enterprise details are summarized, not exhaustive.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What the Code tab is
Desktop has chat, Cowork and the Code tab (Claude Code). Each conversation is a **session**; the sidebar lists them and lets you run many in parallel. Inside a session: diff review and PR/CI tracking, a Browser pane for app previews and external sites, an iOS Simulator pane, arrangeable panes, side chats, cross-session messaging, connectors, computer use, and local/cloud/SSH execution.

### Starting a session
Before the first message, set four things in the row under the prompt box: **environment**, **project folder** (cloud sessions pick repositories; saved environments already hold folders), **permission mode** and **model**. Mode and model can change mid-session.

### Working with code
- **Prompt box:** stop button interrupts; a typed correction is read after the current action finishes.
- **Suggested prompts:** gray text in an empty box; Tab/Right arrow accepts. They cost a small background request. Turn off in Settings.
- **Context:** `@` mentions files (cloud: only after the first message); attach images/PDFs via + or drag-drop (WSL may allow images only).
- **Permission modes:** Manual (`default`), Accept edits (`acceptEdits`), Plan (`plan`), Auto (`auto`), Bypass permissions (`bypassPermissions`, like `--dangerously-skip-permissions`; only for sandboxes/VMs; Pro/Max/Ultra enable it via a Settings toggle, Team/Enterprise via org policy). Mode picks are remembered per folder; Plan is per session only. Cloud supports Accept edits, Plan, Auto — not Bypass. Older labels: Ask permissions, Auto accept edits, Plan mode.
- **Auto mode availability:** needs recent models (Opus/Sonnet 4.6+, Haiku 5.5, etc.).

### Preview your app (Browser pane)
Claude starts a dev server, opens it, screenshots, inspects DOM, clicks and fixes. Dev servers menu to start/stop; cookie retention option; clear browsing data. Server config lives in `.claude/launch.json` with fields `name`, `runtimeExecutable`, `runtimeArgs`, `port` (default 3000), `cwd`, `env` (no secrets — it's committed), `autoPort`, `program`/`args`, `url`; top-level `autoVerify` can be set false. `autoPort`: true = pick a free port, false = fail, unset = usually next free port.
HTML previews in SSH/WSL: if charts stay empty, a notice explains (old version, org disabled scripts, or web-loaded libraries). Admins can disable scripts via `disableRemotePreviewScripts`.

### External browsing
Tabbed browser (Cmd/Ctrl+Shift+B), supports OAuth popups. Outside Auto/Bypass, Claude asks per site: Allow once / for this session (≤24h) / Always allow. It won't buy, create accounts or bypass CAPTCHAs on its own. The pane uses a clean profile; use the Chrome extension to act as your logged-in self. Admins: `browserExternalPageTools: "disabled"`, `disableBrowserExternalNavigation: true`.

### Diff view, code review, PRs
Click line counts to open diff; hover + click "+" to comment; submit all with Cmd/Ctrl+Enter. Review findings: Walk through, Fix this one, Apply fixes. PR menu: **Auto-fix** (also handles trusted reviewers' comments locally) and **Merge when ready** (GitHub auto-merge, squash locally; disabled in SSH/WSL). Auto-archive after PR merge/close is a setting.

### Workspace layout
Panes: chat, diff, browser, terminal, file, plan, tasks, subagent. Drag to move, edges to resize, Cmd/Ctrl+\ closes; panes can pop out to their own window. Session details panel shows environment, changes, running work and context usage; can edit instructions/memory and "Draft for me". Terminal (Ctrl+`) shares Claude's environment. File pane: editable locally (except files like `.mcp.json`, `.claude/settings.json`), view-only in cloud/SSH/WSL; Auto save toggle. Right-click paths: Attach as context, Open in editor, Show in Finder/Explorer, Copy path.

### View modes and shortcuts
Normal / Thinking / Verbose (Ctrl+O cycles). Old "Summary" mode maps to Normal. Shortcuts table: Cmd/Ctrl+N new session, Esc stop, Cmd+; side chat, Cmd+Shift+M mode menu, Cmd+Shift+I model menu, Cmd+Shift+E effort, etc. Shift+Tab does not cycle modes like in the terminal.

### Usage
Context card (percent + category breakdown) or the usage ring; plan usage shared across surfaces.

### Computer use
Claude opens apps and controls the screen — the broadest, slowest tool. Order of preference: connector → Bash → browser → iOS Simulator pane → computer use. Enable in Settings > Capabilities; macOS needs Accessibility and Screen Recording; on macOS 15+ can run in background. App tiers: **View only** (browsers, trading), **Click only** (terminals, IDEs), **Full access** (most others). Denied apps list; hidden windows restored afterwards.

### Managing sessions
Parallel sessions (+ New), split view (Option/Alt-click) or new window (Cmd/Ctrl-click). Claude can open other sessions in split view (deny via `mcp__ccd_window__open_session_in`). **Worktree** toggle isolates sessions; Worktree location and Branch prefix settings. Add folders before or during. Archive manually or automatically; careful: gitignored files and untracked files in worktrees can be lost; leftover worktrees removed ~30 days later. Group/sort/find sessions; OS notifications on finish; side chats (Cmd/Ctrl+;); tasks pane for subagents/background shells; cross-session messages show as labeled cards; suggested tasks; Continue in cloud; Remote Control (`/remote-control`, `remoteControlAtStartup`, `disableRemoteControl`).

### Extend
Connectors and plugins from the + menu or Plugins sidebar.

### Environments and SSH
New environment dialog with Local / SSH / Cloud tabs. Env variables per saved environment; PATH caveats (Windows ignores PowerShell profiles). SSH: host, port (22), key, worktree folder. Remote needs x86_64/arm64, glibc ≥2.17 or musl, SFTP subsystem, ~1 GB under `~/.claude/remote/`, non-noexec home. Host key fingerprint checking, `~/.ssh/config` via OpenSSH (Windows needs OpenSSH 9.4+ and non-Store install), ProxyJump/ProxyCommand (Docker, AWS SSM), `ConnectTimeout`, Kerberos, forwarding cautions, manual port forwarding (`ssh -N -L`). Long tasks may stop when a Claude-account sign-in expires; keep the computer awake. Deep links `claude://code/new?ssh_host=…`. `sshHostCommands` creates hosts from a command (10-minute limit; Desktop doesn't delete machines).

### Enterprise configuration
Managed keys: `permissions.disableBypassPermissionsMode`, `disableAutoMode`, `autoMode`, `model`, `browserExternalPageTools`, `disableMobileSimulatorTools`, `disableBrowserExternalNavigation`, `disableRemotePreviewScripts`, `sshConfigs`, `sshHostCommands`, `sshHostAllowlist`, `disableDesktopLocalSessions`, `disableSshSavedPasswords`, `desktopMcpServersListScope`, `managedMcpServers`. Several CLI keys are ignored in local Desktop sessions (e.g. `defaultShell`, `companyAnnouncements`, `viewMode`). MDM: macOS `com.anthropic.claudefordesktop`, Windows `SOFTWARE\Policies\Claude`, Linux `/etc/claude-desktop/managed-settings.json` (root-owned). `forceLoginOrgUUID` and network allowlists.

### Coming from the CLI
`claude --desktop --resume <id>`; flag equivalents (model picker, mode selector, add folders, `@` agent). Not in Desktop: `--print`/scripting, agent teams, Code Mode, inline completions, Computer Use on Linux; some slash commands unavailable.

### Troubleshooting
Update and restart, check firewall CDN hosts, Windows Event Viewer, mcp-remote re-auth on SSH hosts, Help → Get Support.

> ⚠️ **Inconsistencies spotted:** version numbers jump widely (v1.x to v18.x) across features; the auto-mode model list arrived truncated; several sentences are missing their link text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Session | Independent conversation with its own context | One separate play-date |
| 2 | Environment | Where Claude runs: local, cloud, SSH, WSL | Which playground |
| 3 | Saved environment | Stored machine + folders + variables | A packed bag ready to go |
| 4 | Permission mode | Autonomy level for edits/commands | How much freedom |
| 5 | `bypassPermissions` | No prompts; sandbox-only | Helper with no rules — only in a padded room |
| 6 | Auto mode classifier | Background check of risky actions | A quiet lifeguard |
| 7 | Suggested prompt | Gray next-prompt hint; Tab accepts | A friend finishing your sentence |
| 8 | Browser pane | In-app browser for previews and sites | A little TV in the workshop |
| 9 | `launch.json` | Dev server configuration file | The recipe for starting your app |
| 10 | `autoPort` | Port-conflict behavior | Pick another seat if yours is taken? |
| 11 | Site approval | Allow once / session / always | Permission slip per website |
| 12 | Clean profile | Browser without your logins | A fresh notebook, no names in it |
| 13 | Diff view comments | Line-level feedback Claude acts on | Sticky notes on homework |
| 14 | Auto-fix | Claude fixes failing CI and trusted review comments | A robot that patches holes |
| 15 | Merge when ready | GitHub auto-merge for the PR | Mail it once the stamps are on |
| 16 | Panes | Movable chat/diff/terminal/etc. windows | Arrangeable LEGO blocks |
| 17 | Session details panel | Cards for env, changes, context | Dashboard on the side |
| 18 | View modes | Normal, Thinking, Verbose | How much of the story you hear |
| 19 | Computer use | Claude controls apps and screen | Claude borrows your mouse |
| 20 | App tiers | View only / Click only / Full access | How much it may touch |
| 21 | Tool preference order | Connector → Bash → browser → simulator → computer use | Use the right tool before the big hammer |
| 22 | Split view | Two sessions side by side | Two TVs at once |
| 23 | Worktree | Isolated Git checkout per session | Each kid gets their own sandbox |
| 24 | Branch prefix | Prepended to worktree branch names | Name tags on everyone's boxes |
| 25 | Archive | Hide a session; may delete its worktree | Putting toys in the attic |
| 26 | Side chat | Question using context, not added to main | Whisper aside |
| 27 | Tasks pane | Shows subagents and background commands | Window into the back room |
| 28 | Cross-session messages | Sessions send labeled cards to each other | Kids passing notes |
| 29 | Remote Control | Continue session from other devices | TV remote for your session |
| 30 | SSH requirements | Arch, libc, SFTP, disk, shell, network | Rules for the friend's house |
| 31 | Host key fingerprint | Proves which machine you reached | Checking ID at the door |
| 32 | ProxyJump / ProxyCommand | Route SSH via a jump host or command | Going through a hallway first |
| 33 | `sshHostCommands` | Command that creates/prints a host | A machine that builds a new playhouse |
| 34 | `sshHostAllowlist` | Managed list of allowed hosts | The list of approved houses |
| 35 | Managed settings / MDM | IT-enforced policy keys | Rules from the principal |
| 36 | `claude --desktop --resume` | Move a CLI session into Desktop | Carry your game to another console |

## Frameworks and mental models

**1. Session setup checklist**
```
Environment → Folder/Repos → Permission mode → Model → Prompt
```

**2. Permission modes**

| Mode | Key | Asks before… |
|---|---|---|
| Manual | `default` | Edits and commands |
| Accept edits | `acceptEdits` | Non-read-only commands |
| Plan | `plan` | Starting work (proposes plan) |
| Auto | `auto` | Nothing routine; classifier guards |
| Bypass | `bypassPermissions` | Almost nothing (sandbox only) |

**3. "Which tool will Claude use?"**
```
Connector? → Bash? → Browser? → iOS Simulator? → else Computer use
```

**4. Computer-use app tiers**

| Tier | Can | Examples |
|---|---|---|
| View only | Screenshots | Browsers, trading apps |
| Click only | Click/scroll | Terminals, IDEs |
| Full | Click, type, drag, shortcuts | Most apps |

**5. Site approval scope**
```
Allow once (this page) < Allow for session (≤24h) < Always allow (saved on device)
```

**6. Archive safety**

| Situation | Risk | Action |
|---|---|---|
| Gitignored files (`.env`) | Deleted with worktree | Copy elsewhere first |
| Untracked files + merged PR | Deleted without asking | Commit first |
| Other uncommitted changes | Kept ~30 days | Unarchive to recover |

**7. SSH long-task survival**
```
Keep computer awake + Desktop signed in + prompt-free key login → task survives
Otherwise → sign-in may expire → task stops (work stays on remote)
```

## Short quotes
1. Bypass permissions: "Only use this in sandboxed containers or VMs." — *Choose a permission mode*
2. Computer use is described as "the broadest and slowest" way to interact. — *When computer use applies*
3. Claude "won't purchase items, create accounts, or bypass CAPTCHAs without your input." — *Approve Claude's actions on a site*
4. On `launch.json` env: "Don't put secrets here since this file is committed to your repo." — *Configuration fields*

## Q&A
1. **What four choices precede a first message?** Environment, folder, permission mode, model.
2. **When does Claude read a mid-run correction?** After the current action completes.
3. **Do suggested prompts cost anything?** Yes, a small background request counts toward usage.
4. **Which modes do cloud sessions support?** Accept edits, Plan and Auto.
5. **How do Pro users enable Bypass mode?** "Allow bypass permissions mode" in Settings > Code.
6. **Where is the dev server config?** `.claude/launch.json`.
7. **What does `autoPort: false` do?** Fails if the port is taken — useful for OAuth/CORS-fixed ports.
8. **Browser pane vs Chrome extension?** Pane = clean profile; extension = your logged-in identity.
9. **How do you submit all diff comments?** Cmd+Enter (macOS) / Ctrl+Enter (Windows).
10. **What does Auto-fix cover locally?** Failing CI plus new review comments from trusted authors.
11. **Why is Merge when ready off in SSH/WSL?** It's disabled there; enable auto-merge on GitHub.
12. **Which view mode shows every tool call?** Verbose.
13. **What macOS permissions does computer use need?** Accessibility and Screen Recording.
14. **What tier do terminals get?** Click only.
15. **How do you stop Claude opening other sessions?** Deny `mcp__ccd_window__open_session_in`.
16. **What happens to gitignored files on archive?** They can be deleted with the worktree.
17. **Why might an overnight SSH task stop?** Claude-account sign-in expires once Desktop disconnects.
18. **Which Linux file holds Desktop MDM policy?** `/etc/claude-desktop/managed-settings.json`, root-owned.
19. **What isn't available in Desktop vs CLI?** `--print` scripting, agent teams, Code Mode, inline completions.

## Flashcards

| Front | Back |
|---|---|
| Toggle Browser pane | Cmd/Ctrl+Shift+B |
| Toggle diff pane | Cmd/Ctrl+Shift+D |
| Close focused pane | Cmd/Ctrl+\ |
| Open side chat | Cmd/Ctrl+; |
| Cycle view modes | Ctrl+O |
| Stop response | Esc |
| New session | Cmd/Ctrl+N |
| Accept suggested prompt | Tab or Right arrow |
| `launch.json` default port | 3000 |
| Turn off auto-verify | `"autoVerify": false` |
| Session-wide site approval max | 24 hours |
| Old Summary view mode | Opens as Normal |
| Computer use toggle | Settings > Capabilities |
| Click-only apps | Terminals, IDEs |
| Split view click | Option/Alt-click session |
| Worktree removal after archive | ~30 days |
| Remote Control command | `/remote-control` |
| Block Remote Control | `disableRemoteControl: true` |
| SSH remote install folder | `~/.claude/remote/` |
| Remote disk space | ~1 GB per user |
| Min glibc on SSH host | 2.17 (or musl) |
| Windows OpenSSH min | 9.4 |
| Block bypass mode (admin) | `permissions.disableBypassPermissionsMode: "disable"` |
| Turn off local sessions | `disableDesktopLocalSessions: true` |
| macOS MDM domain | `com.anthropic.claudefordesktop` |
| CLI → Desktop | `claude --desktop --resume <id>` |
