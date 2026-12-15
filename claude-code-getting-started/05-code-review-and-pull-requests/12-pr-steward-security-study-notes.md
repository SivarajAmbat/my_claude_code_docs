# What PR Steward can access — Study Notes

> **Source:** [What PR Steward can access – Claude Code Docs](https://code.claude.com/docs/en/pr-steward-security)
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

### Scope
Explains Steward's GitHub identity, permissions, repositories, session setup and the limits on approving/merging. It acts as the Claude GitHub App (on GitHub Enterprise Server, as the app your org created) inside a cloud session. Details apply to Anthropic-hosted environments; self-hosted differs.

### GitHub access
- **Repositories:** read/write on the PR's own repo; github.com search can surface other repos the org added for Steward; can fetch public github.com repos.
- **Permissions:** read/write on contents, pull requests, issues; where granted, read on checks and statuses, write on Actions; on github.com possibly write on workflows (so it can edit workflow files).
- **Token:** held outside the sandbox; `gh`/`git` traffic is routed through Anthropic's service, which injects it.

### Session environment
Runs in a cloud session started in **auto mode**; permission requests are denied. Anthropic sends it comments/reviews from the author, write-access users and bots — but reading the PR directly can expose anyone's text. Instruction files come from the default branch.

### Limits on approvals and merges
- **Refused by Anthropic's service:** approving a PR; changing branch protection, rulesets or statuses, or writing check runs; deleting branches; pushing tags.
- **Left to GitHub branch rules:** merging, enabling auto-merge, force-pushing (pre-screened by permission rules + auto mode's model judgment — bypassable by rephrased commands); pushing to other branches the app can push to; dismissing reviews.
- Therefore: require reviews via rulesets and keep the app off bypass lists (classic rule: off "Allow specified actors to bypass required pull requests").

> ⚠️ Source note: the page says Steward is "designed not to" merge, yet merge requests are allowed through and only filtered by text rules and a model check. Treat GitHub rules as the real guard.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude GitHub App identity | Steward's acting account | The helper's badge |
| 2 | GHES app | Org-created app on Enterprise Server | A homemade badge |
| 3 | Anthropic-hosted environment | Default session location | Helper's official workshop |
| 4 | Self-hosted caveat | Different access rules | Your garage has other rules |
| 5 | Own repo read/write | Primary repo access | Full access to its own desk |
| 6 | Cross-repo search | Other org-added github.com repos | Peeking at classmates' shared books |
| 7 | Public repo fetch | Can pull public github.com repos | Library books anyone can read |
| 8 | Contents/PR/issues write | Core permissions | Can write in the notebook |
| 9 | Checks & statuses read | Optional read | Can see the scoreboard |
| 10 | Actions write | Optional | Can press CI buttons |
| 11 | Workflows write | github.com option to edit workflow files | Can change the factory rules |
| 12 | Token outside sandbox | Proxy injects credential | Key kept by the guard, not the kid |
| 13 | Auto mode | Session mode; prompts denied | No asking, just doing what's allowed |
| 14 | Comment filtering | Author, writers and bots forwarded | Only trusted notes are delivered |
| 15 | Direct-read exposure | Can still see anyone's text | Can overhear strangers anyway |
| 16 | Default-branch instructions | Where config is read | Rules from the main poster |
| 17 | Refused: approve | Service blocks approvals | Can't sign the report card |
| 18 | Refused: protection changes | Rulesets, statuses, check runs | Can't change the rules or scores |
| 19 | Refused: delete branch / push tags | Blocked | Can't throw away folders or stamp labels |
| 20 | Allowed: merge/auto-merge/force-push | Left to GitHub rules | Can try to open the gate if unlocked |
| 21 | Two pre-checks | Permission rules + model judgment | Two hall monitors, not perfect |
| 22 | Push to other branches | Wherever the app can push | Can write in other notebooks if allowed |
| 23 | Dismiss review | Controlled by branch rules | Can erase a teacher's mark unless locked |
| 24 | Bypass list hygiene | Keep app off | Helper can't skip the line |

## Frameworks and mental models

**1. Request routing**
```
Session (no token) ─gh/git─> Anthropic service (+token, filters) ─> GitHub (branch rules) 
```

**2. Who guards what**

| Action | Guard |
|---|---|
| Approve PR | Anthropic refuses |
| Change protection/statuses/check runs | Anthropic refuses |
| Delete branch / push tags | Anthropic refuses |
| Merge / auto-merge / force-push | Pre-checks + GitHub rules |
| Push other branches | GitHub rules |
| Dismiss reviews | GitHub rules |

**3. Comment trust**

| Source | Forwarded? |
|---|---|
| PR author | Yes |
| Write-access users | Yes |
| Bots | Yes |
| Others | Not forwarded, but readable directly |

**4. Defense in depth** — text rules → model judgment → GitHub branch rules (the only hard guarantee).

**5. Hosted vs self-hosted** — hosted: token proxy and refusals apply; self-hosted: session credentials can bypass Anthropic's refusals.

## Short quotes
1. "The app's token is kept outside the session's sandbox." — *GitHub access*
2. "The session is started in auto mode, and a request for permission is denied." — *Session environment*
3. "a command that's written another way can pass both." — *Requests left to GitHub's branch rules*

## Q&A
1. **What identity does Steward use?** The Claude GitHub App (org-created app on GHES).
2. **Which repo can it write to?** The PR's own repo (plus branches GitHub allows the app).
3. **Can it read other repos?** Via github.com search for org-added repos, and public repos.
4. **Core permissions?** Read/write contents, pull requests, issues.
5. **Why might it edit workflow files?** The github.com install can grant write on workflows.
6. **Where's the token?** Outside the sandbox; injected by Anthropic's service.
7. **What mode does a session start in?** Auto mode; permission prompts denied.
8. **Whose comments are forwarded?** Author, write-access users, bots.
9. **Name four refused requests.** Approve PR, change protection/statuses/check runs, delete branch, push tags.
10. **Is merging blocked?** Not by the service; pre-checks and GitHub rules govern it.
11. **Why aren't pre-checks enough?** Text matching and model judgment can be evaded by rephrasing.
12. **How to limit review dismissal?** GitHub's "Restrict who can dismiss pull request reviews".
13. **Key ruleset advice?** Require reviews and keep the app off bypass lists.

## Flashcards

| Front | Back |
|---|---|
| Acting identity | Claude GitHub App |
| Core write perms | Contents, PRs, issues |
| Optional perms | Checks/statuses read, Actions write, workflows write |
| Token location | Outside sandbox |
| Session mode | Auto mode |
| Permission prompts | Denied |
| Instruction source | Default branch |
| Refused #1 | Approving PRs |
| Refused #2 | Changing rules/statuses/check runs |
| Refused #3 | Deleting branches |
| Refused #4 | Pushing tags |
| Merge guard | GitHub branch rules |
| Pre-check weakness | Rephrased commands slip through |
| Classic bypass list | Allow specified actors to bypass required PRs |
| Forwarded comments | Author, writers, bots |
