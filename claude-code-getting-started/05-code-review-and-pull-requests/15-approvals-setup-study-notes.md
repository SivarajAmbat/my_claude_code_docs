# Set up Claude Approvals — Study Notes

> **Source:** [Set up Claude Approvals – Claude Code Docs](https://code.claude.com/docs/en/approvals-setup)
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

### What Approvals is and how it turns on
Claude Approvals is a GitHub pull request check that tells you who still needs to approve. You turn it on for a repo by merging a policy file, `.claude/approvals.yml`, into the default branch at the repo root.

### Prerequisites
- A qualifying Claude organization with usage credits (policy-triggered model runs are billed).
- The Claude GitHub App installed on the repo and linked to the Claude org.
- Permission to merge into the default branch.
- Repo admin rights on GitHub to make the check required (private repos need a paid GitHub plan).
- At least two people with write access, because both starter policies ask for two people on changes under `.claude/`.

### Plan your first policy
Pick between two starter policies, both beginning in `mode: observe`:
- **Claude approves when Code Review passes** — a general rule asks for 2 seats, but an override drops it to 1 seat and lets Claude approve when `claude/code_review = pass`. A second rule keeps 2 seats for `**/.claude/**` with `nested: inherit`. This can start a billed review on every push, even while observing.
- **Two people on every change** — 2 seats everywhere, Claude only comments, and `claude/code_review` is listed under `advisory` so reviews still run but decide nothing.
- You can also ask Claude Code to write the policy with `/claude-approvals` (needs Claude Code v2.1.331+ and feature-flag fetching).

### Turn on in observe mode
1. Add the policy file in its own PR from a branch in the repo.
2. Merge once Claude says the file is valid (an invalid file produces a failed check titled *This change breaks a policy file*).
3. Open another non-draft PR into the default branch; the check title begins with *(observe mode)*.

### Enforce the policy
- First decide which files always need a human, which branches the check gates, and leave GitHub's required approval count alone until the end.
- `mode` is `observe` or `enforce`; enforce is the default if the line is missing.
- Steps: delete `mode: observe` → about five minutes after merge, comment `@claude approvals rerun` on open PRs still showing observe titles (forks: review first and add the full commit SHA) → require the *Claude Approvals* status check on each gated branch, sourced from the Claude app → confirm by opening a PR touching `.claude/` and seeing *Waiting on human review from any person (1/2)*.
- Keep open PRs out of the merge queue until they are rerun, because their old neutral check still counts as passing.
- Set the check's source to the Claude app (app ID `1236702` via `integration_id` in rulesets or `app_id` in branch protection), otherwise any app could post a check with the same name.

### Control spending
- Observe mode is still billed. An Owner can block policy files org-wide.
- Stop billed runs by removing classifiers (this can change who must approve and usually stops automatic Code Reviews) or by deleting policy files / turning Approvals off.
- Code Review runs can start at PR open and each push when `claude/code_review` appears in a condition or `advisory`. `claude/diff` and custom classifiers bill per run; custom classifiers can have a per-run budget.
- Spend limits (Owner role): the org usage-credit limit, Code Review's limit (Services → Claude Code Review → Edit spend limit) and a classifier-run limit (Services → Approvals row). The Code Review row may initially show a dash (a monthly limit is auto-set at the first billed review) or no limit if Code Review predates the policy. Reseller-billed orgs ask the reseller. Hitting Code Review's limit can stop checks that need a review from passing.

### Turn off Approvals
Order matters: (1) turn on GitHub's "dismiss stale approvals" setting, (2) remove the check from required checks, (3) turn Approvals off at the right scope, (4) dismiss Claude's approving reviews on open PRs. Only suspend/uninstall the app or unlink the org after this.
- One repo (no Owner needed): delete all policy files from the default branch; if an org policy exists, add `"!org:<repository>/**"` to its rules.
- A GitHub org: Owner → Organization settings > Claude Ship → Edit → turn off Claude Approvals.
- Whole Claude org: Owner → Claude Ship → **Block globally** in the Approve row (undo with **Allow policy files**). It stays off even if a policy file merges later.
- Turning off Code Review too? Turn off Approvals first, since a policy can start billed reviews even where Code Review is off.
- To keep it on but non-blocking: unrequire on non-default branches, set `mode: observe` everywhere and exclude the repo from an org policy. Classifiers still run and bill.

> **Source quality flag:** the fetched page has several blank gaps where linked text was dropped (e.g. "Approvals can start", "usually needs one person ."). Some details here are inferred from context.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Approvals | A PR check that reports who still must approve | A sign saying who still has to say "OK" |
| 2 | Policy file | `.claude/approvals.yml` on the default branch, repo root | The rulebook for approvals |
| 3 | Default branch | The branch Approvals reads policy from | The "official" copy of the rulebook |
| 4 | Claude GitHub App | App that must be installed and linked to the Claude org | The key that lets Claude into the house |
| 5 | Usage credits | Prepaid org credits billed for model runs | Tokens for the arcade |
| 6 | Observe mode | Check shows what would happen but doesn't block or approve | Practice game, scores don't count |
| 7 | Enforce mode | Check can block merges; Claude may approve; default | The real game |
| 8 | Starter policy | One of two ready-made policies to copy | A recipe to start from |
| 9 | Seats | Number of approvers a rule needs | Chairs that must be filled |
| 10 | Override | Alternative verdict when a condition is true | "Unless..." rule |
| 11 | `claude/code_review` | Classifier exposing Code Review pass/fail | Teacher's grade on homework |
| 12 | `advisory` | Classifiers that run but don't decide | Opinion that doesn't vote |
| 13 | `nested: inherit` | Keeps a rule active under sub-policies | Family rule that applies in every room |
| 14 | `/claude-approvals` | Claude Code command that drafts policies | Asking Claude to write the rulebook |
| 15 | "This change breaks a policy file" | Failed check for an invalid policy file | Red X on a broken rulebook |
| 16 | `@claude approvals rerun` | Comment that re-evaluates the PR | "Check again, please" |
| 17 | Required status check | GitHub setting that blocks merge until the check passes | The gate that stays shut |
| 18 | Check source / app ID 1236702 | Restricting which app may report the check | Only the real teacher signs the note |
| 19 | Merge queue risk | Unrerun PRs keep a passing neutral check | Old hall pass still works |
| 20 | Spend limit | Cap on Code Review or classifier spending | Allowance limit |
| 21 | Claude Ship settings | Org settings page for Approvals on/off | Control panel |
| 22 | Block globally | Owner switch disabling policy files org-wide | Master off switch |
| 23 | Stale approval dismissal | GitHub setting dropping approvals after pushes | Old "OK"s expire when the work changes |
| 24 | Org policy exclusion | `"!org:<repository>/**"` in org rules | "Not this house" note |
| 25 | Reseller billing | Spend limits handled by the reseller | Ask the shop, not the factory |

## Frameworks and mental models

**1. Choose a starter policy**

| You want | Starter |
|---|---|
| Claude can approve after a clean review | Override on `claude/code_review = pass` |
| Always two humans, Claude comments | 2 seats + `advisory: [claude/code_review]` |

**2. Rollout pipeline**
```
Policy PR (observe) → merge when valid → test PR shows "(observe mode)"
   → compare with human decisions → delete mode line → rerun open PRs
   → require check (source = Claude app) → confirm block on .claude/ change
```

**3. Observe vs enforce**

| | Observe | Enforce |
|---|---|---|
| Blocks merge | No (neutral = pass) | Yes, if required |
| Claude approves | No | Where policy allows |
| Billed | Yes | Yes |

**4. Spend levers**

| Lever | Effect |
|---|---|
| Remove classifiers | Stops runs; may change approvers |
| Spend limits | Caps cost; can stall checks |
| Turn off | Stops all policy runs |

**5. Shutdown order**
```
Dismiss-stale ON → unrequire check → turn off (scope) → dismiss Claude reviews → (then) touch the app
```

**6. Turn-off scope**

| Scope | Who | How |
|---|---|---|
| Repo | Anyone who can merge | Delete policy files (+ org exclusion) |
| GitHub org | Owner | Claude Ship → Edit |
| Claude org | Owner | Block globally |

## Short quotes
1. "observe mode is billed." — *Let Claude approve when Code Review passes*
2. "a policy file with no mode line is enforced" — *Switch from observe mode to enforcement*
3. "If you allow any source, GitHub accepts a check named Claude Approvals from elsewhere." — *Set the source*
4. "it stays off when a policy file merges later." — *Ways to turn off Approvals*

## Q&A
1. **Where must the policy file live?** `.claude/approvals.yml` in the repo root on the default branch.
2. **Why two people with write access before enforcing?** Both starters require two people for changes under `.claude/`.
3. **What does observe mode do?** Shows the would-be decision, Claude doesn't approve, and the check usually counts as passing.
4. **Default mode if omitted?** Enforce.
5. **How do you know the policy file is valid?** Claude comments that it found the file valid; otherwise a failed check appears.
6. **What title shows during observe?** One starting with *(observe mode)*.
7. **Why rerun open PRs after enforcing?** Their old neutral checks still count as passing and could merge or enter the queue.
8. **How do you rerun on a fork PR?** Review the change, then comment the rerun command with the latest commit's full SHA.
9. **Why set the check source?** So only the Claude app can satisfy the required check.
10. **When should GitHub's required approval count change?** Only after the final enforcement step.
11. **Does observe mode cost money?** Yes.
12. **Which spend limits exist?** Org usage credits, Code Review, and classifier runs.
13. **What happens at Code Review's limit?** Checks needing a review may stop passing.
14. **Why not uninstall the app first when turning off?** A required check could block merges and Claude's approvals could keep counting.
15. **How do you turn off for a single repo without an Owner?** Delete all policy files from the default branch (and exclude it in any org policy).
16. **Why turn off Approvals before Code Review?** A policy can start billed reviews even where Code Review is off.

## Flashcards

| Front | Back |
|---|---|
| Policy file path | `.claude/approvals.yml` |
| Branch Approvals reads | Default branch |
| Default `mode` | `enforce` |
| Observe check result | Neutral (counts as passing) |
| Command to draft policy | `/claude-approvals` |
| Min Claude Code version for it | v2.1.331 |
| Rerun comment | `@claude approvals rerun` |
| Claude app ID | `1236702` |
| Ruleset key for source | `integration_id` |
| Branch protection key for source | `app_id` |
| Confirm-block title | Waiting on human review from any person (1/2) |
| Invalid policy title | This change breaks a policy file |
| Is observe billed? | Yes |
| Org-wide off switch | Block globally (Claude Ship) |
| Re-enable switch | Allow policy files |
| Repo exclusion pattern | `"!org:<repository>/**"` |
| First shutdown step | Turn on dismiss stale approvals |
| Last shutdown step | Dismiss Claude's reviews |
| Private repo requirement | Paid GitHub plan |
| Wait before rerunning after merge | About five minutes |
