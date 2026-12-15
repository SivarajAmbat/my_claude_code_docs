# Claude Approvals and Your GitHub Rules — Study Notes

> **Source:** [Claude Approvals and your GitHub rules – Claude Code Docs](https://code.claude.com/docs/en/approvals-github-rules)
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

### Big picture
The Approvals check only blocks merging if you make it a **required check** in GitHub. Your branch rules still decide what can merge. This page is for admins and security reviewers who need to see how policy and GitHub settings interact.

### Merges without human review
Obvious cases: the check is optional, or the policy is in observe mode. Even with enforcement plus a required check, a PR can merge with no independent human if:
- `seats: 0`, or `seats: 1` that the author fills
- a `from` list admits bots
- a machine user (account driven by a script/agent) counts as a person
- a `reuse` setting keeps seats after a push
- no rule covers the changed files (neutral = passing)
- an open PR still carries an old observe-mode neutral check (rerun before merge/queue)
- a classifier answer used in `if`, override, or `reuse` is steered by PR text
Direct pushes to the default branch get no check — require PRs in GitHub. Claude's approving review can satisfy a GitHub rule that wants one approval.

### Require one non-author human
A root rule with `paths: ["**"]`, `nested: inherit`, `claude: comments`, seats of 1 from `[humans, "!pr/authors"]`, and `advisory: [claude/code_review]`. Each piece: no `if`/override so classifiers can't relax it; Claude doesn't approve; applies under sub-policies (though a parent can still `bypass`); `humans` includes machine users unless you exclude their login (e.g. `"!acme-ci"`); `"!pr/authors"` excludes authors (and makes forks unsatisfiable); advisory keeps automatic reviews. Copy and narrow paths / raise counts for sensitive areas.

### Required reviews and CODEOWNERS
- **Required approvals**: GitHub may count Claude's approving review as one, but not a seat-filling author or an `@claude approve` comment. If you require the Approvals check, keep GitHub's count at ≤1 and express extra people via `seats`; otherwise PRs can stay blocked after the check passes.
- **CODEOWNERS**: GitHub can require code owner review; to name owners in policy, use a people list in `seats` on those paths.
- **Stale approvals**: Claude's review is tied to one commit; Approvals asks GitHub to dismiss it on the next push but GitHub may refuse. Turn on "Dismiss stale pull request approvals…" or "Require approval of the most recent reviewable push".

### Auto-merge and merge queues
With a policy that needs no human, auto-merge/queues can merge with nobody acting. Approvals doesn't evaluate queue-created commits: it stamps them passed (*Stamped for merge queue*) or neutral if last seen in observe mode. Entry to the queue is GitHub's decision and can happen while the check is still running — remove it if the check later fails. Rerun observe-era PRs before queueing. A GitHub org owner must accept the app's **Merge queues** permission, or queued commits get no check and wait.

### Who can change or loosen a policy
| Who | Power |
|---|---|
| Anyone who can merge to default branch | Edit policy files (protected; needs one write-access person, possibly the author) |
| Can create/push to `claude-config` | Set org rules, or bypass repo rules via `nested: bypass` |
| Claude Admin/Owner | Change config repo or turn off org policy |
| GitHub repo admin | Unrequire the check |
| Anyone bypassing all requiring rules | Merge past the check |
| Claude Owner | Turn off Approvals at org/repo/global scope |

### Steerable classifier answers
Policy and classifier definitions come from the default branch, but PR content can still steer an answer. If that answer lowers requirements (in `if`, override, or `reuse`), add the non-author-human rule as a floor.

> **Source quality flag:** some link text is missing in the fetched page (e.g. "follow a ,", "Claude's  can meet"), so a few references are inferred.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Required check | GitHub setting that makes the check block merges | The lock only works if you turn it |
| 2 | Branch rules | GitHub protection/rulesets that decide merges | House rules about the front door |
| 3 | Merge without human review | PR merging with no independent person approving | Homework turned in with no one checking |
| 4 | `seats: 0` | No approvals needed | Zero chairs to fill |
| 5 | Author-filled seat | Author counts toward `seats: 1` | Grading your own test |
| 6 | Bots in `from` | Letting apps fill seats | Robots allowed to vote |
| 7 | Machine user | Normal user account driven by automation | A robot wearing a person costume |
| 8 | `reuse` | Keeps approvals after pushes | Old "yes" still counts |
| 9 | Uncovered file | File no rule matches; neutral passes | Room the rulebook forgot |
| 10 | Steered classifier | PR text influencing a classifier's answer | Sweet-talking the referee |
| 11 | Direct push | Push to default branch without a PR; no check | Sneaking in the back door |
| 12 | `"!pr/authors"` | Excludes PR authors from a seat set | You can't vote on your own work |
| 13 | `nested: inherit` | Rule applies under subdirectory policies | Rule follows you into every room |
| 14 | `nested: bypass` | Parent rule replaces child rules | Parent's word overrides |
| 15 | Login exclusion | `"!acme-ci"` keeps a specific account out | Name on the "not allowed" list |
| 16 | Required approvals (GitHub) | GitHub's own approval count | GitHub's separate vote counter |
| 17 | CODEOWNERS | GitHub file naming path owners | Name tags on toy boxes |
| 18 | People list in seats | Naming specific owners in policy | Only these kids can sign |
| 19 | Stale approval | Old approval on an earlier commit | Permission slip for yesterday's trip |
| 20 | Auto-merge | GitHub merges once requirements pass | Door opens by itself |
| 21 | Merge queue | GitHub queue that tests combined commits | Line at the slide |
| 22 | Stamped for merge queue | Title given to queue commits | Pre-approved stamp |
| 23 | Merge queues permission | App permission needed for queue checks | Pass to enter the line area |
| 24 | Protected file | File controlling review, like the policy | The rulebook itself is guarded |
| 25 | `claude-config` repo | Org config repo for org-wide rules | Head office rulebook |

## Frameworks and mental models

**1. Leak checklist (merges with no independent human)**
```
seats 0/1? bots or machine users admitted? reuse? uncovered files?
old observe checks? classifier-relaxed rules? direct pushes allowed?
```

**2. Layered enforcement**

| Layer | Controls |
|---|---|
| Policy file | Who must approve |
| GitHub required check | Whether the check can block |
| GitHub branch rules | Final merge decision |

**3. GitHub settings to align**

| Setting | Recommendation |
|---|---|
| Required approvals | ≤1; put the rest in `seats` |
| CODEOWNERS | Mirror via people lists |
| Stale approvals | Dismiss / require latest push approval |

**4. Merge queue flow**
```
PR passes required checks → GitHub admits to queue → queue commit
   → Approvals stamps (no evaluation) → merge
Risk: admitted while check running; rerun observe-era PRs first
```

**5. Floor rule anatomy**

| Part | Role |
|---|---|
| no `if`/override | Classifiers can't relax |
| `claude: comments` | No Claude approval |
| `nested: inherit` | Survives sub-policies |
| `[humans, "!pr/authors"]` | Non-author person |
| `advisory` | Keep reviews running |

## Short quotes
1. "your branch rules decide what merges." — *Introduction*
2. "A push directly to the default branch gets no check." — *Merges without human review*
3. "Approvals doesn't evaluate the commits that a merge queue creates" — *Auto-merge and merge queues*
4. "A policy is a file in your repository, so your GitHub permissions decide who can change it." — *Who can change or loosen a policy*

## Q&A
1. **When does the check block merges?** Only when it's a required check in GitHub.
2. **Name three ways an enforced policy can still merge without a human.** `seats: 0`, author-filled `seats: 1`, uncovered files (also bots, machine users, reuse).
3. **Why are machine users a risk?** They count as people under `humans`.
4. **How do you keep a machine user out?** Add `"!<login>"` to the set.
5. **Why rerun observe-era PRs?** Their neutral check still passes in GitHub.
6. **How are direct pushes handled?** They get no check; require PRs in GitHub.
7. **Can GitHub count Claude's review?** Yes, as one approval.
8. **Does GitHub count `@claude approve`?** No.
9. **Why keep GitHub's required approvals at ≤1?** Otherwise PRs can stay blocked after the Approvals check passes.
10. **How do you express CODEOWNERS in policy?** People lists in `seats` on those paths.
11. **What happens to merge queue commits?** They're stamped passed (or neutral after observe), not evaluated.
12. **What if the queue permission isn't granted?** Queue commits get no check and entries wait.
13. **Who can bypass repo rules with an org rule?** Anyone able to push to `claude-config`'s default branch.
14. **Why are classifier answers risky in conditions?** PR text can steer them to lower requirements.
15. **What happens with `"!pr/authors"` on a fork?** No approval counts toward that seat.

## Flashcards

| Front | Back |
|---|---|
| Check blocks only when | Required in GitHub |
| Direct push to default branch | No check |
| Floor rule seat set | `[humans, "!pr/authors"]` |
| Keep reviews running | `advisory: [claude/code_review]` |
| Parent override of child rule | `nested: bypass` |
| Machine user counts as | A person |
| GitHub required approvals advice | No more than one |
| Stale approval settings | Dismiss stale / require latest push approval |
| Queue commit title | Stamped for merge queue |
| Needed app permission | Merge queues |
| Who edits policy | Anyone who can merge to default branch |
| Org config repo name | `claude-config` |
| Who unrequires the check | GitHub repo admin |
| Who turns off Approvals | Claude Owner |
| Who picks config repo | Claude Admin or Owner |
| Source of policy at eval | Default branch |
| Uncovered files result | Neutral = passing |
| Risky reuse effect | Keeps seats after push |
