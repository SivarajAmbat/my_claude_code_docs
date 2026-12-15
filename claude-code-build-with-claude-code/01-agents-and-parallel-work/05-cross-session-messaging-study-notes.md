# Message your other Claude Code sessions — Study Notes

> **Source:** [Message your other Claude Code sessions – Claude Code Docs](https://code.claude.com/docs/en/cross-session-messaging)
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
Cross-session messaging lets one Claude Code session send a short text note to another of your sessions: on the same machine, on another machine you own, or in the cloud. Only text travels. History and files never go across. It is on by default once the version is new enough: v2.1.224+ on macOS/Linux/WSL 2, v2.1.234+ on native Windows.

### When to use it
- Pass on a finding or decision (for example, a breaking change) to the session working in the affected area.
- Keep parallel worktrees in sync about what has landed.
- Get status back from long-running work, such as a migration or a test run.
- Reach sessions on other machines or in the cloud.

### Sending a message
Claude uses two tools by itself: `ListAgents` to find targets and `SendMessage` to send. You never call them directly. Claude may send on its own initiative, or you prompt it in plain language. Claude writes the wording. You can name a target with an `@` mention and typeahead (v2.1.232+). Names with spaces need quotes, e.g. `@"release notes"`. Remote/cloud sessions show up in the typeahead only after Claude has listed them once. If a name is ambiguous, Claude asks which session you mean.

### Delivery
A busy receiver reads the message between tool calls. An idle receiver starts a new turn. Messages arrive as plain text, and @-mentions inside them attach nothing. The sender can refuse a message before it leaves: too large, burst limit hit, target can't receive, or the reply target fails a safety check. The receiver then delivers, **holds** or **refuses** it according to its inbound rules. A delivered message counts toward usage like a typed prompt. Permissions stay per-session. Claude is told never to ask a peer to do something its own session would block.

### Idle notices
Claude can subscribe (via `notify_when_idle` on `SendMessage`) to get **one** notice when a local session next goes idle or exits. This needs v2.1.236+ in both sessions. A standalone subscription costs no tokens in the watched session. The subscription expires after 12 hours. Refuse/hold settings reduce or block the notice. Only the main conversation can subscribe, and only to local sessions.

### Seeing reachable sessions
`/list-agents` (alias `/peers`) lists subagents, teammates, other local sessions (only those that bind an inbox socket), cloud sessions and Remote Control sessions on other machines (the last two only while connected to Remote Control). While on Remote Control, some local details are hidden from the output, such as working directories and names that can't be attributed to a person. Duplicate names get a short identifier.

### Other machines
- Same machine: per-session socket (Unix) or named pipe (Windows). It never passes through Anthropic servers.
- Other machine: goes through Anthropic servers via Remote Control (v2.1.225+ to start a conversation).
- Cloud: goes through Anthropic servers.

`offline` sessions get the message after they reconnect. "Can't receive" sessions are refused up front, and the result reads "Not sent". Container↔host and WSL 2↔native Windows can't reach each other. Cloud sessions can't reply through SendMessage, so read their transcript instead. Other-machine replies need you to be connected to Remote Control before sending.

### Safety of incoming messages
A message can't approve permission prompts. Slash commands in it (like `/compact`) are not run. Permission prompts still appear as normal.

### How it looks
A dim one-line preview such as "Message from @name: …". Expand it with Ctrl+O (the transcript viewer, v2.1.309+), by clicking in fullscreen mode, or by running with `--verbose`. Claude always reads the full text.

### Controlling inbound
`crossSessionInbound`: `accept` / `hold` / `refuse`. You can also set it in `/config` under "Messages from your other sessions" (v2.1.232+). The `/config key=value` shorthand is rejected for this key. If nothing is set, the default depends on permission-mode class:
- A prompting receiver delivers messages, but holds those from a sender that bypasses permissions.
- A bypassing receiver holds messages, unless the sender also bypasses.

Held messages open an approval dialog. Unanswered dialogs expire after `dialogExpiry` (5 min default). The Desktop app can't show the dialog. At most 100 messages are held, and the oldest are dropped first.

### Non-interactive sessions
Background-style headless workers bind a socket and can receive. One non-interactive mode doesn't bind it, so the page text implies print-style runs can't receive (the exact mode names were missing from the fetched text). Held messages expire on the dialog deadline unless `dialogExpiry` is `"never"`. To let an unattended worker accept messages, set `crossSessionInbound: accept` in that worker's own settings.

### Inbox socket
The path is shown in `/status` → Peer address (`uds:` prefix) and exported as an env var before hooks run. The token is in `CLAUDE_CODE_MESSAGING_TOKEN`. On Windows the first line must be an auth JSON line; on Unix it's optional. Connections idle for more than 30 s without a complete line are closed. Messages that the session's own child processes post back are trusted when verified (by process evidence or the token). Sandbox Unix-socket settings control whether Bash can reach the socket. On Unix the fallback directory is `/tmp/cc-socks-<uid>`.

### Restricting
- `isolatePeerMachines: true` asks for approval before any off-machine send, even in bypass mode. A `true` from any scope wins.
- Stop receiving with `crossSessionInbound: refuse`. Stop sending with deny rules for `SendMessage` and `ListAgents`. Denying `SendMessage` also breaks messaging to subagents and teammates.
- A refusing session looks unchanged in `/status`, so check its settings files to confirm.

### Availability & limitations
Local messaging works on all providers (Bedrock, Foundry and others need v2.1.248+). Off-machine messaging needs a claude.ai login plus Remote Control; it doesn't work with an API key or third-party providers. Limits: plain text only; about 1M characters per message; burst refusals; loop throttling (50 queued); slow loops can run up usage; sending pauses after long exchanges; long reply chains can be cut off.

> ⚠️ **Inconsistency flag:** the fetched page has blank link text in several places (e.g. the delivered-message usage reference, flag names for non-interactive modes and the env var name for the socket path). Some details here are inferred from context. The transcript-viewer requirement (v2.1.309) is much later than the other version gates, which is worth double-checking.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Cross-session messaging | Text messages between your Claude Code sessions | Passing notes between classrooms |
| 2 | `ListAgents` | Tool Claude uses to find reachable sessions | Looking at the class list |
| 3 | `SendMessage` | Tool Claude uses to send (and subscribe) | Handing over the note |
| 4 | `@` mention | Typeahead to name the target session | Writing a name on the envelope |
| 5 | Quoted name | `@"name with spaces"` for odd characters | Putting a long name in quotes |
| 6 | Mid-turn delivery | Read between tool calls while busy | Reading a note between tasks |
| 7 | Idle delivery | Starts a new turn in an idle session | A note that wakes you up |
| 8 | Held message | Set aside until approved | A note kept at the front desk |
| 9 | Refused message | Dropped, not delivered | A note thrown away |
| 10 | `notify_when_idle` | One-time notice when a session goes idle/exits | "Tell me when you're done" |
| 11 | 12-hour expiry | Idle subscriptions lapse after 12 h | The promise runs out |
| 12 | `/list-agents` / `/peers` | Shows reachable sessions | Who can I talk to? |
| 13 | Subagents | Agents inside the current session | Helpers in your room |
| 14 | Teammates | Agent team members of this session | Your group project buddies |
| 15 | Remote Control | Connection that reaches other machines/cloud | A walkie-talkie to other houses |
| 16 | `offline` status | Remote link dropped; delivery after reconnect | Friend's phone is off, gets it later |
| 17 | Inbox socket | Per-session local socket/named pipe | Each session's mailbox |
| 18 | Peer address | `/status` row showing the inbox path | The mailbox's street address |
| 19 | `CLAUDE_CODE_MESSAGING_TOKEN` | Per-session token for auth line | Secret knock |
| 20 | Own-child message | Verified post from the session's hook/Bash | Your own kid's note, trusted |
| 21 | `crossSessionInbound` | `accept`/`hold`/`refuse` inbound policy | Door rule: open, wait, locked |
| 22 | Permission-mode class | Prompting vs bypassing groups | Careful kids vs. kids with a hall pass |
| 23 | Approval dialog | Prompt to approve/deny a held message | "Let this note in?" |
| 24 | `dialogExpiry` | Deadline for held messages (5 min default) | The waiting timer |
| 25 | 100-message hold cap | Oldest held messages dropped past 100 | Front desk only has 100 slots |
| 26 | `isolatePeerMachines` | Approve before off-machine sends | Ask before mailing abroad |
| 27 | Deny rules | Block `SendMessage`/`ListAgents` | Take away the pen |
| 28 | Size cap | ~1M characters for local messages | Note can't be a whole book |
| 29 | Burst limit | Too many quick sends refused at sender | Don't spam the mailbox |
| 30 | Loop throttling | Rate limits, duplicate drop, 50 queued | Stop two kids passing notes forever |
| 31 | Not sent / Not delivered | Result prefixes for blocked sends | The "returned mail" stamp |
| 32 | Container/WSL boundary | Host↔container, WSL↔Windows can't talk | Different buildings, no hallway |

## Frameworks and mental models

**1. Message path by location**

| Target | Transport | Anthropic servers? |
|---|---|---|
| Same machine | Socket / named pipe | No |
| Other machine | Remote Control | Yes |
| Cloud | Direct to cloud session | Yes |

**2. Lifecycle of a message**
```
Claude writes → sender checks (size, burst, can-receive, safety)
   → transport → receiver inbound rules → Delivered | Held | Refused
   → (Held) approval dialog → Approve / Deny / expire
```

**3. Default inbound matrix (no setting)**

| Receiver \ Sender | Prompting | Bypassing |
|---|---|---|
| Prompting | Deliver | Hold |
| Bypassing | Hold | Deliver |

**4. Two-direction off switch**

| Want | Control |
|---|---|
| Stop receiving | `crossSessionInbound: refuse` |
| Stop sending/listing | deny `SendMessage`, `ListAgents` |
| Gate off-machine | `isolatePeerMachines: true` |

**5. Troubleshooting ladder**
```
/list-agents unknown? → no feature (check claude --version, OS, provider)
Works but no arrival? → deny rules / inbound hold-refuse / Remote Control
                         not connected / offline / "Not sent" / long-chain pause
```

**6. Trust boundary for incoming text**: it can't approve prompts, can't run commands, and the normal permission prompts still apply.

## Short quotes
1. "A message is a piece of text one Claude writes to another" — *intro*
2. "Permission boundaries stay per-session." — *Message delivery*
3. "a message from another session never counts as your consent" — *How a session treats an incoming message*
4. "The preview shortens only what you see." — *What a message looks like*
5. "Receiving and sending are separate controls" — *Turn off cross-session messaging*

## Q&A
1. **What crosses between sessions?** Only plain text that Claude writes. No history and no files.
2. **Minimum versions?** v2.1.224 on macOS/Linux/WSL 2, and v2.1.234 on native Windows.
3. **Which tools does Claude use?** `ListAgents` to discover and `SendMessage` to send.
4. **How do you name a target?** With an `@` mention from the typeahead (v2.1.232+), quoting names that contain spaces.
5. **What happens if the receiver is idle?** Claude Code starts a new turn with the message.
6. **Three receiver outcomes?** Delivered, held, refused.
7. **Can a message approve a permission prompt?** No. It never counts as your consent.
8. **How long does an idle subscription last?** 12 hours, after which it is dropped.
9. **Who can subscribe to idle notices?** Only the main conversation's Claude, and only for local sessions.
10. **Does local messaging use Anthropic servers?** No. It goes over a per-session socket or named pipe.
11. **Why might a cloud session not appear?** This session isn't connected to Remote Control.
12. **Can cloud sessions reply?** Not through SendMessage. Read the cloud transcript instead.
13. **What is the default when the receiver bypasses permissions?** Hold, unless the sender also bypasses.
14. **What does `dialogExpiry` control?** How long a held message waits (5 min default; `"never"` keeps it).
15. **How do you require approval for off-machine sends?** `isolatePeerMachines: true`, which applies even in bypass mode.
16. **Side effect of denying `SendMessage`?** It also blocks messaging to subagents and teammates.
17. **How do you confirm a session is refusing?** Check its settings files. Status shows no change.
18. **What's required on the Windows socket?** A first-line auth JSON carrying `CLAUDE_CODE_MESSAGING_TOKEN`.

## Flashcards

| Front | Back |
|---|---|
| Inbound setting key | `crossSessionInbound` |
| Its three values | accept / hold / refuse |
| List reachable sessions | `/list-agents` or `/peers` |
| Subscribe input | `notify_when_idle` |
| Idle subscription lifetime | 12 hours |
| Default held-message deadline | 5 minutes (`dialogExpiry`) |
| Max held messages | 100 (oldest dropped) |
| Max queued accepted | 50 |
| Local message size cap | ~1M characters |
| Off-machine approval key | `isolatePeerMachines` |
| Socket token env var | `CLAUDE_CODE_MESSAGING_TOKEN` |
| Where to see inbox path | `/status` → Peer address |
| Unix fallback socket dir | `/tmp/cc-socks-<uid>` |
| Idle connection timeout on socket | 30 seconds |
| Expand a preview | Ctrl+O |
| Show full text always | `--verbose` |
| Result when target can't receive | begins "Not sent" |
| Who can't talk to each other | host↔container, WSL 2↔native Windows |
| Off-machine needs | claude.ai sign-in + Remote Control |
| Third-party provider local min version | v2.1.248 |
| Commands inside a message | Arrive as text, never run |
| Stop a background loop | Attach and run `/stop` |
