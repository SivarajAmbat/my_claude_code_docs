# Claude Code on mobile — Study Notes

> **Source:** [Claude Code on mobile – Claude Code Docs](https://code.claude.com/docs/en/mobile)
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
The Claude app (iOS, Android, iPad uses the iOS app) is a **client** for Claude Code sessions: cloud sessions or local sessions via Remote Control.

### Get the app
Run `/mobile` (or `/ios`, `/android`) to show a QR for claude.ai/mobile, which routes to the right store. Sign in with the same claude.ai account and org. API keys (Console) and third-party providers like Bedrock can't reach cloud sessions or Remote Control. Tap **Code** in navigation, or open claude.ai/code/new. No Code tab usually means your plan/org doesn't include it.

### Three ways to work from the phone
- **Cloud sessions** — GitHub repo, keeps running after you pocket the phone.
- **Projects** — a coordinating conversation with parallel threads.
- **Remote Control** — your own machine's session; needs the machine on with Claude Code/Desktop running; reconnects after sleep.

### Cloud sessions
Pick repo and branch, describe task, submit. Sessions started on laptop can be reviewed on phone and vice versa. Steer, answer questions, or ask Claude to watch a PR and fix CI/review comments.

### Remote Control from the phone
Start with `claude remote-control` or `/remote-control`, then scan QR or pick from the session list. Photos are seen directly and also saved under `~/.claude/uploads/`; other files are downloaded and passed as `@` references.

### Push notifications
With Remote Control active, pushes arrive when long tasks finish or a decision is needed; you can request one in a prompt. Two `/config` toggles (details on the Remote Control page).

### Deep links
Prefill `https://claude.ai/code/new` with query parameters: `q` (alias `prompt`), `repo` (owner/name), `branch` (needs repo), `mode` (`plan`, or `code` = Accept edits for cloud / Manual for RC), `model` (needs recent app versions). The app ignores `model` if the user can't pick it, the org sets the model, or it would grant Auto mode access. Values must be URL-encoded. Without the app, the browser opens and ignores mode and model.

### Limitations
Local-only commands like `/plugin` and `/resume` don't work. Permission modes: cloud = Accept edits, Plan, Auto; RC = Manual, Accept edits, Plan, Auto. **Bypass permissions can't be chosen** from the app.

> ⚠️ **Source inconsistencies:** the captured page drops several link texts (e.g. "URL-encode each value, with spaces written as  rather than" is missing the actual characters, presumably `%20` vs `+`; the browser-fallback sentence is truncated). Some Android accounts also ignore `mode=code`, which conflicts slightly with the parameter table.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude app | iOS/Android client for Claude Code | Claude in your pocket |
| 2 | Client | Front end that connects to a session elsewhere | A window, not the house |
| 3 | `/mobile` | Shows QR to download the app | A magic picture to the app store |
| 4 | `/ios`, `/android` | Same as `/mobile` | Other names for the same trick |
| 5 | claude.ai/mobile | Link that routes to the right store | A sign pointing to the right shop |
| 6 | Same account rule | Sign in with your claude.ai account and org | Use the same library card |
| 7 | Code tab | App area for sessions | The coding room in the app |
| 8 | claude.ai/code/new | Start a new Code session | Fresh page |
| 9 | Cloud session | Runs on Anthropic-managed cloud | Claude working at the office |
| 10 | Project | Coordinated parallel threads | A team captain on your phone |
| 11 | Remote Control | Drive a session on your computer | TV remote for home Claude |
| 12 | Machine must stay on | RC needs local process running | Can't remote a TV that's unplugged |
| 13 | Photo attachments | Seen directly; saved to `~/.claude/uploads/` | Showing Claude a picture |
| 14 | File attachments | Downloaded and passed as `@` references | Mailing a file to the computer |
| 15 | Push notifications | Alerts when done or decision needed | A tap on your shoulder |
| 16 | PR watching | Claude fixes CI failures/review comments | A helper fixing homework notes |
| 17 | Deep link | Prefilled new-session URL | A pre-filled form |
| 18 | `q` / `prompt` | Prompt text parameter | What to say |
| 19 | `repo` | owner/name to select | Which toy box |
| 20 | `branch` | Branch to select; needs repo | Which drawer in the box |
| 21 | `mode` | plan or code | How careful Claude should be |
| 22 | `model` | Model ID for that session only | Which helper to send |
| 23 | Auto-mode safeguard | Links can't grant Auto mode access | A link can't hand out VIP passes |
| 24 | URL encoding | Escaping values in links | Writing spaces in secret code |
| 25 | Local-only commands | e.g. `/plugin`, `/resume` not in app | Buttons only on the big computer |
| 26 | Permission modes on mobile | No Bypass permissions | No "skip all checks" button |

## Frameworks and mental models

**1. Which mobile mode?**

| Need | Pick |
|---|---|
| Keeps going with laptop closed, GitHub repo | Cloud session |
| Stream of related work | Project |
| Needs local files/tools/MCP | Remote Control |

**2. Phone ↔ where the work runs**
```
Phone app ──> Cloud session ──> Anthropic cloud
          ──> Project ──> cloud threads (+ optional local thread)
          ──> Remote Control ──> your computer (must be on)
```

**3. Deep link builder**
```
https://claude.ai/code/new ? repo=owner/name & branch=… & mode=plan|code & model=… & q=<encoded prompt>
```

**4. Permission modes by session type**

| Mode | Cloud | Remote Control |
|---|---|---|
| Manual | — | ✓ |
| Accept edits | ✓ | ✓ |
| Plan | ✓ | ✓ |
| Auto | ✓ | ✓ |
| Bypass permissions | ✗ | ✗ |

**5. Attachment flow (RC)**
```
Photo ─> Claude sees it + saved in ~/.claude/uploads/
Other file ─> downloaded locally ─> @file reference
```

## Short quotes
1. The app "is a client for Claude Code sessions" — *Intro*
2. "Remote Control needs your machine on with Claude Code or the Desktop app running." — *Work from your phone*
3. "You can't select Bypass permissions from the app" — *Limitations*
4. "the app doesn't let a link give anyone access to Auto mode" — *Start a session from a link*

## Q&A
1. **What does the app connect to?** Cloud sessions, projects, or local sessions via Remote Control.
2. **How to get the app quickly from the CLI?** Run `/mobile` (or `/ios`/`/android`) and scan the QR.
3. **Can you use a Console API key?** No; cloud sessions and RC need a claude.ai account.
4. **Missing Code tab?** Your plan or org may not include these features.
5. **Laptop will be off — which option?** Cloud sessions or a project.
6. **When use Remote Control?** When work needs your local filesystem, tools or MCP servers.
7. **What happens to photos sent over RC?** Claude sees them; they're also saved in `~/.claude/uploads/`.
8. **And other files?** Downloaded to your machine and passed as `@` references.
9. **When do push notifications arrive?** When a long task finishes or Claude needs a decision, with RC active.
10. **What does `mode=code` mean?** Accept edits for cloud, Manual for Remote Control.
11. **Does a `model` link change the recipient's default?** No, it only affects that session.
12. **When is `model` ignored?** User can't pick it, org sets model, or it would unlock Auto mode.
13. **Which commands don't work in the app?** Local-only ones like `/plugin` and `/resume`.
14. **Which permission mode is never available in the app?** Bypass permissions.

## Flashcards

| Front | Back |
|---|---|
| App platforms | iOS, Android (iPad uses iOS app) |
| QR command | `/mobile` (`/ios`, `/android`) |
| Store router URL | claude.ai/mobile |
| New session URL | claude.ai/code/new |
| App section | Code tab |
| Runs with laptop closed | Cloud sessions, projects |
| Needs machine on | Remote Control |
| Photo save path | `~/.claude/uploads/` |
| Non-photo files become | `@` file references |
| Prompt param | `q` (alias `prompt`) |
| Repo format | owner/name |
| `branch` requires | `repo` |
| `mode=plan` | Plan mode |
| `mode=code` | Accept edits (cloud) / Manual (RC) |
| `model` scope | That session only |
| Unavailable mode | Bypass permissions |
| Cloud modes | Accept edits, Plan, Auto |
| RC modes | Manual, Accept edits, Plan, Auto |
| Local-only examples | `/plugin`, `/resume` |
