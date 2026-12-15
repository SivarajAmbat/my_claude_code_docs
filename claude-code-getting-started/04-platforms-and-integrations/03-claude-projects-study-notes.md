# Projects (coordinated cloud work) — Study Notes

> **Source:** [Let Claude coordinate ongoing work with Projects – Claude Code Docs](https://code.claude.com/docs/en/claude-projects)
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

### What a project is
A public-beta feature (Pro, Max, Ultra, Team, Enterprise) at claude.ai/code, the desktop Code tab and the mobile app. A project is **one ongoing conversation** where Claude acts as *Project coordinator*: you drop in tasks, bug reports or stack traces, and it spins up **threads** (parallel sessions) for each, answers quick questions itself, and reports back. Threads are cloud sessions by default and keep running after you close the laptop. Pro/Max/Ultra roll out gradually (waitlist); Team/Enterprise need an Owner to enable it. Enterprise Standard/Chat seats can use Projects in claude.ai but have no Code tab.

*Classic projects* are the older claude.ai/Cowork kind: grouped chats and files, no threads.

### When to use (and not)
Good fits: one goal across many repos, an area you keep feeding with bugs, a build/migration bigger than one session, or non-code document work. Poor fits: a single task (use a cloud session), work that always needs your machine (local session / agent view), a lone recurring job (scheduled task), or team steering in Slack (Claude Tag). Projects consume plan usage faster.

### Structure
- **Project conversation** — the coordinator; sees thread reports, not every step.
- **Threads** — separate sessions with own context; cloud threads branch and open PRs.
- **Cloud thread starts with:** project repos/files, instructions and memory; each repo's `CLAUDE.md` — but **not** `.mcp.json` servers or `.claude/settings.json` hooks, permissions or env; account connectors allowed by network; a cloud environment.
- **Overview pane** — all threads and which need you.

### Creating a project
Prerequisites: eligible plan, code on github.com (not GHES/GitLab/Bitbucket) with push access and the Claude GitHub App, and an environment with needed domains/secrets/tools. Create from scratch (Name, optional goal, Context repos/files, keep *Project coordinator* toggle on — off creates a classic project), or from an existing cloud session via *Continue in project* (Pro/Max/Ultra). On the first project Claude may take an initial turn (explore repo, post *Setup recommendations*). Chats/cloud sessions can be moved in with *Move to project* (original archived; cloud session attachments not copied).

GitHub setup is mostly one-time: connect account, install the GitHub App (org owners must approve), authorize SAML SSO.

### Working in a project
First batch: write instructions, send one small task, check model/effort, ask Claude to propose and limit threads. Claude routes messages: quick answer, new/existing thread, or splits unrelated tasks. Cloud threads branch from the default branch, open PRs when asked (or for concrete fixes), and watch PRs with auto-fix. Overview groups threads: Ready for review, Waiting on you, Working, Landing, Idle, Resolved (auto after a week idle). Steer by messaging a thread directly; approval prompts must be answered **inside the thread**.

Tune by plain-language requests (e.g. "run at most two threads"); these are saved to memory but are soft, not hard caps.

### Running a thread on your computer
For local databases, emulators or VPN APIs. Connect a folder via Desktop (*Let your phone and claude.ai start sessions here*) or `claude remote-control` (optionally `--spawn worktree`), v2.1.302+. Local threads use local settings/hooks/MCP, get instructions but not memory files, and only run while the machine is awake.

### Standing context
- **Project memory:** files with `MEMORY.md` index, written by Claude; separate from local auto memory and repo `CLAUDE.md`.
- **Project instructions:** up to 16,000 characters sent to every new thread.
- **Repos, files, environment:** files under `/mnt/project-files`. Add core repos; threads can add others to themselves mid-task.
- Upload limits: 1,000 files / 2 GB per upload, 480 MB per file; up to 10 folders + Drive folders; uploads are copies.
- Skills/plugins/connectors come from your claude.ai account; CLI tools via the environment setup script.

### Settings, lifecycle, admin
Settings live in the web/desktop UI (not `settings.json`) and affect only new threads. Pause, Archive, Delete (permanent; GitHub branches/PRs untouched). Admins enable Cloud sessions → Chat and Cowork unified → Project coordinator. Not available with HIPAA, ZDR, CMEK or some custom retention. Custom roles need six permissions. Classic projects can be upgraded (new copy + `UPGRADE-NOTES.md`).

### Usage, relations, limits, troubleshooting
Running threads, the coordinator and PR-watching threads all draw usage; threads auto-continue after limits reset (toggle). Reduce by fresh threads, smaller models, fewer parallel threads. Projects aren't in the CLI/VS Code/JetBrains; single-owner, unshareable; threads can't move between projects; uncommitted work can be lost if a sandbox can't resume. Troubleshooting covers stuck threads, threads that guessed, *Restart Claude*, repo access errors, usage limits, lost local folders, and messages like *Reached the turn limit* (`CLAUDE_CODE_MAX_TURNS`).

> ⚠️ **Source inconsistencies:** the captured page has many dropped link texts (e.g. "Either way," ends mid-sentence; some admin steps list three settings but show only two). The admin section names a "Project coordinator" step that isn't shown as a numbered step. Dates like "before October 1, 2026" are odd relative to the capture date—verify live.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Project | One ongoing conversation that coordinates many tasks | A team captain's notebook |
| 2 | Project coordinator | Claude's role routing work into threads | The captain handing out jobs |
| 3 | Thread | A separate session doing one task | A helper doing one chore |
| 4 | Cloud thread | Thread running in a cloud sandbox | Helper working at the office |
| 5 | Local thread | Thread on your machine via Remote Control | Helper working at your house |
| 6 | Overview pane | Dashboard of thread states | A chore chart |
| 7 | Classic project | Older grouped chats/files, no threads | An old folder of papers |
| 8 | Setup recommendations | Claude's proposed repos/tasks | Captain's suggested plan |
| 9 | Continue in project | Turn a cloud session into a project | Upgrading a solo job to a team job |
| 10 | Move to project | Move a chat/session in as a thread | Moving a toy into the shared box |
| 11 | Claude GitHub App | App granting repo access | A key to the code house |
| 12 | SAML SSO authorization | Extra auth for SSO-enforcing GitHub orgs | A special badge for some buildings |
| 13 | Project instructions | Brief sent to every new thread (≤16,000 chars) | Rules on the classroom wall |
| 14 | Project memory | Claude-written notes, `MEMORY.md` index | The team's shared diary |
| 15 | `/mnt/project-files` | Where threads read uploaded files | The shared toy shelf |
| 16 | Cloud environment | Network, env vars, secrets, setup script | The workshop's tools and doors |
| 17 | Setup script | Installs tools before Claude starts | Laying out tools before work |
| 18 | Suggested threads | Proposed but not started threads | "Want me to do these?" list |
| 19 | Auto-fix on PRs | Thread watches CI and comments | A helper who fixes homework corrections |
| 20 | Ready for review | Thread with an open PR | Homework waiting to be checked |
| 21 | Waiting on you | Needs reply, approval, or failed | A helper raising their hand |
| 22 | Landing | PR queued or auto-merging | Homework being handed in |
| 23 | Resolved | Marked done (or a week idle) | Chore crossed off |
| 24 | Soft preferences | Spoken limits saved to memory, not enforced | A promise, not a lock |
| 25 | Pause / Archive / Delete | Lifecycle controls | Pause the game, put it away, throw it out |
| 26 | Continue after limit reset | Auto-resume when usage resets | Waking up when recess ends |
| 27 | Self-added repo | Thread clones a repo mid-task, thread-only | Borrowing a book just for you |
| 28 | Admin enable order | Cloud sessions → Chat & Cowork unified → Project coordinator | Unlock three doors in order |
| 29 | Custom role permissions | Six permissions needed | Six stamps on your pass |
| 30 | Upgrade classic project | Copy into new project + `UPGRADE-NOTES.md` | Moving into a new house, old one stored |
| 31 | Agent view | Track several local sessions yourself | Watching many TVs at once |
| 32 | Subagent | Side task inside one session | A helper's own little helper |

## Frameworks and mental models

**1. Project anatomy**
```
You ──> Project conversation (coordinator)
            ├── Thread A (cloud) ──> branch + PR
            ├── Thread B (cloud)
            └── Thread C (your computer via Remote Control)
        Overview pane tracks all states
```

**2. Should this be a project?**

| Situation | Choice |
|---|---|
| Ongoing stream of related tasks | Project |
| One task | Cloud session |
| Every task needs local machine | Local session / agent view |
| One repeating report | Scheduled task |
| Team steering in Slack | Claude Tag |

**3. What a cloud thread inherits from a repo**

| Item | Loaded? |
|---|---|
| `CLAUDE.md`, `.claude/rules/` (root) | Yes |
| Skills/agents/commands in `.claude/` | Yes (usually) |
| `.mcp.json` | No → use claude.ai connectors |
| Permission rules | No → approve in thread |
| Hooks | No → use local thread |
| `env` | No → set in environment |

**4. Overview states pipeline**
```
Working → Waiting on you ↔ Working → Ready for review → Landing → Resolved
                           └→ Idle ───────────────────────────────┘
```

**5. Where context lives**

| Kind | Put here |
|---|---|
| Repo build commands | Repo `CLAUDE.md` |
| Project-wide rules | Project instructions |
| Decisions/pitfalls learned | Project memory |
| Reach/secrets/tools | Cloud environment |

**6. Cost controls**
```
Fresh thread after idle → smaller model / lower effort → fewer parallel threads → answer small Qs in place
```

## Short quotes
1. "A project is one ongoing conversation where Claude coordinates a stream of related work for you." — *Intro*
2. "It sees what threads report back, not every step they take." — *How a project is organized*
3. "They're instructions Claude keeps to, not enforced settings" — *Tune how Claude runs a project*
4. "A project uses your plan faster than a single session does." — *When something else fits better*
5. "A project belongs to one user." — *Limitations*

## Q&A
1. **What is a project?** One long conversation where Claude coordinates parallel threads of related work.
2. **Where can you use projects?** claude.ai/code, desktop Code tab, mobile app — not CLI, VS Code or JetBrains.
3. **What's a classic project?** The older grouping of chats/files with no threads.
4. **What does a cloud thread NOT load from a repo?** `.mcp.json` servers and `.claude/settings.json` hooks, permissions and env.
5. **Where must code be hosted?** github.com, with push access and the Claude GitHub App.
6. **What happens if you turn off the Project coordinator toggle at creation?** You get a classic project.
7. **Max length of project instructions?** 16,000 characters.
8. **How to approve a thread waiting on permission?** Answer inside that thread; telling the coordinator doesn't unblock it.
9. **When run a thread on your own computer?** When it needs local DBs, emulators or VPN-only APIs.
10. **What does a local thread miss?** Project memory files (it does get instructions).
11. **Upload limits?** 1,000 files and 2 GB per upload, 480 MB per file, up to 10 folders.
12. **Are "run at most two threads" requests enforced?** No, they're soft preferences saved to memory.
13. **What does Delete not affect?** Branches and PRs on GitHub.
14. **Admin enable order?** Cloud sessions, then Chat and Cowork unified, then Project coordinator.
15. **Which orgs can't use projects?** HIPAA, ZDR, CMEK and some custom retention orgs.
16. **What draws usage?** Running threads, the coordinator, and PR-watching threads.
17. **Risk of a long cloud task?** Uncommitted work lost if the sandbox can't resume — commit and push often.
18. **Can you share a project?** No; single owner.

## Flashcards

| Front | Back |
|---|---|
| Coordinator role name | Project coordinator |
| Worker unit | Thread |
| Dashboard | Overview pane |
| Instructions limit | 16,000 characters |
| Memory index file | `MEMORY.md` |
| Uploaded files path | `/mnt/project-files` |
| Per-file upload max | 480 MB |
| Folder limit | 10 (incl. Drive folders) |
| Supported git host | github.com only |
| Required app | Claude GitHub App |
| Session → project | Continue in project |
| Chat → project | Move to project |
| Thread states | Ready for review, Waiting on you, Working, Landing, Idle, Resolved |
| Auto-resolve after | A week idle |
| Local thread min version | v2.1.302 |
| Local folder via terminal | `claude remote-control` (+ `--spawn worktree`) |
| Repo MCP servers in cloud threads | Not loaded; use claude.ai connectors |
| Settings location | Web/desktop UI, not settings.json |
| Upgrade notes file | `UPGRADE-NOTES.md` |
| Turn limit variable | `CLAUDE_CODE_MAX_TURNS` |
| Unresponsive coordinator fix | Restart Claude |
| Not available on surfaces | CLI, VS Code, JetBrains |
