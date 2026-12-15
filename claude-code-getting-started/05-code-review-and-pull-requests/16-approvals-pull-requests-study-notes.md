# Work with Claude Approvals on a Pull Request — Study Notes

> **Source:** [Work with Claude Approvals on a pull request – Claude Code Docs](https://code.claude.com/docs/en/approvals-pull-requests)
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

### What you see on a PR
When Approvals is on, evaluated PRs get a **Claude Approvals** check. It reports results in two places: the check's **title** (text next to its name in the checks list) and a single **Claude comment** that is edited in place as the result changes. If GitHub requires the check, merging waits for it. Drafts get no check.

### Getting to a passing check
A loop: read the title → do what it asks (get an approval, fix Code Review findings, wait) → reread after the next evaluation (pushes that change the diff can void earlier approvals) → merge when passing. Claude may also post an approving review if the policy allows. To find who owns the policy, look at who last edited `.claude/approvals.yml` on the default branch.

### Title families
- **Waiting for people** — e.g. *Waiting on human review from any person (1/2)*: counts are "approvals so far / required", and the author usually already counts as one. The title may name specific people/teams. *Claude's approval still stands; dismiss it* means GitHub refused to let Approvals dismiss Claude's old review; dismiss it manually or enable stale-approval dismissal (which then dismisses everyone's approvals on most pushes). Outside observe mode, GitHub shows these as *Action required*.
- **Waiting for a classifier** — *Waiting for Code Review*, *Waiting for repo/change_risk*, *Waiting for classifiers*: wait. *…has not run* / *had no result*: rerun the check.
- **Held** — *Held by Code Review's findings*: fix and push, or resolve threads if the policy's `findings` list names you. *Held by "<purpose>"*: ask the policy maintainer. *No rule applies to …*: maintainer must add a rule with no `if` covering the file. *This change breaks a policy file* / *Default branch policy file cannot be used*: fix the policy. A stale failed review may need a fresh review comment to retrigger.
- **Passed / nothing ran** — *Passed; no approval from Claude* (rule says `claude: comments`, uncovered/special files like symlinks, submodules, `.gitattributes`, or a `claude[bot]` PR without the second app). *Nothing ran, not blocking: no file is covered*. *Observe mode ended: not evaluated yet* — push or rerun; auto-merge PRs may merge immediately if it passes.

### Observe mode behaviour
Check ends neutral with an *(observe mode)* prefix. Exceptions: PRs changing policy/classifier files may wait for one person (author allowed) or fail if broken; a broken default-branch policy fails; *Withheld* holds back a pass (e.g. another open PR shares the same head commit); PRs to non-default branches get no check unless they touch policy/classifier files.

### Comment commands (write access needed; 😕 reaction = not fully carried out)
- `@claude approvals rerun` — re-evaluate latest commit (classifiers may rerun and bill). First line alone; forks need the full SHA as the only text after reviewing.
- `@claude approve` — counts as your approval for the check (optionally with full SHA; required on forks). Must be the only text. Withdraw by editing/deleting; edited comments never count, so post anew to re-approve. Use it on your own PR when the summary says you can.
- `@claude approvals resolve <ids>` — close 1–8 findings (IDs like `f-1a2b3c4d`) if the `findings` list names you.
- Bots (GitHub Apps) can trigger reruns, but that doesn't vouch for fork commits.

### Claude-opened PRs, forks, outsiders
- PRs from `claude[bot]` pass without Claude's approval until a **second app**, the Claude Approvals GitHub App, is installed (by a GitHub org owner) and linked (by someone who is both a GitHub org owner and Claude Owner/Primary Owner; otherwise contact support). Keep the required check source unchanged.
- Fork PRs: no classifier answer counts until a maintainer **vouches** by rerunning with the full SHA (title may say *No classifier result counts on this commit*). Separately, a pass needs approval from a maintainer other than the opener. Rules with `"!pr/authors"` can't be satisfied on forks; title may read *Cannot tell who wrote this change*.

> **Source quality flag:** several sentences in the fetched text are truncated where links were stripped (e.g. after "people may have to", and the command missing before ", which takes write access").

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Approvals check | GitHub check showing approval status | A scoreboard on your PR |
| 2 | Check title | Status text beside the check name | The headline of the scoreboard |
| 3 | Claude's comment | One edited-in-place comment with reasons | A note that keeps getting updated |
| 4 | Evaluation | Re-computing status after events like pushes/approvals | Recounting votes |
| 5 | Seat count (1/2) | Approvals counted / required | 1 of 2 chairs filled |
| 6 | Author counts as one | The author usually fills a seat automatically | You already voted for yourself |
| 7 | Action required | GitHub's pending marker outside observe | Yellow light |
| 8 | Stale Claude approval | Claude's old review GitHub won't let it dismiss | An old "yes" that won't go away |
| 9 | Waiting for classifier | Check pending on Code Review or custom classifier | Waiting for the teacher's grade |
| 10 | Held by findings | Code Review issues block passing | Homework sent back for fixes |
| 11 | Held by a rule | A specific policy rule blocks | One rule says "not yet" |
| 12 | No rule applies | Covered file but no applicable rule | Rulebook has no page for this |
| 13 | Passed; no approval from Claude | Check passes but Claude doesn't approve | OK'd, but no gold star |
| 14 | Nothing ran | No file covered; neutral, not blocking | Nobody had to look |
| 15 | Observe mode ended | PR not yet evaluated under enforcement | Practice is over, waiting for the real count |
| 16 | Withheld | Pass held back, e.g. duplicate head commit | Result kept in an envelope |
| 17 | `@claude approvals rerun` | Re-evaluate latest commit | "Count again" |
| 18 | `@claude approve` | Comment-based approval for the check | Raising your hand to say yes |
| 19 | `@claude approvals resolve` | Close listed finding IDs | Crossing off fixed issues |
| 20 | 😕 reaction | Command not fully carried out | Claude's confused face |
| 21 | Finding ID | Identifier like `f-1a2b3c4d` | Ticket number for an issue |
| 22 | Second GitHub App | Claude Approvals app needed to approve claude[bot] PRs | A second key so Claude can't approve its own work alone |
| 23 | Vouching | Maintainer rerun with SHA on a fork commit | A grown-up saying "I checked this" |
| 24 | Fork PR | PR from a fork or non-writer | Visitor's homework |
| 25 | Cannot tell who wrote this change | Title when `!pr/authors` can't be judged on a fork | Can't tell whose handwriting it is |

## Frameworks and mental models

**1. The PR loop**
```
Read title → act → wait for re-evaluation → read title → ... → passing → merge
```

**2. Title → action**

| Title family | Action |
|---|---|
| Waiting on human review | Get a write-access approval |
| Waiting for … | Wait |
| … has not run / no result | Rerun |
| Held by findings | Fix & push / resolve |
| Held by rule / No rule applies | Ask policy maintainer |
| Policy file broken | Fix the policy |

**3. Commands at a glance**

| Command | Purpose | Fork note |
|---|---|---|
| `@claude approvals rerun` | Re-evaluate | Add full SHA after review |
| `@claude approve` | Approve via comment | SHA required |
| `@claude approvals resolve <ids>` | Close findings | Need `findings` permission |

**4. Fork gate (two separate hurdles)**
```
Fork PR → [1] maintainer vouches (rerun + SHA) → classifiers count
        → [2] a maintainer other than opener approves → can pass
```

**5. Why "Passed; no approval from Claude"**
- `claude: comments` rule
- Uncovered or special file (symlink, submodule, `.gitattributes`)
- `claude[bot]` opened it without the second app

## Short quotes
1. "Approvals edits the same comment as the result changes" — *Get your pull request through Claude Approvals*
2. "After a push that changes the diff, earlier approvals can stop counting" — *Get your pull request through*
3. "Approvals doesn't count an edited comment as an approval" — *Comment commands for Approvals*
4. "no classifier's answer counts, Code Review's included." — *Pull requests from forks*

## Q&A
1. **Where is approval status shown?** In the check's title and in Claude's comment.
2. **What do the numbers in (1/2) mean?** Counted approvals versus required approvals.
3. **Does the author count?** Usually as one seat already.
4. **What to do with "Claude's approval still stands; dismiss it"?** Dismiss the review yourself or have someone allowed to do it.
5. **Side effect of enabling stale-approval dismissal?** Everyone's earlier approvals get dismissed on most pushes.
6. **What if a classifier "has not run"?** Rerun the check.
7. **How do you clear "Held by Code Review's findings"?** Fix and push, or resolve threads if you're on the findings list.
8. **Why might "No rule applies to" a file?** Rules cover it but none applies; add a rule with no `if`.
9. **What does a 😕 reaction mean?** The command wasn't fully carried out.
10. **How do you withdraw a comment approval?** Edit or delete your `@claude approve` comments.
11. **How many finding IDs can one resolve take?** One to eight.
12. **Why can a claude[bot] PR pass without Claude's approval?** The second Claude Approvals app isn't installed and linked.
13. **What does vouching do on a fork?** Lets classifiers run and count for that commit.
14. **Is vouching the same as approving?** No; a separate maintainer approval is also needed.
15. **What does Withheld mean in observe mode?** A pass is being held back, e.g. another PR has the same latest commit.
16. **Do PRs into non-default branches get a check in observe mode?** No, unless they change policy or classifier files.

## Flashcards

| Front | Back |
|---|---|
| Check name | Claude Approvals |
| Status text location | Check title |
| Comment behaviour | Edited in place |
| Drafts | Get no check |
| Policy owner lookup | Last editor of `.claude/approvals.yml` on default branch |
| Rerun command | `@claude approvals rerun` |
| Approve command | `@claude approve` |
| Resolve command | `@claude approvals resolve <ids>` |
| Max IDs per resolve | 8 |
| Finding ID format | `f-1a2b3c4d` |
| Failure reaction | 😕 |
| Required access for commands | Write access |
| Fork rerun requirement | Full latest commit SHA, only text |
| Observe check conclusion | Neutral |
| Uncovered files title | Nothing ran, not blocking: no file is covered |
| Second app needed for | Claude approving claude[bot] PRs |
| Who links second app | GitHub org owner + Claude Owner/Primary Owner |
| Fork title without vouch | No classifier result counts on this commit |
| `!pr/authors` on fork | No approval counts toward it |
| Edited approve comment | Doesn't count |
