# Push Events into a Running Session with Channels — Study Notes

> **Source:** [Push events into a running session with channels – Claude Code Docs](https://code.claude.com/docs/en/channels)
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

### What a channel is
A channel is an MCP server that *pushes* events (chat messages, CI results, alerts, webhooks) into a Claude Code session that is already open, so Claude can act while you're away. Channels can be two-way: Claude can reply through the same channel, like a chat bridge. Events only land while the session is running, so always-on use means a background process or persistent terminal. Channels are installed as plugins and configured with your own credentials. When Claude replies, your terminal shows the inbound message and a tool call/confirmation, but the reply text itself appears on the other platform.

Status: **research preview**. Needs Anthropic auth (claude.ai or Console API key); not on Bedrock, Google Cloud's Agent Platform or Microsoft Foundry. Team/Enterprise orgs must turn it on. Feature-flag fetching must stay on.

### Supported channels
Telegram, Discord and iMessage ship in the preview, all as plugins from `claude-plugins-official` (pre-built plugins are Bun scripts).
- **Telegram:** create a bot via BotFather → `/plugin install telegram@claude-plugins-official` → `/telegram:configure <token>` (stored in `~/.claude/channels/telegram/.env`) → restart with `claude --channels plugin:telegram@claude-plugins-official` → message the bot, get a pairing code → `/telegram:access pair <code>` → `/telegram:access policy allowlist`.
- **Discord:** create a bot, enable Message Content Intent, generate an invite URL with permissions (view channels, send messages, threads, history, attach files, reactions) → install, `/discord:configure <token>`, restart with `--channels`, DM the bot, pair, set allowlist policy.
- **iMessage (macOS):** grant Full Disk Access → install → restart with `--channels plugin:imessage@...`. Messaging yourself works instantly (self-chat skips access control). Add others with `/imessage:access allow <handle>` (phone in +country format or Apple ID email).
- Install troubleshooting: marketplace missing → `/plugin marketplace add anthropics/claude-plugins-official`; plugin not found → `/plugin marketplace update claude-plugins-official`. Choose **user scope** at install. You may need `/reload-plugins` to expose the configure command.

### Quickstart (fakechat)
Fakechat is an official demo channel: a localhost chat UI with no auth. Prereqs: authenticated Claude Code, Bun installed (`bun --version`), and admin enablement for managed orgs. Install `fakechat@claude-plugins-official`, restart with `--channels plugin:fakechat@claude-plugins-official`, open the local UI and type. The terminal shows an inbound line (`← fakechat · web: ...`) while the model receives a `<channel source="...">` event. Several plugins can be passed to `--channels`, space-separated.

Permission prompts pause the session while you're away; channels that support permission relay can forward them for remote approve/deny. `--dangerously-skip-permissions` avoids most prompts but only in trusted environments. In non-interactive (`-p`) mode, tools needing terminal input (multiple-choice questions, plan approval) are disabled.

### Security
Telegram/Discord/iMessage plugins check a **sender allowlist**. Telegram and Discord seed it through pairing; iMessage auto-allows self and adds others by handle. Being listed in `.mcp.json` isn't enough — a server must also be named in `--channels`. Anyone allowlisted can approve/deny tool use via relay, so allowlist only people you'd trust with that power.

### Enterprise controls
Two managed settings users can't override:
- `channelsEnabled` — master switch. Off blocks everything, including the development flag.
- `allowedChannelPlugins` — replaces Anthropic's default allowlist with a list of `{marketplace, plugin}` entries.

Defaults: claude.ai Team/Enterprise blocked until an Owner enables; Console API-key orgs allowed unless they deploy managed settings; Pro/Max/Ultra available without the setting. In every case a user must still opt in per session with `--channels`. If disabled, the MCP server still connects and its tools work, but channel messages don't arrive (startup warning). An empty `allowedChannelPlugins` array blocks listed plugins but the dev flag can still bypass it; leave `channelsEnabled` unset to block that too.

### Research preview
Flag syntax and protocol may change. Neither `--channels` nor `--dangerously-load-development-channels` appears in `claude --help`, though both work. Only allowlisted plugins register; others start normally but silently don't register (startup notice explains). Use the development flag to test channels you build.

### How channels compare
Cloud sessions (fresh sandbox), Claude Tag (spawn cloud session from an @Claude mention), standard MCP (Claude pulls on demand), Remote Control (you drive local session remotely). Channels fill the gap: **push from non-Claude sources into your already-running local session** — e.g. a phone chat bridge or a webhook receiver for CI/error trackers.

### Next steps
Build your own channel; Remote Control; session-scoped scheduled tasks for polling.

> **Inconsistency flag:** The page text says several things rendered without their link targets (e.g. "see ." and "requires ."), so some cross-references are missing in the captured copy. Also, the enterprise section says Console orgs are "permitted by default" yet blocked once managed settings are deployed — these are consistent but easy to misread.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Channel | MCP server that pushes events into a running session | A doorbell that rings inside Claude's room |
| 2 | Push vs pull | Channels push; standard MCP is queried by Claude | Mail delivered vs. going to the post office |
| 3 | Two-way channel | Claude can reply back through the same channel | A walkie-talkie, not a radio |
| 4 | Research preview | Early feature; syntax may change | A toy still being tested |
| 5 | `--channels` | Flag that opts channel plugins into this session | Telling Claude which doorbells to listen to |
| 6 | `plugin:<name>@<marketplace>` | Format for naming a channel plugin | The toy's name plus its shop |
| 7 | claude-plugins-official | Anthropic's official plugin marketplace | The official toy store |
| 8 | User scope | Install option making plugin available in all projects | Toy you carry to every room |
| 9 | `/reload-plugins` | Applies newly installed plugins | Turning it off and on again |
| 10 | Configure command | e.g. `/telegram:configure <token>` stores bot token | Giving Claude the bot's key |
| 11 | `.env` under `~/.claude/channels/` | Where tokens are saved | A locked drawer for keys |
| 12 | BotFather | Telegram's bot creation tool | The bot birth office |
| 13 | Message Content Intent | Discord setting letting bots read message text | Permission to read letters, not just envelopes |
| 14 | Full Disk Access | macOS permission iMessage plugin needs | Letting Claude open the Messages drawer |
| 15 | Pairing code | Code the bot sends to link your account | A secret handshake |
| 16 | `/…:access pair <code>` | Adds your sender ID to the allowlist | Writing your name on the guest list |
| 17 | Allowlist policy | Only listed senders get through | Bouncer with a list |
| 18 | Self-chat bypass | iMessage to yourself skips access control | You can always enter your own house |
| 19 | Fakechat | Localhost demo channel, no auth | A pretend phone for practice |
| 20 | Bun | JS runtime the pre-built plugins run on | The engine the toy needs |
| 21 | Channel event tag | Model sees `<channel source="...">` | A label saying who rang |
| 22 | Permission relay | Forwarding approval prompts to you remotely | Claude texting you "may I?" |
| 23 | `--dangerously-skip-permissions` | Skips most prompts; trusted envs only | Leaving every door unlocked |
| 24 | `channelsEnabled` | Managed master switch | The main power switch |
| 25 | `allowedChannelPlugins` | Org-defined list replacing default allowlist | The school's approved toy list |
| 26 | Managed settings | Admin settings users can't override | House rules from parents |
| 27 | `--dangerously-load-development-channels` | Loads unapproved channels for testing | A testing pass for homemade toys |
| 28 | Chat bridge | Phone chat ↔ local session | Talking to Claude from the bus |
| 29 | Webhook receiver | CI/monitoring events land in session | A fire alarm wired to Claude |
| 30 | Persistent session | Background/long-lived process to keep receiving | Leaving the radio on all night |

## Frameworks and mental models

**1. Setup pipeline (any chat channel)**
```
Create bot ─> /plugin install X@claude-plugins-official ─> /X:configure <token>
   ─> restart: claude --channels plugin:X@... ─> message bot ─> pair ─> allowlist
```

**2. Which "outside" feature?**

| You want | Use |
|---|---|
| Fresh sandbox for async work | Cloud session |
| Kick off from team chat | Claude Tag |
| Claude queries a system on demand | Standard MCP |
| Steer your session from phone | Remote Control |
| External events into your open session | Channels |

**3. Three gates before a message arrives**
```
Org gate (channelsEnabled / allowedChannelPlugins)
   └─> Session gate (named in --channels)
         └─> Sender gate (allowlist / pairing)
               └─> event reaches Claude
```

**4. Default availability by plan**

| Plan | Default |
|---|---|
| Pro / Max / Ultra | Available; opt in per session |
| Console API key, no managed settings | Allowed |
| Console with managed settings | Blocked until set |
| claude.ai Team / Enterprise | Blocked until Owner enables |

**5. Install error triage**

| Message | Fix |
|---|---|
| Marketplace not found | `/plugin marketplace add anthropics/claude-plugins-official` |
| Plugin not found in marketplace | `/plugin marketplace update claude-plugins-official` |
| Configure command missing | `/reload-plugins` |

**6. Where the reply shows**
Terminal: inbound message + tool call + "sent". Other platform: actual reply text.

## Short quotes
1. "Events only arrive while the session is open" — *Overview*
2. "Being in .mcp.json isn't enough to push messages" — *Security*
3. "only allowlist senders you trust with that authority" — *Security*
4. "no channel runs until a user opts it in for the session" — *Enterprise controls*
5. "The flags work even though they aren't listed." — *Research preview*

## Q&A
1. **What is a channel?** An MCP server that pushes events into your already-running Claude Code session.
2. **Which channels ship in the preview?** Telegram, Discord and iMessage, plus the fakechat demo.
3. **Why might no events arrive?** The session isn't open, the plugin isn't named in `--channels`, the org hasn't enabled channels, or the sender isn't allowlisted.
4. **Which providers don't support channels?** Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry.
5. **Where is the Telegram token stored?** `~/.claude/channels/telegram/.env`.
6. **How do Telegram/Discord add you to the allowlist?** The bot sends a pairing code; you run `/…:access pair <code>`.
7. **How is iMessage different?** Self-messages bypass the gate; others are added with `/imessage:access allow`.
8. **What does fakechat need?** Authenticated Claude Code, Bun, and admin enablement if in a managed org.
9. **What happens if Claude hits a permission prompt while you're away?** The session pauses unless the channel relays the prompt to you.
10. **What's disabled in `-p` mode with channels?** Tools needing terminal input, like multiple-choice questions and plan approval.
11. **What do the two managed settings do?** `channelsEnabled` is the master switch; `allowedChannelPlugins` replaces the approved plugin list.
12. **What happens if `channelsEnabled` is off?** The MCP server connects and tools work, but channel messages don't arrive.
13. **How do you block even the development flag?** Leave `channelsEnabled` unset (an empty allowlist alone doesn't block it).
14. **What if you pass a non-allowlisted plugin?** Claude Code starts but the channel doesn't register; the startup notice says why.
15. **Why don't the flags show in `claude --help`?** They're hidden during the research preview.
16. **Why be careful with the allowlist?** Allowlisted senders can approve or deny tool use in your session.

## Flashcards

| Front | Back |
|---|---|
| Channel = ? | MCP server pushing events into a live session |
| Flag to enable channels per session | `--channels plugin:<name>@<marketplace>` |
| Official marketplace name | `claude-plugins-official` |
| Install scope to choose | User scope |
| Runtime for pre-built plugins | Bun |
| Telegram bot creator | BotFather |
| Discord setting to enable | Message Content Intent |
| iMessage macOS permission | Full Disk Access |
| Pair command | `/telegram:access pair <code>` |
| Lock to allowlist | `/…:access policy allowlist` |
| Add iMessage contact | `/imessage:access allow <handle>` |
| Demo channel | fakechat (localhost) |
| Master switch setting | `channelsEnabled` |
| Custom plugin list setting | `allowedChannelPlugins` |
| Dev testing flag | `--dangerously-load-development-channels` |
| Team/Enterprise default | Blocked until Owner enables |
| Pro/Max default | Available, opt in with `--channels` |
| Is `.mcp.json` enough? | No, must also be in `--channels` |
| Where reply text appears | On the other platform, not the terminal |
| Channels vs Remote Control | Events pushed in vs you driving remotely |
