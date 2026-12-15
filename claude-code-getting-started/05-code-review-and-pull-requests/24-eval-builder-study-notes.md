# Test and tune code review with /eval-builder — Study Notes

> **Source:** [Test and tune code review with /eval-builder – Claude Code Docs](https://code.claude.com/docs/en/eval-builder)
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

### What it is
`/eval-builder` measures how well `/code-review` would have caught bugs from your own history. It replays the review on old PRs that introduced bugs you later fixed, shows hits and misses, and helps you write `REVIEW.md` rules to close gaps. It can also test Claude Approvals classifiers.

### Three-step loop
1. Find past bug-introducing PRs and save them as a test set.
2. Review each PR as it was at merge time and see which bugs are caught.
3. Add a `REVIEW.md` rule for misses and re-run.

### When to use
Evaluate `/code-review` on your code, investigate an escaped bug, or validate a root `REVIEW.md` change before merging.

### Requirements (public beta)
Claude subscription (no API keys — unset `ANTHROPIC_API_KEY`), v2.1.346+, telemetry on (`DISABLE_TELEMETRY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` etc. turn it off), a full clone with fix/revert history, a session model other than Claude Opus 5 (e.g. Opus 5.5) for code review evals, Git Bash on native Windows. Some org configurations are excluded (text truncated in source).

### Building a test set
Run `/eval-builder` at the repo root. Point Claude to your incident records or use Git history alone; it proposes up to three buggy PRs plus similar healthy ones. You verify each, then save to `.claude/code-review/eval/` — commit that folder to share.

### Running and reading an eval
By default each PR is reviewed three times at high effort. Claude shows the review count and a cost limit beforehand (actual spend can exceed it). Scores:
- **Recall** — known bugs caught; a bug counts if more than half its PR's reviews rate it important.
- **Noise** — average comments per healthy-PR review (comments you label as real bugs are excluded).
These are for `/code-review`, not the managed Code Review service. Ask Claude why bugs were missed; check whether disappearing noise included real bugs.

### Growing and tuning
Aim for ≥20 buggy PRs and as many healthy ones. At 20, about a third is held out as a final check where you only see totals. Tuning protocol: freeze auto-updates, model and set; run twice to gauge variance; add a rule; re-run and let Claude judge if the change beats chance; merge `REVIEW.md` to the default branch (the managed service reads it too).

### Classifier evals
`/eval-builder classifier <name>` (e.g. `change_risk`). The classifier's output key must use criteria/ordinal types. You label expected answers for past PRs; the eval reports right/wrong (majority of 3 reviews). Fix by editing classifier files and re-running.

**Source inconsistencies flagged:** several sentences in the fetched text are cut off ("/eval-builder can also", "organizations that have", "Classifier evals also"), and some terms appear with missing words (e.g. "which of your repository's past bugs  misses"). The "Claude Opus 5 / 5.5" model requirement is unusual; confirm on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/eval-builder` | Tool to measure and tune `/code-review` | A practice test for the homework checker |
| 2 | Eval | Running the review on known cases and scoring it | Giving the checker a quiz |
| 3 | Test set | Past PRs, buggy and healthy | The quiz questions |
| 4 | Bug-introducing PR | PR whose bug was later fixed | A question with a known wrong answer |
| 5 | Healthy PR | PR with no known bug | A question that's already right |
| 6 | As-merged replay | Reviewing the PR's state at merge | Rewinding time to that day |
| 7 | REVIEW.md | Rules the review follows | The checker's rulebook |
| 8 | Gap | A bug the review misses | A mistake the checker didn't see |
| 9 | Public beta | Early, may change | A new ride still being tested |
| 10 | Subscription-only | API keys unsupported | Needs a membership card |
| 11 | Telemetry requirement | Disabling telemetry disables the tool | It needs to phone home |
| 12 | Full clone | Complete git history needed | The whole diary, not a page |
| 13 | Model requirement | Not Opus 5 for code review evals | Use the right grader |
| 14 | Incident records | Where you log past bugs | The "oops" notebook |
| 15 | `.claude/code-review/eval/` | Saved test set folder | The quiz folder |
| 16 | Sharing | Commit the folder | Passing the quiz to classmates |
| 17 | Three runs at high | Default replay settings | Asking three times to be sure |
| 18 | Cost limit | Estimate shown before running; can be exceeded | A price tag that might go up |
| 19 | Recall | Share of known bugs caught | How many traps it spotted |
| 20 | Important severity | Rating needed to count a catch | Marked with a big red X |
| 21 | Majority rule | Over half of reviews must flag | Most judges must agree |
| 22 | Noise | Comments per healthy-PR review | Nagging when nothing's wrong |
| 23 | Labeling real bugs | Removes them from noise | "Actually, that was a real mistake" |
| 24 | Held-out third | Final check you only see totals for | Secret exam questions |
| 25 | Variance check | Run twice before changing | Weighing yourself twice |
| 26 | Chance threshold | Change must beat random variation | Was it luck or real? |
| 27 | Freeze conditions | No auto-update, same model and set | Same test conditions each time |
| 28 | Approvals classifier | Custom PR classifier (e.g. risk) | A sorting hat for PRs |
| 29 | Criteria/ordinal types | Required output key types | Answers on a set scale |
| 30 | `change_risk` | Example classifier name | "How scary is this change?" |
| 31 | Service vs command | Managed Code Review can score differently | School checker vs your friend |

## Frameworks and mental models

**1. The tune loop**
```
Find bugs -> Build set -> Run eval -> Read Recall/Noise
     ^                                   |
     +------ add REVIEW.md rule <--------+
```

**2. Score pair**

| Metric | Want | Means |
|---|---|---|
| Recall | High | Catches known bugs |
| Noise | Low | Quiet on healthy PRs |

**3. Rule-testing protocol**

| Step | Why |
|---|---|
| Freeze model/updates/set | Comparable runs |
| Run twice | Know variance |
| Add rule | The change |
| Re-run | Beat chance? |
| Merge REVIEW.md | Take effect |

**4. Set size guide**
```
< 20 buggy PRs -> scores jumpy
>= 20 buggy    -> ~1/3 held out as final check
```

**5. Two eval modes**

| Mode | Command | Measures |
|---|---|---|
| Code review | `/eval-builder` | Recall, Noise |
| Classifier | `/eval-builder classifier <name>` | Right/Wrong answers |

## Short quotes
1. "Aim for at least 20 that introduced a bug, and as many healthy ones" — *Grow a test set*
2. "Some may have been real bugs." — *Read eval scores*
3. "By default, /code-review reviews each pull request three times at high effort." — *Run an eval*

## Q&A
1. **What does /eval-builder measure?** Which past bugs `/code-review` catches.
2. **Can you use an API key?** No, a Claude subscription is required.
3. **Minimum version?** v2.1.346.
4. **What disables it?** Turning off telemetry or nonessential traffic.
5. **Where's the test set saved?** `.claude/code-review/eval/`.
6. **How many candidate buggy PRs does Claude find initially?** Up to three, plus healthy ones.
7. **Default eval runs?** Three reviews per PR at high effort.
8. **When is a bug "caught"?** Over half its PR's reviews rate it important.
9. **What is Noise?** Average comments per review of a healthy PR.
10. **Do scores apply to the managed Code Review?** Not directly; it runs its own review.
11. **Target set size?** ≥20 buggy PRs and as many healthy.
12. **What is the held-out third for?** Checking rules generalize beyond what you wrote them for.
13. **Why run twice before a change?** To measure run-to-run variance.
14. **Final step to apply a rule?** Merge REVIEW.md to the default branch.
15. **How to test a classifier?** `/eval-builder classifier <name>`.
16. **Why be cautious when noise drops?** Some removed comments may have been real bugs.

## Flashcards

| Front | Back |
|---|---|
| Start eval | `/eval-builder` |
| Status | Public beta |
| Min version | v2.1.346 |
| Auth | Subscription, no API key |
| Test set folder | `.claude/code-review/eval/` |
| Default runs | 3 × high effort |
| Recall | Known bugs caught |
| Catch threshold | >½ of reviews mark important |
| Noise | Comments per healthy review |
| Target size | ≥20 buggy PRs |
| Held-out share | ~⅓ |
| Variance check | Run twice first |
| Rule file | root `REVIEW.md` |
| Classifier eval | `/eval-builder classifier <name>` |
| Example classifier | `change_risk` |
| Windows need | Git Bash |
| Excluded model | Claude Opus 5 |
