# PR Steward — Study Notes

> **Source:** [PR Steward – Claude Code Docs](https://code.claude.com/docs/en/pr-steward)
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

### What PR Steward is
An agent that looks after your team's open GitHub pull requests. It pushes commits that respond to review feedback and tries to fix failing checks and merge conflicts, so you can open a PR and move on. Public beta on Team and Enterprise plans. An Owner of the Claude organization turns it on.

### How it works
It notices a problem on GitHub, works on it in a cloud session, then reports back on the PR. It does not approve or merge — branch protection should require the approvals you want.

### What it does on a pull request
While watching, it acts without asking (pushes, replies) and the PR carries the `claude-pr-steward-watching` label.

### When it starts
In repos set to **On**: when a PR is opened, reopened, or marked ready for review, or on the next push to an open PR it hasn't started on. It skips drafts, forks, bot-opened PRs and authors without write access. Owners can include drafts or switch to manual-only starts.

### What it fixes
- Failing checks — when the cause is in code the PR touches.
- Merge conflicts — merges the base branch in and resolves.
- Human review comments — small, specific changes plus a reply; may only reply for big or design-level requests.
- Review bot findings — Code Review's *Important* findings; lint findings and bugs from other bots.
- Claude Approvals check — fixes what a commit can fix (e.g. open Code Review findings); leaves waits for human approvals alone. A push can re-trigger the need for approvals.

### Stop or limit
Remove the label (or use a stop comment) for one PR; use Settings > Code on claude.ai for your future PRs.

### Fit, availability, cost
- One of the Claude Ship agents, with Code Review and Claude Approvals.
- Versus auto-fix and `/steward`: those run in *your* sessions, act as you, and use your usage. PR Steward acts as the Claude GitHub App and bills the organization. Auto-fix on a PR Steward is watching fails.
- Works with github.com or a connected GitHub Enterprise Server on port 443. Not available with Zero Data Retention, the HIPAA configuration, or customer-managed encryption keys (link text is missing in the capture; inferred from sibling pages).
- Billed by tokens to org usage credits; no spend limit until an Owner sets one.

> ⚠️ Source note: several link texts were missing from the fetched page (e.g. the alternative stop method, the settings page name), so some phrases are inferred from the related pages.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | PR Steward | Agent that maintains open GitHub PRs | A helper who tidies your homework after you hand it in |
| 2 | Public beta | Early release on Team/Enterprise | A new toy still being tested |
| 3 | Owner role | Claude org role needed to enable it | The grown-up with the keys |
| 4 | Cloud session | Where Steward does its work | A workshop far away |
| 5 | `claude-pr-steward-watching` | Label showing Steward is watching | A "being looked after" sticker |
| 6 | Acts without asking | Pushes and replies on its own | Cleans up without asking permission |
| 7 | No approve/merge | Steward never approves or merges | The helper can't sign the report card |
| 8 | Branch protection | GitHub rules requiring approvals | A locked gate needing a grown-up's OK |
| 9 | Start triggers | Open, reopen, ready-for-review, next push | The bell that wakes the helper |
| 10 | Skipped PRs | Drafts, forks, bots, no-write authors | Kids the helper doesn't babysit |
| 11 | Failing check fix | Fix when cause is in touched code | Fixing only the part you wrote |
| 12 | Merge conflict fix | Merge base branch and resolve | Untangling two crossed strings |
| 13 | Review comment handling | Small edits + reply; big ones reply only | Small chores done, big ones discussed |
| 14 | Important findings | Code Review findings Steward acts on | The red marks, not the pencil notes |
| 15 | Claude Approvals check | Check Steward works on when a commit helps | A checklist it can tick some boxes on |
| 16 | Claude Ship | Family of agents: Code Review, Approvals, Steward | A team of three helpers |
| 17 | Auto-fix | Session feature acting as you | Doing it yourself with your own allowance |
| 18 | `/steward` | Command running similar work in your session | Calling the helper to your own desk |
| 19 | Claude GitHub App | Identity Steward acts as | The helper's own name badge |
| 20 | GitHub Enterprise Server | Self-hosted GitHub, port 443 | Your school's private playground |
| 21 | Compliance exclusions | ZDR, HIPAA, CMEK block it | Rooms the helper can't enter |
| 22 | Usage credits | Org token billing | The family piggy bank |
| 23 | Spend limit | Owner-set cap; none by default | A rule on how much can be spent |

## Frameworks and mental models

**1. Lifecycle loop**
```
Problem on GitHub ──> cloud session works ──> push / reply ──> report on PR ──> keep watching
```

**2. What gets fixed**

| Signal | Steward's action |
|---|---|
| Failing check (touched code) | Attempt fix |
| Merge conflict | Merge base + resolve |
| Small review ask | Change + reply |
| Large/design ask | Reply only |
| Approvals waiting on humans | Leave alone |

**3. Steward vs your own tools**

| | PR Steward | Auto-fix / `/steward` |
|---|---|---|
| Runs in | Org cloud session | Your session |
| Acts as | Claude GitHub App | You |
| Billed to | Organization | Your usage |

**4. Safety split** — Steward writes code; humans (via branch protection) approve; GitHub merges.

**5. Stop levels** — one PR (label/comment) → your future PRs (Settings > Code) → org/repo (Owner).

## Short quotes
1. "PR Steward is an agent that works on your team's open GitHub pull requests." — *Intro*
2. "Steward is designed not to approve or merge pull requests." — *Intro*
3. "It has no spend limit of its own until you" set one. — *What PR Steward costs*
4. "If you ask to auto-fix a pull request that PR Steward is watching, the request fails." — *How PR Steward differs*

## Q&A
1. **What does PR Steward do?** Pushes fixes for review feedback, failing checks and merge conflicts on open PRs.
2. **Who can turn it on?** An Owner of the Claude organization.
3. **Which plans?** Team and Enterprise, in public beta.
4. **Does it merge PRs?** No; it is designed not to approve or merge.
5. **How do you know it's watching?** The `claude-pr-steward-watching` label.
6. **When does it start automatically?** On open, reopen, ready-for-review, or first push it sees.
7. **Which PRs are skipped?** Drafts, forks, bot PRs, and authors without write access.
8. **How does it treat a design-level review comment?** Replies, possibly without pushing.
9. **Which Code Review findings does it act on?** Those marked Important.
10. **How do you stop it on one PR?** Remove the watching label (or post a stop comment).
11. **How is it different from auto-fix?** Auto-fix acts as you and uses your usage; Steward acts as the GitHub App and bills the org.
12. **Where must repos live?** github.com or GitHub Enterprise Server on port 443.
13. **Which settings block it?** Zero Data Retention, HIPAA configuration, customer-managed keys.
14. **How is it billed?** By tokens against the org's usage credits.

## Flashcards

| Front | Back |
|---|---|
| PR Steward in one line | Agent that fixes your open PRs' checks, conflicts, feedback |
| Required role | Claude org Owner |
| Watching label | `claude-pr-steward-watching` |
| Approves/merges? | Never |
| Guard for merges | GitHub branch protection |
| Auto start events | Open, reopen, ready for review, next push |
| Skipped by default | Drafts, forks, bots, no-write authors |
| Failing check rule | Only if cause is in touched code |
| Conflict approach | Merge base branch in |
| Bot findings handled | Code Review Important; lint & bugs from others |
| Approvals check | Fixes commit-fixable waits only |
| Sibling agents | Code Review, Claude Approvals |
| Identity | Claude GitHub App |
| Auto-fix on watched PR | Fails |
| Default spend limit | None until set |
| Blocking compliance | ZDR, HIPAA, CMEK |
