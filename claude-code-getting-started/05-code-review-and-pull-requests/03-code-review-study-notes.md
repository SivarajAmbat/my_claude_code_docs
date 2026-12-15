# Code Review — Study Notes

> **Source:** [Code Review – Claude Code Docs](https://code.claude.com/docs/en/code-review)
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
Code Review is a managed service for Team and Enterprise plans. Claude reviews GitHub pull requests with several agents in parallel, looking for logic errors, security holes and broken edge cases. A verification pass filters out false positives before anything is posted. Results land as inline comments ranked by severity, a summary, and a check run. A review on its own neither approves nor blocks a PR, though a Claude Approvals policy file can use its result. The page warns that an empty review doesn't prove the code is bug-free or secure.

### Availability
- Plans: Team and Enterprise only.
- Hosts: GitHub, including GitHub Enterprise Server and GitHub Enterprise Cloud with data residency (enter the `ghe.com` hostname).
- Not available with Zero Data Retention, the HIPAA configuration, or customer-managed encryption keys (CMEK). Not covered by the BAA.
- Bedrock / Google Cloud Agent Platform / Microsoft Foundry users still need a Claude org on an eligible plan.

### Set up and use (page map)
Separate pages cover setup, customization (REVIEW.md / CLAUDE.md), reading and requesting reviews on a PR, troubleshooting and costs.

### How reviews work
Focus by default is correctness, meaning bugs that would break production. Four stages run on Anthropic infrastructure: **Find → Verify → Rank → Post**. Each review leaves findings (inline + summary), a check run called **Claude Code Review**, or a note when nothing was found. You can't pick the model. Thoroughness is set with the review level instead. Anyone with write access can comment `@claude review`.

### Review levels
Quick (cheapest, fastest), Standard (default, balanced), Deep (slowest, most thorough, most expensive). An Owner sets an org default and can override it per repository.

### What a review can access
Runs in a managed Anthropic environment, not self-hosted. Repo access is read-only and it never pushes commits. It posts comments and the check run, resolves its own old threads, and may react with 👀. It doesn't build or execute code. It only reads the diff and the code around it. The GitHub App itself has broader permissions that other Claude features share.

### Who controls a review
Automatic triggers come from opening or pushing to a PR. Drafts and forks are skipped, and some pushes reuse the earlier result. Comment commands need write access. REVIEW.md is read from the base or default branch, never from the PR's own changes.

### Compare ways to get a review
Code Review (managed), `/code-review` (local session, any plan), Ultrareview (cloud sandbox, claude.ai sign-in), Claude in your own CI (GitHub Actions / GitLab CI/CD with an API key or cloud credentials), or a custom reviewer subagent or skill.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Code Review | Managed service where Claude reviews GitHub PRs | A teacher checking every homework page |
| 2 | Multi-agent find | Several agents scan the diff and context in parallel | Many kids hunting for the lost ball at once |
| 3 | Verification step | Checks candidate findings against code to drop false positives | Double-checking before shouting "found it!" |
| 4 | Ranking | Dedupes and orders findings by severity | Putting the worst boo-boos first |
| 5 | Inline comment | Finding attached to the affected line | A sticky note right on the mistake |
| 6 | Check run | GitHub check named Claude Code Review listing findings | The report card |
| 7 | Not a gate | Review alone doesn't approve or block a PR | The teacher comments, but doesn't stop you handing it in |
| 8 | Claude Approvals policy | Policy file that can use review results for approvals | A rule saying "the teacher's note counts" |
| 9 | Team / Enterprise | Plans that include Code Review | The club members who get the service |
| 10 | GitHub Enterprise Server | Self-hosted GitHub, supported | Your own private playground, still allowed |
| 11 | Data residency (`ghe.com`) | GHE Cloud variant; Owner enters the hostname | Telling Claude your house address |
| 12 | Zero Data Retention | Org setting that rules Code Review out | "Don't keep anything" means no review service |
| 13 | HIPAA config / BAA | Health compliance setup; not supported or covered | Hospital rules this tool doesn't meet |
| 14 | CMEK | Customer-managed encryption keys; not yet supported | Your own lock that Claude can't use yet |
| 15 | Cloud-provider users | Still need an eligible Claude org | Even if you shop elsewhere, you need a membership card |
| 16 | Correctness focus | Default target: bugs that break production | Looking for broken stairs, not ugly paint |
| 17 | Four stages | Find, Verify, Rank, Post | Look, check, sort, tell |
| 18 | Anthropic infrastructure | Where managed reviews run | Claude's own workshop |
| 19 | No model choice | Admin can't choose the model | You pick how hard to check, not who checks |
| 20 | Review level | Quick / Standard / Deep thoroughness | Quick glance, normal look, magnifying glass |
| 21 | Standard (default) | Balanced depth, speed and cost | The middle porridge |
| 22 | Per-repo override | Owner sets a different level for one repo | Extra-careful checks for the important room |
| 23 | Read-only access | A review can't push commits | Can look, can't touch |
| 24 | No build / run | Analysis by reading code only | Reading the recipe without cooking |
| 25 | 👀 reaction | Acknowledges a comment command | A nod saying "I saw you" |
| 26 | Drafts & forks skipped | No automatic review on these | Unfinished or visitor work isn't graded automatically |
| 27 | `@claude review` | Comment command to request a review (write access) | Raising your hand to ask for a check |
| 28 | REVIEW.md source branch | Read from base/default branch, not the PR | Rules come from the teacher's book, not your notes |
| 29 | `/code-review` | Local review command in a session, any plan | Checking your own work at home |
| 30 | Ultrareview | Review started from Claude Code, run in a cloud sandbox | Sending work to a special lab |
| 31 | Own CI (Actions / GitLab) | Claude in your pipeline with your credentials | Your own robot on your own conveyor belt |
| 32 | Custom reviewer subagent/skill | Reviewer you write yourself | Building your own homework checker |

## Frameworks and mental models

**1. Review pipeline**
```
PR event / @claude review
   └─> FIND (parallel agents) ─> VERIFY (filter false positives)
         ─> RANK (dedupe + severity) ─> POST (inline + summary + check run)
```

**2. Review level trade-off**

| Level | Depth | Speed | Cost |
|---|---|---|---|
| Quick | Low | Fastest | Lowest |
| Standard (default) | Medium | Medium | Medium |
| Deep | High | Slowest | Highest |

**3. Eligibility checklist**
```
Team/Enterprise? ─no─> use /code-review or own CI
   │yes
GitHub (incl. GHES / ghe.com)? ─no─> not supported
   │yes
ZDR, HIPAA or CMEK on? ─yes─> not available
   │no
Owner turns it on ✔
```

**4. Access boundaries**

| Can | Can't |
|---|---|
| Read repo, diff, context | Push commits |
| Post comments and check run | Build or run code |
| Resolve its own threads, react 👀 | Run self-hosted |

**5. Which review option?**

| Need | Option |
|---|---|
| Automatic, managed on PRs | Code Review |
| Any plan, on my branch | `/code-review` |
| Heavy cloud review from CLI | Ultrareview |
| Full pipeline control, GitLab | Own CI |
| Bespoke checks | Custom subagent/skill |

## Short quotes
1. "A review with no findings doesn't mean your code is error-free or secure." — *intro*
2. "By default, Code Review focuses on correctness: bugs that would break production." — *How reviews work*
3. "inside a review, access to your repository is read-only, and a review doesn't push commits." — *What a review can access*
4. "REVIEW.md from the base or default branch and never from the pull request's own changes." — *Who controls a review*

## Q&A
1. **Which plans get Code Review?** Team and Enterprise.
2. **Which code hosts?** GitHub, including Enterprise Server and Enterprise Cloud with data residency.
3. **Name three configurations that block it.** Zero Data Retention, the HIPAA configuration and CMEK.
4. **Does a review approve or block a PR?** Not on its own. A Claude Approvals policy can make it count.
5. **What are the four stages?** Find, Verify, Rank, Post.
6. **What is the verify stage for?** Removing false positives by checking candidates against the code.
7. **What does a review leave on the PR?** Inline findings with a summary, a Claude Code Review check run, or a no-issues note.
8. **Can you choose the model?** No. You change the review level instead.
9. **What is the default review level?** Standard.
10. **Does a review run your tests?** No. It reads the diff and the surrounding code without building or running anything.
11. **Can a review push commits?** No, its repo access is read-only.
12. **Which PRs are skipped automatically?** Drafts and PRs from forks.
13. **Who can trigger a review by comment?** Someone with write access to the repo.
14. **Where does REVIEW.md come from?** The base or default branch, never the PR's own changes.
15. **No Team plan. How do I get a review?** Run `/code-review` locally, or run Claude in your own CI.
16. **Bedrock user: do I still need a Claude org?** Yes, on an eligible plan.

## Flashcards

| Front | Back |
|---|---|
| Plans for Code Review | Team, Enterprise |
| Check run name | Claude Code Review |
| Four stages | Find → Verify → Rank → Post |
| Default focus | Correctness bugs that break production |
| Review levels | Quick, Standard (default), Deep |
| Who sets levels | Owner (org default + per-repo override) |
| Model choice? | None; adjust the level |
| Where it runs | Anthropic managed infrastructure |
| Repo access | Read-only, no pushes |
| Executes code? | No |
| Skipped automatically | Drafts, forks |
| Comment trigger | `@claude review` |
| Comment permission | Write access |
| REVIEW.md source | Base or default branch |
| Blocked by | ZDR, HIPAA config, CMEK |
| BAA coverage | Not covered |
| Data residency host | `ghe.com` hostname |
| Local alternative | `/code-review` (any plan) |
| Cloud sandbox option | Ultrareview |
| CI option | GitHub Actions / GitLab CI/CD |
