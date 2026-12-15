# Read and request reviews on a pull request — Study Notes

> **Source:** [Read and request reviews on a pull request – Claude Code Docs](https://code.claude.com/docs/en/code-review-pull-requests)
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

### Intro
Once an Owner enables Code Review, Claude posts inline findings, a review summary and a **Claude Code Review** check run. A review doesn't approve or block on its own. A Claude Approvals policy can use it and can change which PRs get automatic reviews. Without the plan, use `/code-review` locally.

### Severity levels
- 🔴 **Important**: fix before merging.
- 🟡 **Nit**: minor, still worth fixing.
- 🟣 **Pre-existing**: a bug that predates this PR.
Some findings have a collapsed **Why this was flagged** section explaining the reasoning and how Claude verified it.

### Respond to findings
- **Dismiss**: resolve the thread. A Claude Approvals check might not count your resolve.
- **Fix**: push a change. The next review resolves the thread if it judges the issue fixed. PR Steward may push its own fixes, so pull before you work.
- **Disagree**: reply. The thread stays open, and the next review reads replies and may resolve the thread or reply once. For repeat offenders, ask for a REVIEW.md rule.
You can merge with open findings unless branch protection requires resolved conversations.

### Check run output
The Checks tab shows a severity-sorted table, including findings GitHub refused as inline comments. Line findings that weren't posted appear as annotations in Files changed (red, yellow, gray). The conclusion is **neutral** or **skipped**, and GitHub treats both as passing for required checks.

### When a push keeps the earlier result
Two titles mean the earlier result was reused:
- *Code review skipped — no new changes*: no Important finding is open.
- *Code review not repeated — earlier findings still open*: push a fix, or resolve and push again.
On github.com this happens when the PR's added and removed lines are unchanged (empty commit, clean merge or rebase) and no Important thread was resolved. To force a review, comment `@claude review` or click **Re-run**.

> ⚠️ **Possible inconsistency:** the page says `@claude review` forces a fresh review here, but "What a later review covers" says a *full* re-review needs a separate command whose name is missing from the fetched text. Check the live page.

### Read the result from a script
The last line of the check run's Details text is an HTML comment carrying JSON severity counts (`bughunter-severity` with keys `nit`, `normal`, `pre_existing`). Steps: get the check-run ID with `gh api .../commits/<sha>/check-runs`, read `.output.text` and parse the last line with `jq`, then decide:
1. Title starts *not repeated* → no severity line; fail if gating.
2. Title ends *no new changes* → pass.
3. `normal` > 0 → Important findings exist; fail if gating.
4. Line missing → error. Treat it as no verdict, not as zero.
Note that **`normal` = Important**. The naming differs from the UI label. Counts include still-open findings from earlier reviews. Only the newest run per commit is listed.

### Request a review
Open, reopen or mark ready (in automatic modes), comment a command, push (Every push mode or a subscribed PR), click Re-run (failed, timed out or kept result; same-repo branches only), or wait for the one automatic retry after an interruption.

### Comment commands
- `@claude review` / `@claude review once`: one review, no subscription.
- `@claude review always`: review now and on later pushes.
- `@claude review stop` / `off` / `pause`: end the subscription. It doesn't cancel a running review, and Claude replies with a comment.
Conditions: a new top-level PR comment (not inline, not a review body, not an edit), the command on the first line (case-insensitive; a misspelled modifier falls back to a plain review), write/maintain/admin permission (bots don't count), and an open PR. Confirm by watching for *Code review queued…* then *in progress…*. Don't request again while a review on the latest commit is running. In Every push mode, `stop` doesn't stop push reviews; convert to draft instead. Before the July 2026 update, plain `@claude review` used to subscribe the PR, so use `always` now.

### Later reviews
Automatic follow-ups focus on what changed and post fewer nits and pre-existing findings. The review body counts what was left out ("outside the scope of this re-review…" / "found and not posted").

### Drafts and forks
Automatic reviews skip both. Commands work on drafts, and `always` takes effect once the PR is ready. Fork PRs need write access on the base repo and a fresh `@claude review` for every review.

### Coexisting with the GitHub Action
`@claude review` also triggers the Claude Code GitHub Action if it uses the default `@claude` trigger. Change the Action's `trigger_phrase` and its workflow `if` conditions.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | 🔴 Important | Bug to fix before merge | A big red stop sign |
| 2 | 🟡 Nit | Minor issue | A small smudge |
| 3 | 🟣 Pre-existing | Bug older than this PR | A crack that was already there |
| 4 | Why this was flagged | Collapsed reasoning and verification notes | "Here's how I know" |
| 5 | Resolve thread | Dismiss a finding | Erasing the sticky note |
| 6 | Auto-resolve on fix | Next review closes fixed threads | Teacher ticks it once fixed |
| 7 | Reply to disagree | Next review reads replies | Explaining yourself to the teacher |
| 8 | PR Steward | May push fixes for Important findings | A helper who fixes it for you |
| 9 | Checks tab table | Severity-sorted full findings list | The full report card |
| 10 | Annotations | Unposted line findings in Files changed | Highlighter marks on the page |
| 11 | Neutral / skipped conclusion | Both count as passing | A grey tick still lets you pass |
| 12 | Kept result | Push reuses the earlier review | "Nothing new, same grade" |
| 13 | No new changes | Kept result, no open Important findings | All clear, no need to recheck |
| 14 | Not repeated | Kept result, Important findings still open | Fix the big thing first |
| 15 | Same lines condition | Empty commit, clean merge or rebase | You only shuffled the pages |
| 16 | Re-run | Restart from the check run (same-repo only) | Press replay |
| 17 | Automatic retry | One retry after an interrupted session | Trying again once by itself |
| 18 | `bughunter-severity` line | JSON counts in the Details text | A secret tally at the bottom |
| 19 | `normal` key | Count of Important findings | "Normal" secretly means big oops |
| 20 | No-verdict rule | Missing line ≠ zero findings | No answer isn't a yes |
| 21 | `@claude review` | Single review | "Check me now" |
| 22 | `@claude review always` | Subscribe to push reviews | "Check me every time" |
| 23 | `@claude review stop` | Unsubscribe (also `off`, `pause`) | "You can stop checking now" |
| 24 | Top-level comment rule | Commands must be new top-level comments | Say it out loud, not in a whisper |
| 25 | First-line rule | Command at the start, on one line | Say the magic words first |
| 26 | Permission check | Write/maintain/admin; bots ignored | Only family can ring the bell |
| 27 | Queued / in progress titles | Confirm the request was accepted | "Your order is being made" |
| 28 | Scoped re-review | Later reviews focus on changes | Only checking the new pages |
| 29 | Fork PRs | Need base-repo write access, comment each time | Visitors ask every time |
| 30 | `trigger_phrase` | GitHub Action input to avoid clashes | Giving the other robot a different name |

## Frameworks and mental models

**1. Respond to a finding**
```
Finding ─┬─ agree ──> push fix ──> next review resolves
         ├─ wrong ──> resolve thread (may not count for Approvals)
         └─ unsure ─> reply ──> next review reads it
```

**2. Command cheat sheet**

| Command | Review now? | Subscribes? |
|---|---|---|
| `@claude review` / `once` | Yes | No |
| `@claude review always` | Yes | Yes |
| `@claude review stop/off/pause` | No | Unsubscribes |

**3. CI gate logic**
```
title starts "not repeated"? → fail (gate)
title ends "no new changes"? → pass
normal > 0? → fail (gate)
no severity line? → no verdict
else → pass
```

**4. Ways to trigger**

| Trigger | Works when |
|---|---|
| Open / ready | Once or Every-push repos |
| Push | Every push, or subscribed |
| Comment | Any open PR, write access |
| Re-run | Same-repo branch |
| Auto retry | Interrupted session |

**5. Where findings hide**
```
Inline comments → Checks tab table → Files changed annotations
```

## Short quotes
1. "By itself, a review doesn't approve or block your pull request." — *Intro*
2. "The thread stays open after you reply." — *Respond to findings*
3. "Treat that as no verdict rather than as zero findings." — *Read the result from a script*
4. "comments from bots don't start reviews." — *Comment commands*

## Q&A
1. **What are the three severities?** Important (🔴), Nit (🟡) and Pre-existing (🟣).
2. **How do you dismiss a finding?** Resolve its thread on GitHub.
3. **What happens after you push a fix?** The next review resolves the thread if it judges the issue fixed.
4. **Can you merge with open findings?** Yes, unless branch protection requires resolved conversations.
5. **Where are findings GitHub rejected as comments?** In the Checks tab table, or as Files changed annotations.
6. **What conclusion does the check run report?** Neutral or skipped, and both count as passing.
7. **When does a push keep the earlier result?** When the added and removed lines are the same and no Important thread was resolved.
8. **Which JSON key means Important?** `normal`.
9. **What if the severity line is missing?** Treat it as no verdict.
10. **`@claude review` vs `always`?** One review vs one review plus a subscription to later pushes.
11. **Does `stop` cancel a running review?** No.
12. **Does an edited comment trigger a review?** No, post a new top-level comment.
13. **How do you stop push reviews in an Every-push repo?** Convert the PR to a draft.
14. **What changed in July 2026?** Plain `@claude review` no longer subscribes. Use `always`.
15. **How do you avoid triggering the GitHub Action too?** Change its `trigger_phrase` and `if` conditions.
16. **Fork PR plus `always`?** It still needs a fresh `@claude review` each time.

## Flashcards

| Front | Back |
|---|---|
| 🔴 | Important: fix before merge |
| 🟡 | Nit |
| 🟣 | Pre-existing |
| Reasoning section | Why this was flagged |
| Check conclusion | Neutral or skipped (passing) |
| Kept result, all clear | Code review skipped — no new changes |
| Kept result, open Important | Code review not repeated |
| Severity JSON marker | `bughunter-severity` |
| Important JSON key | `normal` |
| Missing severity line | No verdict |
| Single review | `@claude review` / `once` |
| Subscribe | `@claude review always` |
| Unsubscribe | `stop` / `off` / `pause` |
| Required permission | Write, maintain or admin |
| Accepted signal | Code review queued… |
| Re-run limitation | Same-repo branches only |
| Auto retry count | Once |
| Action clash fix | Change `trigger_phrase` |
| Drafts with `always` | Starts when marked ready |
