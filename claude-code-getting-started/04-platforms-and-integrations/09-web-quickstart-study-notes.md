# Get Started with Claude Code in the Cloud (Web Quickstart) — Study Notes

> **Source:** [Get started with Claude Code in the cloud – Claude Code Docs](https://code.claude.com/docs/en/web-quickstart)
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

### What a cloud session is
A cloud session runs Claude Code on cloud infrastructure, which Anthropic manages by default. It's available on Pro, Max, Ultra and Team plans, and to Enterprise users whose seat includes Claude Code. You can start one from claude.ai/code, the mobile app, the Desktop app or `claude --cloud`. Claude clones your repo into an isolated VM, makes changes and pushes a branch. Sessions follow you across devices. Usage counts against your normal plan limits, and the VM itself costs nothing extra.

**Good for:** parallel tasks (no worktree juggling), repos you don't have locally, well-defined tasks that don't need much steering, and exploring a codebase. If the work needs your local config or tools, run Claude locally or use Remote Control instead.

### How sessions run (Anthropic-hosted)
Clone the repo and run the setup script → apply network access → Claude works, tests and checks itself (you can steer or step away) → push the branch so you can review, comment, open a PR or keep going. In self-hosted environments, your org's runners handle these steps.

### Compare ways to run
Three modes: cloud, local, and local with Remote Control. Cloud doesn't use your local config, normally needs GitHub, keeps running after you disconnect, and offers only Accept edits, Plan and Auto. Local uses your machine and its network. Remote Control keeps running only while the local session stays open.

### Connect GitHub (browser)
This is a one-time step. On Team/Enterprise, an Owner must first enable the GitHub connector (Organization settings > Connectors). Until then you may see a "GitHub access is required…" message. Sign in at claude.ai/code and authorize GitHub. Public repos work right away, but private repos need the **Claude GitHub App** installed (which also enables Auto-fix). You need an existing repo. For a new project, create one with a README first. After that you get a **Default environment**: automatically on Pro/Max/Ultra, or via a "Create your first cloud environment" form on some Team/Enterprise orgs.

### Connect from the terminal (`/web-setup`)
For `gh` users: run `gh auth login`, then `/login` with a claude.ai account (an API key doesn't count; confirm with `/status`), then `/web-setup`. This sends your `gh` token to Anthropic, which stores it encrypted. Sessions can then reach any repo the token can, without the GitHub App (project threads still need the App). Running it replaces a browser connection. If you have no environment, it creates one with Limited network access. It's blocked for orgs with ZDR, HIPAA or CMEK. On Team/Enterprise, an Owner has to enable Quick setup first.

**Removing the token:** disconnecting GitHub deletes the credentials Anthropic stored. To actually invalidate the token, revoke it on GitHub. That also signs out `gh` on your machines.

### Start a task
Pick one or more repos and a branch, or choose **No repository**. Pick a permission mode: **Auto** (a classifier reviews actions), **Accept edits** or **Plan**. Manual and Bypass aren't offered in the cloud. Write a specific prompt: name files, paste errors, describe the expected behavior. Each task gets its own session and branch.

### Pre-fill sessions
URL query parameters: `prompt` (alias `q`), `prompt_url` (needs CORS; ignored if `prompt` is set), `repositories` (alias `repo`; comma-separated owner/repo) and `environment`. URL-encode the values. This is handy for "Open in Claude" buttons in issue trackers.

### Review and iterate
The Changes card shows counts like +42 -18; click them to open the diff. You can compare against another branch. Add inline comments with the **+** next to a line. They're queued and sent with your next message, along with the file and line location. Click **Create PR** (right-click for a draft PR). The session stays live after the PR, so you can paste CI failures or use Auto-fix.

### Troubleshooting highlights
- **No repos:** the GitHub App isn't installed or doesn't have access. For `/web-setup`, check with `gh repo view OWNER/REPO`.
- **"Claude Code isn't available on your account":** your seat doesn't include it. Switch org or ask an Owner.
- **"Not signed in to Claude":** run `/login`.
- **Missing workflow scope:** run `gh auth refresh -s workflow`.
- **"Unknown command /web-setup":** usually API-key or third-party auth, Quick setup being off, `allow_remote_sessions` off, or ZDR/HIPAA.
- **No cloud environment:** run `/web-setup` or add one in settings.
- **Setup script failed:** network level, missing paths or Ubuntu differences. Debug with `set -x` and append `|| true` to non-critical lines.
- **Hangs:** the script is over the ~5 minute budget. Parallelize with `&` and `wait`, move big downloads into a SessionStart hook, and drop retry sleeps.
- **Session keeps running after you close the tab:** this is by design.

> ⚠️ **Source notes:** the fetched text had several missing link labels (e.g. "starts one from  in your browser"). It also mentions a version cutoff (v2.1.268) for error wording that I couldn't verify elsewhere.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Cloud session | Claude Code running on a cloud VM | Claude working in a faraway workshop |
| 2 | claude.ai/code | Browser entry point (Claude Code on the web) | The front door in your browser |
| 3 | `claude --cloud` | Start a cloud session from the terminal | Sending a job to the workshop |
| 4 | Isolated VM | Fresh machine per session | A clean desk every time |
| 5 | Cross-device persistence | Start on a laptop, review on a phone | Pick up your game on any screen |
| 6 | No VM charge | Only normal plan usage counts | The workshop room is free |
| 7 | Remote Control | Steer a local session from other devices | A remote for your own computer |
| 8 | Setup script | Runs at session start to install things | Unpacking tools before work |
| 9 | Network access level | Per-environment internet setting | How far Claude may walk outside |
| 10 | Branch push | Claude pushes results to GitHub for review | Handing in homework |
| 11 | GitHub connector (org) | Owner toggle needed on Team/Enterprise | The principal unlocking the door |
| 12 | Claude GitHub App | Needed for private repos and Auto-fix | A key for private rooms |
| 13 | Default environment | Auto-created starter config | The starter kit |
| 14 | `/web-setup` | Send your `gh` token to use in cloud sessions | Lending Claude your own key |
| 15 | `gh auth login` | Authenticate the GitHub CLI | Signing in to GitHub's helper |
| 16 | `/status` login method | Confirms you're on a claude.ai account | Checking your name badge |
| 17 | Quick setup | Org setting that enables `/web-setup` and skips steps | A fast lane the boss opens |
| 18 | ZDR / HIPAA / CMEK | Configurations that block cloud sessions | Strict rules that close the workshop |
| 19 | Token revocation | Revoke on GitHub to fully invalidate it | Changing the lock, not just taking the key back |
| 20 | Auto mode | Classifier reviews actions instead of you | A robot safety checker |
| 21 | Accept edits | Most edits and commands without asking | "Go ahead, mostly" |
| 22 | Plan mode | Proposes, then waits for approval | "Tell me first" |
| 23 | No Manual/Bypass | Modes not offered in the cloud | Some switches are missing |
| 24 | No repository option | Start a session without a repo | Talking without a project open |
| 25 | Pre-fill URL params | `prompt`, `prompt_url`, `repositories`, `environment` | A form that fills itself in |
| 26 | Changes card | Shows +/- counts; opens the diff | The scoreboard of edits |
| 27 | Inline comments | Line-specific feedback, sent with the next message | Sticky notes on lines |
| 28 | Compare against | Diff against a branch other than the base | Comparing to a different version |
| 29 | Create (draft) PR | Generated PR from the card | Turning work into a proposal |
| 30 | Workflow scope | `gh` token scope needed for workflow file pushes | Permission to touch the robot rules |
| 31 | ~5 min setup budget | Time limit for building the environment | The oven timer |
| 32 | SessionStart hook | Background work after a session starts | Chores done while you play |

## Frameworks and mental models

**1. Session pipeline**
```
Clone + setup script → network config → work/test → push branch → review → PR → iterate
```

**2. Where to run**

| Need | Choose |
|---|---|
| Parallel, no local repo, fire-and-forget | Cloud |
| Local config/tools | Local |
| Local machine + phone steering | Remote Control |

**3. GitHub connection choice**

| Method | Reach | Best for |
|---|---|---|
| Browser + GitHub App | Public repos + repos with the App | Teams, Auto-fix |
| `/web-setup` | Whatever your `gh` token can see | Solo `gh` users |

**4. `/web-setup` checklist:** `gh auth login` → `/login` (claude.ai) → `/status` → `/web-setup` → "Connected as …"

**5. Good prompt recipe:** name the file or function + paste the error + describe the expected behavior.

**6. Setup script speed fixes**

| Problem | Fix |
|---|---|
| Serial installs | `&` + `wait` |
| Huge downloads | SessionStart hook in background |
| Retry sleeps | Remove them |
| Debugging | `set -x`, `\|\| true` |

## Short quotes
1. "there's no separate charge for the cloud VM" — *Intro*
2. "Cloud sessions don't offer Manual or Bypass permissions." — *Start a task*
3. "Closing the tab or navigating away doesn't stop the session." — *Troubleshoot setup*
4. "Connecting GitHub is a one-time step." — *Connect GitHub*

## Q&A
1. **Which plans have cloud sessions?** Pro, Max, Ultra and Team, plus Enterprise seats that include Claude Code.
2. **Is there an extra VM fee?** No. Usage counts toward normal plan limits.
3. **What are four ways to start a cloud session?** claude.ai/code, the mobile app, the Desktop app (Cloud), or `claude --cloud`.
4. **What do private repos need?** The Claude GitHub App installed on them.
5. **Why might Team users see no GitHub sign-in button?** An Owner hasn't enabled the GitHub connector.
6. **What does `/web-setup` send to Anthropic?** Your `gh auth token`, which is stored encrypted.
7. **Does an API-key login work for `/web-setup`?** No. You need a claude.ai login.
8. **Which org configurations block cloud sessions?** ZDR, HIPAA and CMEK.
9. **Which permission modes can cloud sessions use?** Auto, Accept edits and Plan.
10. **How do you prefill a prompt via URL?** `?prompt=` (or `q`), URL-encoded.
11. **When is `prompt_url` ignored?** When `prompt` is also set.
12. **How do inline comments reach Claude?** They're queued and bundled with your next message, including the file and line.
13. **How do you open a draft PR?** Right-click Create PR → Create draft PR.
14. **How do you fix the missing workflow scope?** `gh auth refresh -s workflow`, then run `/web-setup` again.
15. **Why do sessions hang during setup?** The script goes over the ~5 minute budget.
16. **Does disconnecting GitHub revoke the token?** No. You revoke it on GitHub.
17. **Do you need the repo checked out locally?** No. It's cloned fresh each session.

## Flashcards

| Front | Back |
|---|---|
| Web entry URL | claude.ai/code |
| Terminal cloud start | `claude --cloud` |
| Terminal GitHub connect | `/web-setup` |
| Prereq for `/web-setup` | `gh auth login` + claude.ai `/login` |
| Private repo access | Claude GitHub App |
| App also enables | Auto-fix |
| Auto-created env name | Default |
| Cloud permission modes | Auto, Accept edits, Plan |
| Not offered in the cloud | Manual, Bypass |
| Prompt URL param | `prompt` / `q` |
| Repos URL param | `repositories` / `repo` |
| Long prompt param | `prompt_url` (needs CORS) |
| Env URL param | `environment` |
| Setup time budget | ~5 minutes |
| Debug a setup script | `set -x` |
| Add workflow scope | `gh auth refresh -s workflow` |
| Blocks cloud sessions | ZDR, HIPAA, CMEK |
| Check login type | `/status` |
| Mobile QR command | `/mobile` |
| Closing the tab | Session keeps running |
