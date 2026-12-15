# Get a pull request ready with /ship and /steward — Study Notes

> **Source:** [Get a pull request ready with /ship and /steward – Claude Code Docs](https://code.claude.com/docs/en/ship-command)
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

### What the commands do
`/ship` takes a finished change through four stages: open a GitHub pull request (committing and pushing as you if needed), review it with `/code-review`, then **watch** it, which means Claude keeps fixing failing checks, merge conflicts, reviewer comments and its own review findings. The last stage, merging, is always yours. `/steward` skips the first two stages and goes straight to the watch. Both run inside your local CLI session, so they use your plan's usage.

### When to use which
- `/ship`: the change is done and you want review plus follow-up.
- `/steward`: your PR is already open and you don't need a review, or a watch ended and you want to restart it.
- Alternatives: `/code-review` for a review only; Auto-fix / `/autofix-pr` for cloud-side fixes; Claude Ship for org-billed agents across whole repos.

### Prerequisites
- Claude Code v2.1.330+; GitHub CLI 2.63+ signed in via `gh auth login`; git 2.38+ (for merging new commits in); on native Windows, Git for Windows and v2.1.339+.
- For `/ship`: the change sits in a local clone of a GitHub repo (uncommitted, on a non-default branch, or in your open PR). Run `git status` and remove or `git stash push -u -- <file>` anything you don't want included. Secret detection is by **file name only** (e.g. `.env`), so check contents yourself. A `Read(...)` deny rule does *not* keep a file out of the commit.
- For `/steward`: your own open PR with its branch checked out.
- Permission mode: auto mode for unattended work; manual/acceptEdits pause at prompts; bypassPermissions blocks a watch; newer versions refuse to start `/ship` in plan mode.
- Security caveat: only watch where you trust everyone who can merge to the base or push to your branch, because their code can run on your machine with your credentials.

### Running /ship
Use the session where you built the change, since the commit message is written from that conversation (and is visible to anyone who sees the PR). Before the commit and before the push, a short line with an "Esc to cancel" hint appears for a few seconds. If you cancel after a commit, undo it with `git reset HEAD~1`.

### What /ship commits and pushes (first matching case wins)
- Someone else's PR on the branch → nothing committed/pushed, no watch.
- An uncommitted file name looks like a secret (non-public repo) → nothing committed/pushed.
- Your own PR already open → can commit and push onto it (with exceptions such as public repos or auto-merge).
- Public repo → never commits your uncommitted work; may push existing branch commits.
- Commits on the default branch, nothing uncommitted (non-public) → new branch, push, PR, checkout switches.
- Open the PR yourself first if you want a draft, a different base, your PR template, GitHub Enterprise or a fork.

### During a watch
Claude acts under your git identity. In auto mode on GitHub it fixes findings it judges real, may post one summary comment, pushes commits, merges the base in, fixes or re-runs failing checks, answers comments, resolves threads and re-requests reviews. It reads comments from you, people with write access and Claude's bot; add more bots with `/steward +botname`. You merge.

### Other hosts (GitLab, Bitbucket, Azure DevOps)
Watch lasts up to seven days, needs git 2.38+ but not `gh`. Nothing is committed or pushed at start: commit and `git push -u origin <branch>` yourself, open the MR/PR, then run the command. Claude can merge the base, merge others' pushes and push, but cannot reply to comments, re-run checks or read CI logs there. On gitlab.com/bitbucket.org/dev.azure.com it may read the host's API (GET only) using git's stored credential, announced by a notice; avoid this by switching the remote to SSH or adding the host to `sandbox.network.deniedDomains`.

### Working alongside a watch
Keep the session open, the machine awake and the branch checked out. Do new work in a second clone. Push with an explicit `git push origin <branch>`; setting an upstream (`-u`) changes git config and ends the watch. When acting on its own, Claude is refused `git stash`, `git reset`, `git checkout`, `git add -A` and `git commit -a`.

### Steering and repo instructions
Ask Claude in plain words to show findings and wait before pushing or replying; this is a request, not enforced. A repo can store watch guidance in `.claude/skills/steward/SKILL.md` (e.g. which checks matter); Claude may skip install/download lines, blocks don't change, and editing the file mid-watch ends the watch.

### Checking, stopping, restarting
`/tasks` shows the watch as a scheduled task named starting with `/steward --tend`. Watches end on merge/close, PR Steward label, seven days, Esc/Ctrl+C, branch switch, git config changes, session end, `/clear`/`/resume`/`/branch`, a new watch or `/loop`, plan mode, or errors/limits. Stop with `/ship stop`; restart with `/steward` (add base such as `origin/main` on other hosts).

### Safety model
Unprompted, Claude is blocked from merging, approving, enabling auto-merge or force-pushing; git commands are limited and connectors, WebFetch and WebSearch are refused (`/ship terms` shows the fence). Risks remain: base-branch code, others' pushes, your tests, your hooks and the steward SKILL.md all run with your credentials; auto-merge, or typing a message while Claude is idle (limits lift for that turn), can lead to a merge. Merges that would alter settings, `.mcp.json` or git config are left to you.

### Rules, hooks and org controls
Watch git commands use `git -c core.hooksPath=/dev/null ...` (`//./NUL` on Windows), so repo git hooks don't fire for them. A deny on `Bash(git push *)` stops `/ship`'s push and prevents watches; ask rules on git push apply during a watch (v2.1.333+). Disable both commands with `skillOverrides` setting `ship-local` and `steward` to `off`.

### Arguments
Effort (`low`…`max`, default high, `/ship` only) goes first; then PR number/URL, `+botname`, a base like `origin/main` (other hosts), `stop`, `terms`. Example combo: `/ship low 41 +my-lint-bot`.

**Source inconsistencies flagged:** the fetched page has several broken sentences (e.g. "In a . Before v2.1.331, one can start there." and commands run together as "/ship/steward"), and "To start a watch again, type ." is missing the command (likely `/steward`). Version thresholds (v2.1.330/331/333/339) are many and easy to mix up; verify against the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/ship` | Opens/updates a PR, reviews it, then watches it | Packing your homework, checking it, and guarding it till it's handed in |
| 2 | `/steward` | Starts a watch on an existing PR, no review | Just the guarding part |
| 3 | Watch | Claude's ongoing follow-up work on a PR | A babysitter for your pull request |
| 4 | Merge stage | Final merge, always done by you | You press the big button yourself |
| 5 | `/code-review` | The review `/ship` runs | The teacher's red pen |
| 6 | Auto-fix / `/autofix-pr` | Cloud-session fixing as feedback arrives | A helper working from the office |
| 7 | Claude Ship | Org-billed agents for whole repos | The company's own robot team |
| 8 | `gh auth login` | Signs the GitHub CLI in | Showing GitHub your ID card |
| 9 | git 2.38+ | Needed to merge new commits into your branch | A new enough glue stick |
| 10 | File-name secret check | Detects secrets only by names like `.env` | Judging a box by its label, not what's inside |
| 11 | `git stash push -u -- <file>` | Sets a file aside so it isn't committed | Hiding a toy in the cupboard |
| 12 | Auto mode | Permission mode for unattended work | Letting the helper work without asking every time |
| 13 | bypassPermissions | Mode in which no watch starts | Too risky, so the babysitter won't come |
| 14 | Esc to cancel | Short window to abort commit/push | A "wait!" button |
| 15 | `git reset HEAD~1` | Undo the last commit, keep files | Erasing the last line but keeping the paper |
| 16 | Session-based commit message | Written from your conversation | Claude describes what you talked about |
| 17 | `+botname` | Also read that bot's comments | Telling Claude to listen to another robot |
| 18 | Other-host watch | Git-only watch on GitLab/Bitbucket/Azure, up to 7 days | A babysitter with fewer tools |
| 19 | API read notice | Announces GET reads with git's credential | Knocking before peeking |
| 20 | `sandbox.network.deniedDomains` | Blocks host API reads | A "do not visit" list |
| 21 | Second clone | Separate folder for new work during a watch | A second desk so you don't bump elbows |
| 22 | Refused git commands | stash, reset, checkout, add -A, commit -a | Things the helper can't touch alone |
| 23 | `.claude/skills/steward/SKILL.md` | Repo guidance for watches | House rules for the babysitter |
| 24 | `/tasks` | Lists the running watch as `/steward --tend` | Checking who's still on shift |
| 25 | `/ship stop` | Ends the watch after the current turn | Sending the babysitter home |
| 26 | The fence / `/ship terms` | Limits on what Claude may do unprompted | The playground fence |
| 27 | Blocked actions | Merge, approve, auto-merge, force-push | The buttons Claude can't press |
| 28 | Auto-merge risk | Host merges once checks pass | A door that opens itself |
| 29 | Idle-message lift | Your message lifts limits for that turn | When you talk, the fence opens a bit |
| 30 | `core.hooksPath=/dev/null` | Disables repo git hooks for watch git commands | Turning off the doorbell for the helper |
| 31 | `skillOverrides` (`ship-local`, `steward`) | Turns the commands off | Unplugging the machine |
| 32 | Effort level | low/medium/high/xhigh/max review depth | How hard the teacher looks |

## Frameworks and mental models

**1. The four-stage pipeline**
```
/ship:    [PR] -> [Review] -> [Watch] -> [You merge]
/steward:                     [Watch] -> [You merge]
```

**2. Pick a tool**

| Situation | Use |
|---|---|
| Finished change, want review + follow-up | `/ship` |
| PR open, skip review / restart watch | `/steward` |
| Review only | `/code-review` |
| Cloud fixes | Auto-fix |

**3. /ship commit decision ladder (first match wins)**
```
Other's PR? -> stop
Secret-looking filename (private)? -> stop
Your PR open? -> commit+push onto it
Public repo? -> push existing commits only
On default branch w/ commits? -> new branch + PR
```

**4. Trust boundary of a watch**

| Runs with your credentials | Why |
|---|---|
| Base-branch code | Merged in |
| Others' pushes | Merged in |
| Your tests/programs | Claude runs them |
| Your hooks | Run without asking |
| steward SKILL.md | Followed as instructions |

**5. Watch-enders by place**

| Where | Example |
|---|---|
| PR | merged, closed, 7 days |
| Keyboard | Esc / Ctrl+C |
| Checkout | branch switch, git config change |
| Session | `/clear`, `/resume`, plan mode |
| Failure | error, declined prompt, usage limit |

**6. GitHub vs other hosts**

| Capability | GitHub | Other hosts |
|---|---|---|
| Opens PR | Yes | No |
| Replies to comments / re-runs checks | Yes | No |
| Needs `gh` | Yes | No |
| Max duration | 7 days | 7 days |

## Short quotes
1. "Merge the pull request yourself." — *What Claude does during a watch*
2. "That message is a request to Claude, and Claude Code doesn't enforce it." — *Ask Claude to check with you first*
3. "/steward skips steps 1 and 2 and starts the watch." — *Intro*
4. "One press can end the watch, with no confirmation" — *What ends a watch*

## Q&A
1. **What are the four stages of /ship?** PR, review, watch, merge (by you).
2. **How does /steward differ?** It skips PR creation and review and starts the watch.
3. **Whose usage do these consume?** Yours, since they run in your session.
4. **Minimum GitHub CLI?** 2.63, signed in with `gh auth login`.
5. **Does /ship detect secrets inside files?** No, only by file name; check contents yourself.
6. **Which permission mode prevents a watch?** bypassPermissions.
7. **Why run /ship in the session where you made the change?** The commit message is written from that conversation.
8. **How do you cancel the commit or push?** Press Esc during the brief notice.
9. **When should you open the PR yourself first?** For drafts, another base, the PR template, GitHub Enterprise or forks.
10. **What can't Claude do unprompted during a watch?** Merge, approve, turn on auto-merge, force-push.
11. **How do you make Claude read another bot?** `/steward +botname`.
12. **What's missing on GitLab/Bitbucket/Azure watches?** Replying to comments, re-running checks, reading CI logs.
13. **How do you avoid host API reads?** Use an SSH remote or deny the host in `sandbox.network.deniedDomains`.
14. **Why does `git push -u` end a watch?** It changes git settings.
15. **How do you check a watch is running?** `/tasks`, look for `/steward --tend`.
16. **How can a watch still lead to a merge?** Auto-merge on the PR, or you messaging Claude while idle in auto mode.
17. **How do you disable both commands org-wide?** `skillOverrides` with `ship-local` and `steward` set to `off`.
18. **Do repo git hooks run on watch pushes?** No, hooks path is redirected to null.

## Flashcards

| Front | Back |
|---|---|
| `/ship` stages | PR → review → watch → you merge |
| `/steward` | Watch only |
| Default review effort | high |
| Undo /ship's commit | `git reset HEAD~1` |
| Exclude a new file | `git stash push -u -- <file>` |
| Unattended mode | auto mode |
| Blocks watch | bypassPermissions |
| Watch max length | 7 days |
| Stop a watch | `/ship stop` |
| See the fence | `/ship terms` |
| Watch task name | `/steward --tend` |
| Extra bot | `+botname` |
| Base on other host | e.g. `origin/main` |
| Repo watch guidance | `.claude/skills/steward/SKILL.md` |
| Refused git commands | stash, reset, checkout, add -A, commit -a |
| Hooks path trick | `git -c core.hooksPath=/dev/null` |
| Disable auto-merge | `gh pr merge --disable-auto <number>` |
| Skill behind /ship | `ship-local` |
| Min git | 2.38 |
| Min gh | 2.63 |
| Windows watch | Git for Windows + v2.1.339 |
| Combine args | Effort first: `/ship low 41 +my-lint-bot` |
