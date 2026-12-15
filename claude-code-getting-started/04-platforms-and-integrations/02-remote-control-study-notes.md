# Remote Control — Study Notes

> **Source:** [Continue local sessions from any device with Remote Control – Claude Code Docs](https://code.claude.com/docs/en/remote-control)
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
Remote Control links claude.ai/code or the Claude mobile app to a Claude Code session **running on your own machine**. Code runs and files stay local; the browser/phone is just a window. You keep your filesystem, MCP servers, tools and config; `@` autocompletes local paths on the web. All connected devices stay in sync (including subagents and workflows), you can attach photos/files from the phone, and it reconnects after sleep or network drops. Your computer must stay on and the `claude` process must keep running.

### Requirements
- **Plan:** Pro, Max, Ultra, Team, Enterprise. No API keys. Team/Enterprise need an Owner to enable the toggle; custom roles need both *cloud sessions* and *remote control* permissions.
- **Auth:** sign in via `/login` with claude.ai.
- **Endpoint:** not on Bedrock, Google Cloud Agent Platform, Foundry, a non-Anthropic `ANTHROPIC_BASE_URL`, or an enterprise apps gateway.
- **Feature flags:** `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` block it. `DISABLE_TELEMETRY` / `DO_NOT_TRACK` alone are OK (on recent versions) unless the org requires Trusted Devices.
- **Workspace trust:** untrusted folders prompt `Trust <directory>?`; non-terminal stdin/stdout fails.

### Starting a session — three CLI modes
- **Server mode:** `claude remote-control` (alias `claude rc`). Waits for connections, shows a URL; spacebar toggles a QR code. Flags include `--name`, `--remote-control-session-name-prefix`, `-c/--continue`, `--session-id`, `--spawn same-dir|worktree|session`, `--capacity` (default 32), `--[no-]create-session-in-dir`, `--permission-mode`, `--settings <file>`, `--chrome/--no-chrome`, `--debug`, `--debug-file`, `--verbose`. `--sandbox` was removed in v2.1.300 (passing it errors). Global flags placed before `remote-control` mostly aren't passed to spawned sessions.
- **Interactive:** `claude --remote-control` (or `--rc`), optionally with a name.
- **From inside a session:** `/remote-control` (or `/rc`), carries over history. Also works in VS Code (no name argument, no QR) and the Desktop app.
A one-time confirmation is required before first use.

### Status and connecting
An `/rc` footer indicator links to the session; rerun `/remote-control` for URL/QR and to disconnect. Failure reasons: another connection took over, session archived elsewhere, or server no longer reports it. Connect via URL, QR code, or the session list (computer icon, green dot). Title priority: explicit name → `/rename` → last meaningful message → auto name like `myhost-graceful-unicorn`. `/mobile` shows a QR for the app download.

### What connected devices see
Compaction progress and `/clear` resets; disconnect on `/resume` or `/teleport` when a share link exists; switched/pulled conversations arrive without earlier history; cross-session messages; a git diff pane; model and effort changes apply to the local session (`CLAUDE_CODE_EFFORT_LEVEL` pins effort).

### Forking, auto-connect, resuming
- **Fork** a session from the browser (needs v2.1.277+); not possible when busy, in `--spawn session` servers, or in VS Code/SDK-hosted sessions.
- **Auto-connect:** `/config` → *Enable Remote Control for all sessions* (on/off/default). Also toggles in VS Code and Desktop. Settings key precedence: user settings turn it on; managed/MDM forces on; server-managed respects user "off"; project/local settings can only turn it **off**, never on.
- **Resume after stopping server:** within ~4 hours, `claude remote-control`, `--continue` or `--session-id <id>` in the same folder. Interactive sessions resume with `claude --continue`/`--resume`.
- **Spawn mode** can be saved per project; press `w` to toggle same-dir/worktree.

### Connection and security
Outbound HTTPS only, no inbound ports; traffic via the Anthropic API over TLS with multiple short-lived, single-purpose credentials. The transcript is stored on Anthropic servers while connected. Can be disabled with a setting (`disableRemoteControl`); HIPAA or ZDR orgs can't enable it.

### Trusted Devices
Optional (off by default). Requires an **enrolled device** plus a sign-in **≤18 hours old**; refresh via Face ID, Touch ID, Windows Hello or passkey. No biometric data reaches Anthropic — only public key and metadata. Owners enable it org-wide (no per-team scoping, not retroactive); individuals enable it themselves on Pro/Max/Ultra. Devices can be revoked in account settings; admins can "Sign out everywhere".

### Remote Control vs cloud sessions
Same UI; RC runs locally, cloud runs on Anthropic infra. Use RC to continue local work; cloud for no-setup, uncloned repos or parallel jobs.

### Push notifications
Install the app, same account, allow notifications, then `/config` → *Push when Claude decides* and/or *Push when actions required*. Fixes: open app if "No mobile registered", check iOS Focus, Android battery optimization. No pushes while you type in the terminal.

### Limitations (highlights)
One remote session per interactive process (server mode for many); process must keep running (use tmux/screen over SSH); crashed server sessions restart on a message; 403 retries for ~3 min; server mode exits after ~10 min offline; missing attachments get a note; forwarded dialogs (other than permission prompts and questions) expire after 5 min via `dialogExpiry`; many slash commands are local-only, while a listed set works from mobile/web (e.g. `/compact`, `/clear`, `/model sonnet`, `/effort high`, `/mcp`, `/config key=value`).

### Re-authorizing connectors
Run `claude mcp login "claude.ai Slack" --no-browser` on the host machine, open the link, then `/mcp reconnect claude.ai Slack`.

### Troubleshooting
Many named errors: subscription required (API key/token in use), full-scope token required (`CLAUDE_CODE_OAUTH_TOKEN`), stale org info (`claude auth login`), not enabled (`claude doctor`), feature-flag evaluation, non-Anthropic endpoint, org policy (check `disableRemoteControl`, stale Team login, HIPAA, roles, ZDR, Owner toggle), policy unverifiable (network), credential fetch failure (port 443), missing working folder, missing program file, reconnect failures, Trusted Devices enrollment/expiry.

> ⚠️ **Source inconsistencies:** the captured page has many dropped words/links (e.g. "Run /remote-control … to open the status panel", the spawn-mode section and parts of the flag notes are fragmentary). Version numbers are very specific and vary across sections; verify on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Remote Control | Drive a local session from web/phone | A TV remote for your computer's Claude |
| 2 | Local execution | Code and files stay on your machine | The cooking happens in your kitchen |
| 3 | Server mode | `claude remote-control`; serves many sessions | A restaurant waiting for orders |
| 4 | `claude rc` | Alias for server mode | Nickname |
| 5 | Interactive mode | `claude --remote-control` | Normal chat that's also reachable remotely |
| 6 | `/remote-control` / `/rc` | Turn on RC inside a session | Flipping the remote's on switch |
| 7 | Spawn mode | same-dir, worktree or session | Share a desk, own desk, or one guest only |
| 8 | Worktree | Isolated git working copy per session | Each kid gets their own coloring book |
| 9 | `--capacity` | Max concurrent sessions (default 32) | How many seats in the restaurant |
| 10 | Session title order | Name → /rename → last message → auto | How a nametag is chosen |
| 11 | QR code | Scan to open session on phone | A magic picture door |
| 12 | Sync | All devices see the same conversation | Everyone watching the same TV show |
| 13 | Fork | Branch a session into a new one | Taking a copy to try another path |
| 14 | Auto-connect | Enable RC for all sessions via `/config` | Remote always on |
| 15 | Settings precedence | Project files can only turn RC off | A repo can't secretly open your door |
| 16 | Resume window | ~4 hours after server stops | A grace period to pick up |
| 17 | `--session-id` | Bring back one specific session | Calling one friend by name |
| 18 | Outbound-only | No inbound ports opened | You call out; nobody can knock in |
| 19 | Short-lived credentials | Single-purpose expiring tokens | Tickets that expire quickly |
| 20 | Stored transcript | Conversation kept on Anthropic servers while connected | A shared diary for syncing |
| 21 | Trusted Devices | Require enrolled device + recent sign-in | Only your own phone can use the remote |
| 22 | 18-hour rule | Sign-in must be recent | Show your face again every day |
| 23 | Biometric step-up | Face ID/Touch ID/Hello/passkey refresh | A quick fingerprint "it's me" |
| 24 | Push notifications | Phone alerts on finish/decisions | Claude tapping your shoulder |
| 25 | `dialogExpiry` | Deadline for some forwarded dialogs | A timer on a question |
| 26 | Local-only commands | Commands that work only in terminal | Buttons only on the main TV |
| 27 | `claude mcp login --no-browser` | Get connector auth link on host | Printing the key so you can use it elsewhere |
| 28 | `ANTHROPIC_BASE_URL` | Custom endpoint; non-Anthropic blocks RC | Using a different post office |
| 29 | `disableRemoteControl` | Setting that turns RC off | The off switch |
| 30 | `claude doctor` | Diagnoses failed eligibility checks | A doctor checkup |
| 31 | tmux/screen | Keep the process alive over SSH | A babysitter for your terminal |
| 32 | RC vs cloud | Local machine vs cloud infra | Your kitchen vs a restaurant kitchen |

## Frameworks and mental models

**1. Three ways to start**

| Mode | Command | Best for |
|---|---|---|
| Server | `claude remote-control` | Many sessions, phone-first |
| Interactive | `claude --remote-control` | Type locally and remotely |
| In-session | `/remote-control` | Continue what you're doing |

**2. Eligibility checklist**
```
claude.ai login? ─no─> /login
  │yes
Anthropic API endpoint? ─no─> unset Bedrock/BASE_URL
  │yes
Feature-flag vars off? ─no─> unset NONESSENTIAL/FEATURE_FLAGS
  │yes
Org enabled + roles OK? ─no─> ask Owner
  │yes
  ▼ Remote Control works
```

**3. Spawn modes**

| Mode | Files | Risk |
|---|---|---|
| same-dir | Shared | Edit conflicts |
| worktree | Own git worktree | Needs git or hook |
| session | Single session | No extra connections, no forks |

**4. Auto-connect precedence**

| Source | `true` | `false` |
|---|---|---|
| User settings | On (unless overridden) | Off |
| Managed / MDM | Forced on | — |
| Server-managed | On, respects user off; asks | — |
| Project/local | Ignored | Honored |

**5. Trusted Devices gate**
```
Enrolled device  AND  sign-in ≤ 18h  ──> view/steer session
                         └─ older? biometric/passkey refresh
```

**6. RC vs cloud**

| | Remote Control | Cloud session |
|---|---|---|
| Runs on | Your machine | Anthropic cloud |
| Local MCP/tools | Yes | No |
| Laptop off | Stops | Keeps going |

## Short quotes
1. "Claude keeps running locally the entire time" — *Intro*
2. "makes outbound HTTPS requests only and never opens inbound ports" — *Connection and security*
3. "Anthropic never receives or stores fingerprints, face data, or any other biometric information." — *Trusted Devices*
4. "the member's sign-in must be no more than 18 hours old" — *Trusted Devices*
5. "Claude Code skips mobile push notifications" while you type in the terminal — *Mobile push notifications*

## Q&A
1. **Where does code run during Remote Control?** On your own machine.
2. **Can you use an API key?** No; you need a claude.ai subscription login.
3. **Which plans?** Pro, Max, Ultra, Team, Enterprise (Owner enables on Team/Enterprise).
4. **What breaks RC with endpoints?** Bedrock, Google Cloud Agent Platform, Foundry, a non-Anthropic `ANTHROPIC_BASE_URL`, or an enterprise gateway.
5. **What's the server-mode command and alias?** `claude remote-control` / `claude rc`.
6. **How show a QR code in server mode?** Press spacebar.
7. **Difference between same-dir and worktree spawn?** Shared files vs isolated git worktree per session.
8. **Default capacity?** 32 concurrent sessions.
9. **How is the session title chosen?** Explicit name, then `/rename`, then last meaningful message, then auto name.
10. **Can a checked-in project setting turn on RC for everyone?** No; project/local settings can only turn it off.
11. **How long can you resume after stopping the server?** About four hours.
12. **Is any port opened on your machine?** No, outbound HTTPS only.
13. **What does Trusted Devices require?** Enrolled device and sign-in no older than 18 hours.
14. **How do you enable push notifications?** Install the app, allow notifications, then toggle push options in `/config`.
15. **Why keep tmux/screen on a remote host?** So the process survives SSH disconnects.
16. **What happens in server mode after ~10 minutes offline?** The process exits.
17. **How reauthorize a connector from the phone?** Run `claude mcp login "<name>" --no-browser` on the host, open the link, then `/mcp reconnect <name>`.
18. **When to choose cloud instead of RC?** No local setup, uncloned repo, or many parallel tasks.

## Flashcards

| Front | Back |
|---|---|
| Server-mode command | `claude remote-control` |
| Alias | `claude rc` |
| Interactive flag | `--remote-control` / `--rc` |
| In-session command | `/remote-control` / `/rc` |
| Spawn modes | same-dir, worktree, session |
| Default capacity | 32 |
| Resume last server session | `--continue` |
| Resume by ID | `--session-id <id>` |
| Resume window | ~4 hours |
| Removed flag | `--sandbox` (v2.1.300) |
| Toggle spawn while running | press `w` |
| Auto-connect setting | Enable Remote Control for all sessions (`/config`) |
| Project settings can only | Turn RC off |
| Network model | Outbound HTTPS/TLS, no inbound ports |
| Trusted Devices sign-in age | ≤ 18 hours |
| Biometric data stored? | Never; only public key + metadata |
| Push toggles | Push when Claude decides / when actions required |
| Dialog deadline setting | `dialogExpiry` (default 5 min) |
| Server offline give-up | ~10 minutes |
| 403 retry window | Up to 3 minutes |
| Blocking env vars | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` |
| Diagnose eligibility | `claude doctor` |
| Token that can't do RC | `CLAUDE_CODE_OAUTH_TOKEN` / setup-token |
| Turn RC off setting | `disableRemoteControl` |
| App download QR | `/mobile` |
