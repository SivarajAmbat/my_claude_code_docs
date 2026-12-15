# Troubleshoot Claude Approvals — Study Notes

> **Source:** [Troubleshoot Claude Approvals – Claude Code Docs](https://code.claude.com/docs/en/approvals-troubleshooting)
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
Four problem types: no check appeared, check doesn't pass, policy file refused, classifier gave no answer. Titles not covered here are explained on the pull request page.

### No check appeared
If Approvals can't run, it may post nothing. Self-checks:
- PR is a draft → mark ready.
- Policy not at root `.claude/approvals.yml` on default branch with `version: 1` → move/fix.
- Nothing happened since merge → push a commit.
- Observe mode + non-default target branch → expected (unless policy/classifier files change).
- Enforced but no rule covers any changed file → expected behaviour for uncovered files.

**Claude commented but no check:**
- "did not run on this change" → follow the comment; often a file moved into/out of covered paths — split into an add PR and a remove PR.
- "More than one Claude organization is connected…" → the right org's Owner clicks **Connect** next to the GitHub org in Organization settings > Claude Ship, then push.

**Ask an Owner to check:** org eligibility (Availability), GitHub App access and linking (Organization settings > Git providers), and whether Approvals is off (Approvals column / Approve row in Claude Ship).

**IP allow lists:** GitHub may refuse Approvals' requests from unlisted IPs, giving no check or comment. Have the GitHub org/enterprise owner allow all Anthropic outbound addresses, then push.

### Doesn't pass after resolving a thread
Your resolve only counts if the policy's `findings` list names you. Otherwise push a fix or ask a listed person.

### Passes but GitHub still blocks
Read the rule in GitHub's merge box. Often GitHub requires a review the policy doesn't — get a non-author to approve via a GitHub review.

### Refused policy files
| Title | Faulty copy | Fix |
|---|---|---|
| This change breaks a policy file | The PR's own | Fix in this PR (see *Policy files in this change*) |
| Default branch policy file cannot be used / must be version 1 / is too large | Root on default branch | New PR from a repo branch; its check will fail regardless, so someone who can bypass may need to merge |
| A policy file cannot be used | A directory policy on default branch | Same as root |
If the summary names the org policy, fix it in the config repo. After merging a fix, wait ~5 minutes and rerun on stale PRs (forks need SHA).

**Refusal messages (one refusal disables the whole file):**
- unknown key at this place → check spelling and level.
- names no fact or usable classifier → check fact names; ensure `def.yml` loads.
- condition has no NOT → use the opposite operator.
- login needs single quotes → `'ana-acme'`; bots as `bot:name` unquoted.
- no local with this name → define it here or above; logins/teams don't take `@`.
- not YAML → look for unclosed quotes/brackets or tabs.

### Classifier problems
Open *Classifier results* in Claude's comment for run state. Budget hit → split PR or raise time/cost under max. Too much to read → smaller PR. Titles:
- *A classifier definition is not valid* / policy broken because of it → fix in this PR.
- *A classifier's definition cannot be used* → fix on default branch.
- *Cannot evaluate: classifier outside advisory* → move it under advisory in subdirectory policies.
- *…reached its run limit* → push a diff change, or `@claude approvals rerun` (may drop all classifier results, even passing ones).

> **Source quality flag:** a few link targets are missing in the fetched text (e.g. "as  describes", "comment  on each open pull request"), so referenced commands/pages are inferred.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Missing check | No Claude Approvals check on PR | Scoreboard never turned on |
| 2 | Draft PR | Not ready for review; skipped | Homework still in your bag |
| 3 | Policy location | Root `.claude/approvals.yml`, default branch | Rulebook on the right shelf |
| 4 | `version: 1` | Required schema version | Rulebook edition number |
| 5 | Trigger push | Pushing a commit to wake Approvals | Poking it to start |
| 6 | Observe + other branch | No check expected | Practice only counts on the main field |
| 7 | Uncovered files | No rule covers changes | Rulebook doesn't mention it |
| 8 | "did not run on this change" | Comment when Approvals skipped | "I sat this one out" |
| 9 | Boundary-crossing move | Rename across covered/uncovered paths | Moving a toy between rooms with different rules |
| 10 | Multiple Claude orgs | GitHub account linked to more than one | Two families claiming one kid |
| 11 | Connect button | Claude Ship option to pick the org | Choosing which family |
| 12 | Availability | Whether the org qualifies | Are you old enough to ride? |
| 13 | Git providers | Settings for GitHub App linkage | The plug socket |
| 14 | Approve row | Org-wide on/off status | Master switch |
| 15 | IP allow list | GitHub restricting request sources | Guest list at the gate |
| 16 | Anthropic outbound addresses | IPs to allow | Claude's ID badges |
| 17 | findings list | Who may resolve findings | Who can cross off issues |
| 18 | Merge box rule | GitHub's blocking rule | GitHub's own lock |
| 19 | Refused policy file | Policy Approvals can't use | Rulebook with a typo nobody can read |
| 20 | Policy files in this change | Summary section with refusals | Teacher's red-pen notes |
| 21 | Bypass merge | Merging past a required failing check | Principal's pass |
| 22 | Refusal message | Error text explaining a refusal | The exact spelling mistake |
| 23 | No NOT | Conditions lack negation | Say "is not" with != |
| 24 | Classifier results | Run states in Claude's comment | Judge's status board |
| 25 | Run limit | Cap on classifier reruns | Too many retries |
| 26 | Classifier outside advisory | Subdirectory needs advisory-only | Judge in wrong seat |

## Frameworks and mental models

**1. No-check decision tree**
```
Draft? → mark ready
Policy at root, default branch, version 1? → fix
Any event since merge? → push
Observe + non-default branch? → expected
Nothing covered? → expected
Claude comment? → follow it
Still nothing → Owner checks org/app/switch → IP allow list
```

**2. Which policy copy to fix**

| Title | Fix where |
|---|---|
| This change breaks a policy file | This PR |
| Default branch policy file … | New PR to default branch |
| A policy file cannot be used | New PR (directory file) |
| Summary names org policy | Config repo |

**3. Refusal message → fix**

| Message | Fix |
|---|---|
| no key of this name | Spelling / level |
| names no fact | Check fact / classifier def |
| no NOT | Opposite operator |
| login in single quotes | Quote login; `bot:` unquoted |
| no local | Define it; drop `@` on logins |
| not YAML | Close quotes, no tabs |

**4. Classifier failures**

| Symptom | Action |
|---|---|
| Budget reached | Split PR / raise limit |
| Too much input | Smaller PR |
| Run limit | Push diff change or rerun |
| Outside advisory | Move to advisory |

**5. Passed but blocked**
```
Approvals ✔ + GitHub ✘ → read merge box → usually a GitHub review requirement → get non-author GitHub review
```

## Short quotes
1. "one refusal makes the whole policy file unusable." — *Policy file refusal messages*
2. "GitHub refuses Approvals' requests from an address that isn't on an organization's IP allow list" — *Check for a GitHub IP allow list*
3. "Indent with spaces" — *Policy file refusal messages*

## Q&A
1. **First thing to check when no check appears?** Whether the PR is a draft.
2. **What policy version is required?** `version: 1`.
3. **Why might no check appear after merging the policy?** Nothing has happened since; push a commit.
4. **Is a missing check expected for non-default branches in observe mode?** Yes, unless policy/classifier files change.
5. **How do you handle a file move that stops Approvals?** Split into an add PR and a remove PR.
6. **What fixes the "more than one Claude organization" comment?** The correct org's Owner clicks Connect in Claude Ship, then push.
7. **Three things an Owner should check?** Eligibility, GitHub App access/linking, the Approvals on/off switches.
8. **How does an IP allow list break Approvals?** GitHub rejects its requests, so nothing posts.
9. **Why might resolving a thread not help?** You're not on the policy's findings list.
10. **Check passes but GitHub blocks — why?** GitHub's branch rules require a review the policy doesn't.
11. **How do you fix a broken default-branch policy when the check is required?** New PR; someone with bypass rights merges it.
12. **What to do after merging a fix?** Wait ~5 minutes and rerun on stale PRs.
13. **How do you express negation in a condition?** Use the opposite operator.
14. **How do you write a bot in a condition?** `bot:dependabot`, no quotes.
15. **What does "Cannot evaluate: classifier outside advisory" mean?** A subdirectory policy reads a classifier that must be advisory-only.
16. **Side effect of rerunning at a run limit?** It may drop all classifier results, passing ones too.

## Flashcards

| Front | Back |
|---|---|
| Draft PR | No check — mark ready |
| Policy root path | `.claude/approvals.yml` |
| Wake Approvals | Push a commit |
| Multi-org fix location | Organization settings > Claude Ship → Connect |
| App linkage check | Organization settings > Git providers |
| IP fix | Allow all Anthropic outbound addresses |
| Resolve not counting | Not on findings list |
| PR's own policy broken | This change breaks a policy file |
| Root default policy broken | Default branch policy file cannot be used |
| Directory policy broken | A policy file cannot be used |
| Org policy broken | Fix in config repo |
| Wait after fix | ~5 minutes |
| Unknown key | Check spelling and level |
| No NOT | Use opposite operator |
| Login in condition | Single quotes |
| Local missing | Define it; no `@` on logins |
| Not YAML | Unclosed quote/bracket or tab |
| Budget reached | Split PR or raise limit |
| Run limit | Push diff change or rerun |
| Outside advisory | Move classifier to advisory |
