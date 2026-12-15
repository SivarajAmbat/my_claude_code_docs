# Use Claude Code in the Cloud — Study Notes

> **Source:** [Use Claude Code in the cloud – Claude Code Docs](https://code.claude.com/docs/en/claude-code-on-the-web)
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

### Overview
This is the full reference for cloud sessions. They're available on Pro, Max, Ultra and Team, and to Enterprise seats that include Claude Code. Orgs that use custom roles also need the cloud sessions permission. Sessions run on Anthropic-managed infrastructure or on self-hosted runners. They survive you closing your laptop, use normal plan usage, and have no VM fee. You can start them from the browser, the mobile Code tab, Desktop (Cloud environment), `claude --cloud`, or cloud scheduled tasks.

### Cloud environments
Each session uses an environment: saved network access, env vars and setup scripts. Onboarding can create a Default environment with Limited network access.

### GitHub authentication
- **GitHub App:** public repos plus repos where the App is installed. Needed for Auto-fix and project threads.
- **`/web-setup`:** any repo your `gh` token can reach.
- In hosted environments, credentials stay encrypted on Anthropic servers and never enter the VM. A proxy attaches them on the server side. Not available for ZDR, HIPAA or CMEK orgs.

### Quick setup (Team/Enterprise)
This org toggle is off by default. Turning it on exposes `/web-setup`, skips the GitHub App prompt and auto-creates the Default environment.

### Move work between terminal and cloud
- **The CLI hands off one way only:** you can pull cloud sessions into the terminal (`--teleport`), but you can't push an existing terminal session up. Desktop's **Continue in cloud** can send a local session up.
- `claude --cloud "task"` clones your current GitHub remote at the current branch, so push first. One repo per session.
- **Tips:** plan locally with `--permission-mode plan`, commit the plan, then run `--cloud "Execute…"`. Launch several `--cloud` commands to run tasks in parallel.
- **Bundled uploads:** used for repos with no remote or no GitHub App, or forced with `CCR_FORCE_BUNDLE=1`. The bundle includes history and uncommitted tracked changes. On macOS/Linux/WSL, uncommitted changes to secret-looking files (`.env`, `*.tfvars`, `id_rsa`, `*.pem`) and LFS-managed files are left out. **On native Windows they are uploaded as-is.** Limits: at least one commit, under 100 MB (falls back to the current branch, then a squashed snapshot), untracked files excluded, git 2.31+. Unsupported layouts include submodules, `--separate-git-dir`/`--shared`/`--reference` clones, `core.worktree`, reftable, sparse linked worktrees, and git config stored inside the tree.
- **Follow-ups:** `claude -p "msg" --cloud <session-id>` queues a message and exits. Stdin piping works too. It takes a bare ID or a claude.ai/code URL. `--output-format json` returns `{ok, session_id, url}`; stream-json isn't supported. It needs an Anthropic account (no Bedrock or Agent Platform) and `allow_remote_sessions` turned on.
- **Teleport:** `claude --teleport [id]`, `/teleport` or `/tp`, "Open in > Terminal", or typing `/teleport` inside the cloud session. `--resume` doesn't list cloud sessions. Compacted history arrives as a summary. The terminal copy is separate from then on. Requirements: clean git state, the same repo (not a fork), the branch pushed, the same account. The fetch never prompts, so preload SSH keys.

### Work with sessions
- **Permission modes** carry over when an expired environment is reopened.
- **Using a folder on your computer:** a cloud session can reach your Mac/Linux machine through Claude Desktop v5.11492.5+ (Pro/Max/Ultra, outside projects). Turn on the Remote Control toggles, including the auto-mode commands toggle, which is required even if you don't use auto mode. Claude can reach outside the folder, so use deny rules and the sandbox. These sessions can't be shared and only open on trusted devices.
- **Review changes:** the Changes card, inline comments and compare-against. Diffs come from raw blobs, so textconv and diff drivers are ignored. Files can look "missing" until Claude commits and pushes.
- **Commands:** commands that produce text output work. TUI-only commands such as `/resume` don't. Pickers take arguments (`/model sonnet`). `/fast` needs v2.1.271+. In the browser, `/config` opens Settings. `/compact`, `/context` and `/clear` work. Older models (4.5 and earlier, and 4.6 with extended context) may hit the context limit before compacting.
- **Subagents** in `.claude/agents/` load automatically.
- **Plugin suggestion cards:** to stop them, deny `SearchPlugins` and `SuggestPluginInstall` under `permissions.deny`.
- **Queued messages** can be pulled back with ✕ until Claude reads them.
- **Archive, unarchive and delete:** delete is permanent and asks for confirmation.

### Auto-fix pull requests
Needs the GitHub App. Turn it on from the PR's ⋯ menu in the Changes card, with `/autofix-pr` in the terminal, by asking on mobile, or by pasting a PR URL. Claude fixes clear issues, asks about ambiguous ones and notes duplicates. It **can't** see merge conflicts (GitHub sends no webhook for those), so ask it to rebase. Its replies are posted under your GitHub account with a Claude Code label. That can trigger comment-driven automation (Atlantis, Terraform Cloud, `issue_comment` Actions). Not available where PR Steward is active.

### Security and isolation
Hosted sessions run in an isolated VM with limited network by default. Even with network disabled, the Anthropic API stays reachable. Git credentials and signing keys stay outside the sandbox behind a proxy. Network secrets are attached after requests leave the session. Self-hosted deployments are responsible for their own isolation.

### Troubleshooting
Session creation failed (check status.claude.com, retry), connection or server errors, rewind failing on old self-hosted runners (before v2.1.246), "Unable to get organization UUID" (run `claude auth login` with claude.ai), "Branch … is not on GitHub" (push and restart), Remote Control expiry wording on teleport, a table of send errors (third-party provider, policy off, `--cloud` without `-p`, archived session, `--fork-session`), and environment expiry. After expiry, history and MCP task tracking are restored, but shell commands, subagents and session-scoped schedules aren't.

### Limitations
Rate limits are shared across all your usage. Command, hook and setup-script time limits apply (setup is cached only if it finishes in about 5 minutes). Non-GitHub hosts are limited.

> ⚠️ **Source notes:** the Limitations section in the fetched text was truncated or garbled (a bullet started mid-sentence: "…but the session can't push results back to that remote"). Several command names in error messages were run together (e.g. "claude --cloudclaude --teleport"). Version numbers (v2.1.246, v2.1.271, v2.1.328) are taken as given.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Cloud session | Claude Code on a cloud VM that persists | A helper who keeps working after you leave |
| 2 | Cloud sessions permission | Custom-role permission needed to start sessions | A special pass |
| 3 | Self-hosted runner | Org's own infrastructure for sessions | Your own workshop instead of Anthropic's |
| 4 | Cloud environment | Network, env vars and setup script config | The workshop's rulebook |
| 5 | GitHub proxy | Server-side credential attachment | A doorman who holds the key |
| 6 | Quick setup | Org toggle for easier onboarding | A shortcut the boss turns on |
| 7 | One-way CLI handoff | Pull to the terminal yes, push from the terminal no | A one-way slide |
| 8 | Continue in cloud | Desktop option to send a local session up | The Desktop elevator up |
| 9 | `--cloud "task"` | New cloud session from the current repo and branch | Mail a job to the cloud |
| 10 | Plan locally, execute in the cloud | Plan mode, commit the plan, then `--cloud` | Draw the map at home, travel later |
| 11 | Repo bundle | Uploading a local repo without cloning from GitHub | Packing your project in a box |
| 12 | `CCR_FORCE_BUNDLE=1` | Force a bundle upload | "Use my box, not GitHub's" |
| 13 | Sensitive-file exclusion | Uncommitted secret files left out (not on native Windows) | Keeping diaries out of the box |
| 14 | 100 MB limit | Bundle size cap with fallbacks | The box can only be so big |
| 15 | `-p … --cloud <id>` | Queue a follow-up message into a session | Slip a note under the door |
| 16 | `--output-format json` | Machine-readable send result | An answer a robot can read |
| 17 | `--teleport` | Pull a cloud session into the terminal | Beam it down to your laptop |
| 18 | `/tp` | Short in-session teleport picker | The quick beam button |
| 19 | Teleport requirements | Clean git, same repo, pushed branch, same account | Rules before beaming |
| 20 | Independent copy | Terminal work after teleport stays local | A photocopy, not the original |
| 21 | Connect your computer | Cloud session uses local tools via Desktop | The cloud borrows your Mac's Xcode |
| 22 | Changes card | Diff counts and entry point | Edit scoreboard |
| 23 | Raw blob diffs | No textconv or diff drivers | Plain-text comparison only |
| 24 | Argument-form commands | `/model sonnet` instead of pickers | Saying it instead of pointing |
| 25 | `/compact`, `/context`, `/clear` | Context tools that work in the cloud | Tidy, look, start fresh |
| 26 | Plugin suggestions | Cards offering plugins; deny the tools to stop them | A shop clerk you can silence |
| 27 | Queued message recall | ✕ takes back an unread message | Grabbing your note back |
| 28 | Archive vs delete | Hide vs permanent removal | Closet vs trash |
| 29 | Auto-fix | Claude watches a PR for CI and review events | A guard dog for your PR |
| 30 | `/autofix-pr` | Terminal command to start auto-fix | "Watch this PR" |
| 31 | Merge-conflict blind spot | No webhook, so ask for a rebase | The dog can't smell this one |
| 32 | Comment-triggered automation risk | Claude's replies can fire Atlantis or Actions | A reply might push a big red button |
| 33 | Network secrets | Keys attached outside the sandbox | Keys added after the letter leaves |
| 34 | Environment expiry | Idle VM reclaimed; reopen to reprovision | The workshop closes when empty |
| 35 | `allow_remote_sessions` | Org policy that gates cloud features | The master switch |

## Frameworks and mental models

**1. Moving work**
```
Terminal ──--cloud "task"──> NEW cloud session
Terminal <──--teleport────── Cloud session
Desktop local ──Continue in cloud──> Cloud
Any CLI ──-p msg --cloud id──> queue into an existing session
```

**2. Clone vs bundle**

| Situation | Result |
|---|---|
| GitHub repo + App, branch pushed | Clone from GitHub |
| No remote / no App / `CCR_FORCE_BUNDLE=1` | Bundle upload |
| Bundle >100 MB | Current branch → snapshot → fail |

**3. Teleport preflight:** clean tree ✔ same repo ✔ branch pushed ✔ same account ✔ SSH key loaded ✔

**4. Auto-fix decisions**

| Event | Claude does |
|---|---|
| Clear fix | Fix, push, explain |
| Ambiguous or architectural | Ask you |
| Duplicate / no-op | Note it and move on |
| Merge conflict | Nothing (ask for a rebase) |

**5. After environment expiry**

| Restored | Not restored |
|---|---|
| Conversation history, MCP task tracking | Shell commands, subagents, session schedules |

**6. Security layers:** isolated VM → limited network → credential proxy → secrets attached outside the sandbox.

## Short quotes
1. "From the CLI, session handoff is one-way" — *Move tasks between terminal and cloud*
2. "your GitHub credentials stay encrypted on Anthropic's servers and never enter a session's VM" — *GitHub authentication options*
3. "GitHub does not emit a webhook when the base branch advances and creates a merge conflict" — *How Claude responds to PR activity*
4. "Deleting a session permanently removes the session and its data." — *Delete sessions*
5. "With network access disabled, Claude Code can still communicate with the Anthropic API" — *Security and isolation*

## Q&A
1. **Can you push an existing terminal session to the cloud from the CLI?** No. Only pulling down with `--teleport` works. Desktop has Continue in cloud.
2. **What does `--cloud` clone?** Your current directory's GitHub remote at the current branch.
3. **How do you send a follow-up without opening the session?** `claude -p "msg" --cloud <id>`.
4. **What happens if you omit `-p` with `--cloud <id>`?** You get an error saying attaching isn't enabled.
5. **Which files are left out of a bundle on macOS/Linux?** Uncommitted changes to secret-like files and LFS-managed files.
6. **And on native Windows?** Tracked changes upload as-is. Stash anything sensitive first.
7. **What's the minimum git version for uploads?** 2.31.
8. **Does `--resume` show cloud sessions?** No. Use `--teleport`.
9. **What happens to compacted history when you teleport?** Only the summary arrives.
10. **What do you need to connect your own computer to a cloud session?** Claude Desktop v5.11492.5+ with the Remote Control toggles, on a Pro/Max/Ultra plan.
11. **How do you change the model in a cloud session?** `/model sonnet` (the argument form).
12. **How do you stop plugin suggestions?** Deny `SearchPlugins` and `SuggestPluginInstall`.
13. **What are four ways to turn on Auto-fix?** The PR ⋯ menu, `/autofix-pr`, asking on mobile, or pasting a PR URL.
14. **Why be careful with Auto-fix on infra repos?** Claude's comments can trigger comment-driven deployments.
15. **What does "Unable to get organization UUID" mean?** You're not signed in with claude.ai. Run `claude auth login`.
16. **What does "Branch is not on GitHub" mean?** The session starts from an earlier pushed commit or the default branch.
17. **What survives environment expiry?** Conversation history and MCP task tracking.
18. **Do cloud sessions have separate rate limits?** No. They share limits with all your usage.

## Flashcards

| Front | Back |
|---|---|
| New cloud session from CLI | `claude --cloud "task"` |
| Pull a session to the terminal | `claude --teleport [id]` |
| In-session teleport | `/teleport` or `/tp` |
| Queue a follow-up | `claude -p "msg" --cloud <id>` |
| Force a bundle | `CCR_FORCE_BUNDLE=1` |
| Bundle size cap | 100 MB |
| Min git for upload | 2.31 |
| JSON send output | `{ok, session_id, url}` |
| Start auto-fix from terminal | `/autofix-pr` |
| Auto-fix requires | Claude GitHub App |
| Org gate policy | `allow_remote_sessions` |
| Stop plugin suggestions | Deny `SearchPlugins`, `SuggestPluginInstall` |
| `/fast` in cloud needs | v2.1.271+ |
| Context commands that work | `/compact`, `/context`, `/clear` |
| Not available in cloud | `/resume` |
| Diffs ignore | textconv / diff drivers |
| Desktop version for computer link | v5.11492.5+ |
| Merge conflicts | Ask Claude to rebase |
| Status page | status.claude.com |
| Fix UUID error | `claude auth login` |
| Recall a queued message | Click ✕ |
| Subagent folder | `.claude/agents/` |
