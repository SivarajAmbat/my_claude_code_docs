# Troubleshoot Code Review — Study Notes

> **Source:** [Troubleshoot Code Review – Claude Code Docs](https://code.claude.com/docs/en/code-review-troubleshooting)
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

### Start with the check run title
The title of the **Claude Code Review** check run shows how far a review got:
- *queued… / in progress…*: wait.
- *found no issues*: finished. On a re-review, check the body for counts of findings it left out.
- *issues found*: finished. If nothing shows on the diff, look in the other locations below.
- *skipped — no new changes*: earlier result kept; comment `@claude review` to force a new review.
- *not repeated — earlier findings still open*: push a fix, or comment `@claude review`.
- *failed / timed out*: retrigger.
- *not run: no policy rule uses it*: the Claude Approvals policy didn't ask for a review.
- *declined*: read the summary; it's often a budget problem.
- *No check run*: comment `@claude review`, then debug.

### A comment command didn't start a review
A 👀 reaction is **not** confirmation. Look for the queued or in-progress check run. Causes:
- The repo isn't enabled. Ask an Owner. An Approvals policy might still allow a bare `@claude review`.
- The comment breaks a rule: inline, in a review body, or an edit. Repost it as a new top-level comment.
- No write/maintain/admin permission. For forks, the base repo is what counts. Claude may reply with a tip.
- The budget ran out. The comment starts with "⚠️ Code review skipped".

### Not run: no policy rule uses it
The repo's Claude Approvals policy didn't call for a review. Comment `@claude review`, or name Code Review in a policy rule that has a verdict and matches the changed files.

### Budget messages
- *monthly code review spending cap* reached → wait for the next billing period, or have an Owner raise the limit.
- *no extra usage available* → credits are empty or the org limit was hit. Add credits or raise the limit.
- *too low to start another review* → the remainder is under one review's cost.
After the budget is fixed, someone with write access comments `@claude review`.

### Failed or timed out
If the summary says a new review was queued automatically after an interruption, wait. Otherwise comment `@claude review` or click **Re-run** (not for forks).

### Findings not inline
Check the Checks tab table, Files changed annotations, whole-file comments in Conversation, and an **Additional findings** heading in the review body.

### REVIEW.md messages
- Applied from an **unprotected** default branch → only the root file was read.
- Branch protection couldn't be confirmed → every REVIEW.md was skipped.
- A link points to a modified file, or there are too many links → the root or some subdirectory files were skipped. Causes: more than 64 links, a malformed link, or a link to a changed file (write the rule inline instead).
- Include lines skipped → the root applied but the included files didn't. Recheck the include and skill rules.

### Setup problems
- **Repo not listed**: search for it by name (long lists load only partly), and make sure the GitHub App has access.
- **No check run on the test PR**: confirm the Review switch is on, the repo is listed and the app has access. Mark the draft ready, or on Manual repos comment `@claude review`.

> ⚠️ **Flag:** the page says it lists "four" REVIEW.md messages and does list four. The third, though, bundles three separate causes, so there are really more distinct failure modes than the count suggests.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Check run title | Status label showing review progress | The sign on the shop door |
| 2 | Queued / in progress | Review waiting or running | "Cooking, please wait" |
| 3 | Found no issues | Finished with no findings | Clean plate |
| 4 | Issues found | Finished with findings | Some boo-boos spotted |
| 5 | Skipped — no new changes | Earlier result kept | Same homework, same grade |
| 6 | Not repeated | Kept result with open Important findings | Fix the big thing first |
| 7 | Failed / timed out | Review didn't finish | The oven broke |
| 8 | Not run: no policy rule | Approvals policy didn't request a review | The rulebook said "skip this one" |
| 9 | Declined | Review refused, often over budget | Shop closed today |
| 10 | No check run | No review started | Nobody answered the door |
| 11 | 👀 not confirmation | Reaction doesn't guarantee a review | A wave isn't a promise |
| 12 | Top-level comment rule | Command must be a new top-level comment | Say it to the whole room |
| 13 | Write-access requirement | Write/maintain/admin to request | Only family can ask |
| 14 | Base repo permission | Counts for fork PRs | The house owner's say counts |
| 15 | Tip reply | Claude explains why no review ran | A helpful note |
| 16 | "⚠️ Code review skipped" | Prefix of a budget comment | Out-of-money sign |
| 17 | Spending cap reached | Code Review monthly limit hit | Monthly allowance spent |
| 18 | No extra usage | Credits empty or org limit hit | Jar is empty |
| 19 | Too low | Remainder below one review's cost | Not enough for one more |
| 20 | Automatic requeue | Interrupted sessions retried once | Tries again by itself |
| 21 | Re-run | Manual restart (not for forks) | Press replay |
| 22 | Additional findings | Review-body section for extra findings | Notes at the bottom |
| 23 | Whole-file comment | Finding not tied to a line | A note on the whole page |
| 24 | Files changed annotation | Unposted line finding shown inline | Highlighter marks |
| 25 | Unprotected default message | Only the root REVIEW.md was read | Only the front page counted |
| 26 | Protection unconfirmed | All REVIEW.md skipped | Couldn't check the lock, ignored the note |
| 27 | Link problems | Too many, malformed, or pointing at changed files | Broken or too many arrows |
| 28 | Include lines skipped | Root applied, includes didn't | The extra pages fell out |
| 29 | Partial repo list | Search, because the dialog loads only part | Look in the drawer, not just on top |

## Frameworks and mental models

**1. Triage by title**

| Title | Action |
|---|---|
| queued / in progress | Wait |
| no issues / issues found | Read results |
| skipped / not repeated | Fix or `@claude review` |
| failed / timed out | Re-run or comment |
| not run: policy | Comment or edit policy |
| declined | Check budget |
| none | Comment, then debug |

**2. Comment didn't work?**
```
Repo enabled? → top-level new comment? → write access (base repo)? → budget left?
```

**3. Budget message decoder**

| Phrase | Fix |
|---|---|
| spending cap | Wait or raise CR limit |
| no extra usage | Add credits / raise org limit |
| too low | Raise limit or add credits |

**4. Where findings live**
```
Inline → Checks table → Files changed annotations → whole-file comments → "Additional findings"
```

**5. Setup checklist**
```
Review switch ON ✔  Repo listed ✔  App has access ✔  PR ready (or @claude review on Manual) ✔
```

## Short quotes
1. "start with the Claude Code Review check run. Its title says how far the review got." — *Intro*
2. "An 👀 reaction on your comment doesn't confirm a review is coming." — *A comment command didn't start a review*
3. "the review skipped every REVIEW.md." — *The check run mentions REVIEW.md*

## Q&A
1. **What should you check first?** The Claude Code Review check run title.
2. **Does 👀 mean a review is coming?** No, look for the queued or in-progress check run.
3. **Why might `@claude review` do nothing?** The repo isn't enabled, the comment is in the wrong form, you lack permission, or the budget ran out.
4. **Which permission counts on a fork PR?** Write access on the base repo.
5. **What does "not run: no policy rule uses it" mean?** The Approvals policy didn't ask for a review.
6. **How do you bring automatic reviews back under a policy?** Name Code Review in a rule that has a verdict and matches the changed files.
7. **What does "monthly code review spending cap" mean?** The Code Review limit was reached.
8. **What does "no extra usage available" mean?** Credits are empty or the org limit was hit.
9. **What do you do after restoring the budget?** Comment `@claude review`.
10. **When should you just wait after a failure?** When the summary says a new review was queued automatically.
11. **Can you Re-run on forks?** No, comment instead.
12. **Where else can findings appear?** In the Checks table, annotations, whole-file comments and Additional findings.
13. **What does the unprotected-default message mean?** Only the root REVIEW.md was read.
14. **What if REVIEW.md links to a changed file?** Write the rule directly in REVIEW.md.
15. **Repo missing from the Add dialog?** Search for it by name and grant the app access.

## Flashcards

| Front | Back |
|---|---|
| First diagnostic | Check run title |
| 👀 reaction | Not confirmation |
| Confirm accepted | Code review queued… |
| Budget comment prefix | ⚠️ Code review skipped |
| Spending cap phrase | CR monthly limit hit |
| No extra usage | Credits/org limit exhausted |
| Too low | Remainder < one review |
| Declined title | Often budget-related |
| Policy title | not run: no policy rule uses it |
| Failed/timed out fix | `@claude review` or Re-run |
| Re-run on forks | Not available |
| Auto retry | Once after interruption |
| Hidden findings heading | Additional findings |
| Protection unconfirmed | All REVIEW.md skipped |
| Link cap | 64 |
| Missing repo fix | Search + grant app access |
| Test PR on Manual | Comment `@claude review` |
