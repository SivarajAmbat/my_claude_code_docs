# Claude Approvals — Study Notes

> **Source:** [Claude Approvals – Claude Code Docs](https://code.claude.com/docs/en/approvals)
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
A GitHub pull request check that reports who still has to approve, driven by a policy file in the repo. The policy sets how many people must approve changes to given paths and where Claude itself may approve — more reviewers for risky code, fewer for routine. (Not to be confused with Claude Code permission prompts.)

### On a pull request
A check named **Claude Approvals** shows what's outstanding (e.g. waiting on human review, 1/2). A title starting "(observe mode)" means the policy wasn't enforced. Claude comments its reasons and, if allowed, posts an approving review — from `claude[bot]`, or from `claude-approvals[bot]` on PRs `claude[bot]` opened (requires the Claude Approvals GitHub App).

### Policy file
`.claude/approvals.yml` with `version`, `mode` (e.g. `observe`), and `rules`, each with `purpose`, `paths`, `verdict` (`claude: comments|approves`, `seats: N`), and `advisory` (e.g. `claude/code_review`). Rules can have conditions on PR facts (lines changed, author, target branch) and classifier answers (e.g. risk). Conditions can't read CI — keep CI as its own required check.

### Availability and control
Public beta on eligible plans as part of Claude Ship; github.com including Enterprise Cloud. Unavailable with ZDR, HIPAA, CMEK; can't start with FERPA or Access Transparency. Anyone able to merge a policy to the default branch can turn it on; an Owner can turn it off org-wide, overriding later merges.

### Merges without human review — pitfalls
Optional check (make it required and enforced); `seats: 1` (author alone) or `seats: 0` (no human); GitHub counting Claude's approval (add an unconditional `claude: comments` root rule for all paths with `nested: inherit`; a parent can bypass with `nested: bypass`); `claude: approves` without requiring Code Review to pass first.

### Code Review interplay & billing
Automatic Code Review stops on PRs whose changed files all sit under policy directories, unless a rule names `claude/code_review` (e.g. under `advisory`). Applies in observe mode too. Code Reviews and classifier runs are billed by tokens to usage credits — including in observe mode.

### Setup
Start in observe mode to see decisions before enforcing.

> ⚠️ Source note: the example comment says `seats: 2` can include the author, while elsewhere excluding authors needs a separate rule — so "two people" may mean author + one reviewer. Also, Claude Ship's US-dollar/plan names were missing from the capture.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Approvals | PR check reporting needed approvals | A sign-off checklist |
| 2 | Policy file | `.claude/approvals.yml` | The rulebook |
| 3 | Claude Approvals check | GitHub check with status title | The scoreboard |
| 4 | Observe mode | Shows decisions, doesn't enforce | Practice game, no points |
| 5 | Enforced policy | Decisions actually block | The real game |
| 6 | `claude[bot]` review | Claude's approving review | Helper's signature |
| 7 | `claude-approvals[bot]` | Approver on PRs Claude opened | A second helper so you don't grade yourself |
| 8 | `version` | Policy schema version | Rulebook edition |
| 9 | `mode` | observe or enforce | Practice or real |
| 10 | `rules` | List of rules | Pages of the rulebook |
| 11 | `purpose` | Why the rule exists | The reason on the sign |
| 12 | `paths` | Glob of files matched | Which rooms the rule covers |
| 13 | `verdict` | Outcome: Claude role + seats | The decision |
| 14 | `seats` | Number of human approvals | How many grown-ups must say yes |
| 15 | `claude: comments` | Claude doesn't approve | Helper can talk, not sign |
| 16 | `claude: approves` | Claude may approve | Helper can sign |
| 17 | `advisory` | Keep classifiers like Code Review running | Ask the teacher anyway |
| 18 | Condition | Rule trigger on facts/classifiers | "Only if…" clause |
| 19 | Classifier | Model judgment e.g. risk | A guess-o-meter |
| 20 | No CI in conditions | Keep CI separate | Scoreboard can't see the race |
| 21 | Required check | GitHub setting to block merges | Gate locked until green |
| 22 | `seats: 0` | No human needed | Nobody has to check |
| 23 | Author exclusion rule | Require non-authors | You can't grade your own test |
| 24 | `nested: inherit` | Child policies keep the rule | Rule passes down to kids |
| 25 | `nested: bypass` | Parent lets a rule be skipped | A permission slip |
| 26 | Code Review suppression | Auto reviews stop under policies | Teacher stops checking unless asked |
| 27 | `claude/code_review` | Code Review classifier name | Teacher's name tag |
| 28 | Org-wide off | Owner disables Approvals | Principal cancels the program |
| 29 | Compliance limits | ZDR/HIPAA/CMEK; FERPA/Access Transparency | Rooms closed to the program |
| 30 | Billing | Tokens for reviews/classifiers, observe included | Practice games still cost |

## Frameworks and mental models

**1. Evaluation pipeline**
```
Read policy → find matching rules → count approvals → check title + comment (+ maybe Claude approval)
```

**2. Risk-tiered seats**

| Area | Seats | Claude |
|---|---|---|
| Billing code | 2 | comments |
| Normal code | 1 | comments |
| Test fixtures (Code Review passes) | 1 or Claude | approves |

**3. Human-review leak checklist**

| Leak | Fix |
|---|---|
| Check optional | Make required + enforce |
| `seats: 0/1` | Raise / exclude authors |
| GitHub counts Claude's approval | Root `claude: comments` + `nested: inherit` |
| `claude: approves` unguarded | Require Code Review pass |

**4. Rollout** — observe mode → review decisions → enforce → make check required.

**5. Code Review rule** — under a policy dir? Name `claude/code_review` (e.g. `advisory`) or lose auto reviews.

**6. Two "approval" worlds** — Claude Approvals (PR merges) vs Configure permissions (session tool prompts).

## Short quotes
1. "A condition can't read CI results, so keep CI as its own required check in GitHub." — *Example policy*
2. "With seats: 0, a pull request can merge without any human review" — *Merges without human review*
3. "Reviews and classifier runs are billed in observe mode." — *Set up Claude Approvals*

## Q&A
1. **What is Claude Approvals?** A PR check reporting outstanding approvals per a repo policy.
2. **Where is the policy?** `.claude/approvals.yml`.
3. **What does "(observe mode)" in the title mean?** The policy wasn't enforced.
4. **Who posts Claude's approval on a PR Claude opened?** `claude-approvals[bot]`.
5. **What does `seats` set?** How many people must approve (author may count).
6. **`claude: comments` vs `approves`?** Comments only vs allowed to approve.
7. **What can conditions read?** PR facts and classifier answers — not CI.
8. **Which plans/hosts?** Public beta, Claude Ship; github.com incl. Enterprise Cloud.
9. **What blocks availability?** ZDR, HIPAA, CMEK; FERPA/Access Transparency can't start it.
10. **Who can turn it on?** Anyone who can merge a policy to the default branch.
11. **How does an Owner stop it?** Turn it off org-wide; stays off despite merges.
12. **How to make the check block merges?** Make it required and enforce the policy.
13. **How to stop GitHub counting Claude's approval?** Unconditional root `claude: comments` rule for all paths with `nested: inherit`.
14. **Why might Code Review stop running?** Changed files under policy dirs without a rule naming `claude/code_review`.
15. **Is observe mode free?** No; reviews and classifier runs are billed.

## Flashcards

| Front | Back |
|---|---|
| Policy path | `.claude/approvals.yml` |
| Check name | Claude Approvals |
| Safe start mode | `mode: observe` |
| Match all files | `paths: ["**"]` |
| No Claude approvals | `claude: comments` |
| Allow Claude approval | `claude: approves` |
| Keep Code Review | `advisory: [claude/code_review]` |
| Zero human review | `seats: 0` |
| Author alone suffices | `seats: 1` |
| Inherit rule to children | `nested: inherit` |
| Parent skips rule | `nested: bypass` |
| Conditions can't read | CI results |
| Approver on Claude's PRs | `claude-approvals[bot]` |
| Org-wide disable | Owner |
| Not available with | ZDR, HIPAA, CMEK |
| Observe mode billed? | Yes |
