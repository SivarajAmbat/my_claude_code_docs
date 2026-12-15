# Share a Cloud or Remote Control Session — Study Notes

> **Source:** [Share a cloud or Remote Control session – Claude Code Docs](https://code.claude.com/docs/en/share-sessions)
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

### Purpose
You can share a cloud or Remote Control session through a link so that others can read the conversation. Sharing claude.ai chats is covered on a separate page.

### What recipients see
The whole conversation so far, including tool calls and their results:
- prompts, images, attached file names, Claude's replies **and thinking**
- file contents Claude read or edited, and the commands run with their output
- **credentials** that appear anywhere in the content
- GitHub search results, which can include private repos the recipient can't open
- connector results (emails, docs, Slack messages)
- web pages read and screenshots taken
- names of connectors, skills and plugins that were used or looked up

Your display name is shown (Pro/Max/Ultra users can hide it). Messages added after sharing are visible too, until you stop sharing.

**Remote Control extras:** contents of local files Claude read, even outside the starting folder, and pages opened through Claude in Chrome, including sites where you're signed in.

### How to share
Open **Share**, choose **Team** or **Public** (whichever your plan offers), **Copy link**, then send it. Review the conversation before you share, and expand the tool calls. The server blocks some sessions, but a session it allows can still contain sensitive content.

### Plan differences
- **Team/Enterprise:** Private or Team visibility. Recipients need GitHub access to every private repo in a cloud session. Remote Control links may open without repo access.
- **Pro/Max/Ultra:** Private or Public. Anyone signed in to claude.ai who has the link may be able to open it. **Require repository access** is off by default. Turn it on, or turn off **Show your name**, under Shared Code sessions → Manage.

### Stop sharing
Set the session back to **Private**. The link keeps working even after you archive the session, turn off Remote Control or close the terminal, or leave the org (for Team links).

### Troubleshooting
- **Share is dimmed ("Sharing is disabled by your organization"):** an Owner needs to enable Share cloud sessions. This also covers Remote Control. Some compliance configurations block sharing regardless.
- **"This session can't be shared":** retrying won't help. Example: on Team/Enterprise, sessions with uploaded (bundled) code can't be shared. Start a new session from an un-uploaded github.com repo instead.
- **Links stop opening:** the session is Private, the recipient isn't signed in or is outside the org, missing repo access, uploaded or non-GitHub code, a stale link (Public links change when you re-share), the org setting is off, or a plan change. After an upgrade, Team rules apply. After a downgrade to Free, upgrading again restores the link.
- **Can't be restored:** the session was deleted, became unshareable, the personal account was moved into an org, or Anthropic disabled the link (e.g. after an abuse or copyright review). In that last case re-sharing fails with "Couldn't share this session. Try again."

> ⚠️ **Source notes:** the opening sentence and a few links were cut off in the fetched text (e.g. "share a  first", "ask an  to turn on"). The page also says recipients see Claude's "thinking", which is worth knowing because it can contain reasoning about secrets.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Shared session | Read-only link to a cloud or RC conversation | Letting a friend read your diary page |
| 2 | Cloud session | Session running on cloud infrastructure | Work done in the cloud workshop |
| 3 | Remote Control session | Local session reachable from other devices | Your computer's work, viewable remotely |
| 4 | Tool calls & results | Commands, file reads and outputs visible to readers | Every step you took, not just the answer |
| 5 | Thinking visibility | Claude's reasoning is included | They can read the scribbles in the margin |
| 6 | Credential exposure | Keys in messages or output are visible | Leaving your house key in the picture |
| 7 | Private repo leakage | GitHub search results may reveal private repos | Mentioning secret clubhouses |
| 8 | Connector results | Emails, docs and Slack content can show | Your mail is visible too |
| 9 | Chrome content | RC shares pages Claude opened, including signed-in sites | Screenshots of your logged-in websites |
| 10 | Outside-folder files | RC can show files beyond the start folder | Peeks outside the room you said |
| 11 | Live updates | New messages appear until you unshare | A window that stays open |
| 12 | Display name | Your name on the share; hideable on personal plans | Your name tag |
| 13 | Private | Not shared | Door closed |
| 14 | Team visibility | Org members can open it | Only classmates |
| 15 | Public visibility | Anyone signed in with the link | Anyone with the address |
| 16 | Require repository access | Limit cloud shares to people with repo access | Only those with a key to the code |
| 17 | Share cloud sessions setting | Org toggle that gates all sharing | The principal's permission slip |
| 18 | Unshareable session | Server refuses, e.g. uploaded code on Team | Some pages can't leave the binder |
| 19 | Uploaded code | Bundled local repo; can't verify readers' access | No way to check who's allowed |
| 20 | Link persistence | Survives archive, closing RC, leaving the org | The link outlives the party |
| 21 | Public link rotation | Re-sharing makes a new Public URL | A new address after moving |
| 22 | Plan change effects | Upgrade → Team rules; Free → paused until you upgrade | Rules change with your membership |
| 23 | Anthropic takedown | Abuse or copyright review disables the link | The referee pulls it |
| 24 | Pre-share review | Expand the tool calls and check for secrets | Proofread before posting |

## Frameworks and mental models

**1. Share flow**
```
Review (expand tools) → Share → Team/Public → Copy link → send → … → set Private to stop
```

**2. Plan matrix**

| Plan | Options | Who can open | Repo check |
|---|---|---|---|
| Team/Enterprise | Private, Team | Org members | Required for cloud |
| Pro/Max/Ultra | Private, Public | Anyone signed in with the link | Optional (off by default) |

**3. Exposure checklist:** prompts · thinking · files · command output · secrets · private repo names · connector data · web/screenshots · setup names.

**4. Things that DON'T end a link:** archiving · stopping Remote Control or closing the terminal · leaving the org (Team). **Only Private ends it.**

**5. Link won't open: diagnose**

| Cause | Fix |
|---|---|
| Private / not signed in | Change visibility / sign in |
| No repo access | Connect a GitHub account that has it |
| Uploaded / GitLab code | Re-share from a github.com session |
| Stale Public link | Copy the current link |
| Org setting off | Owner turns it on |

## Short quotes
1. "Credentials: keys or tokens that appear in a message, a file, or command output" — *What recipients see*
2. "the link keeps working after you" archive, close the terminal or leave — *Stop sharing a session*
3. "trying again doesn't help" — *Sessions you can't share*

## Q&A
1. **Can recipients see Claude's thinking?** Yes.
2. **Are secrets in command output hidden?** No. Credentials that appear anywhere are visible.
3. **What extra does a Remote Control share reveal?** Local files Claude read (even outside the folder) and Chrome pages, including signed-in sites.
4. **What visibility options do Team plans have?** Private and Team.
5. **And Pro/Max/Ultra?** Private and Public.
6. **What do Team recipients need to open a cloud session?** Access to each of its private repos through their GitHub account.
7. **Is Require repository access on by default for personal plans?** No.
8. **How do you stop sharing?** Set the visibility to Private.
9. **Does archiving stop sharing?** No.
10. **Why can't some Team sessions with uploaded code be shared?** There's no way to check who's allowed to see that code.
11. **What happens to a Public link after you unshare and re-share?** It changes.
12. **What happens to a Public link if you downgrade to Free?** It stops opening until you upgrade to Pro/Max/Ultra again.
13. **Which org setting controls sharing?** Share cloud sessions. It covers Remote Control too.
14. **When can a link never be restored?** The session was deleted, became unshareable, the account moved into an org, or Anthropic disabled it.

## Flashcards

| Front | Back |
|---|---|
| Stop sharing | Set to Private |
| Team plan options | Private, Team |
| Personal plan options | Private, Public |
| Hide your name | Turn off Show your name |
| Limit to repo holders | Require repository access |
| Settings location | Shared Code sessions → Manage |
| Org toggle | Share cloud sessions |
| Dimmed Share message | "Sharing is disabled by your organization." |
| Unshareable message | "This session can't be shared." |
| Takedown symptom | "Couldn't share this session. Try again." |
| RC extra exposure | Local files + Chrome pages |
| Public link after re-share | New URL |
| Link survives | Archive, closing RC, leaving the org |
| Uploaded code on Team | Can't share |
| Fix for GitLab code | Re-share from a github.com session |
| Visible after sharing | New messages too |
