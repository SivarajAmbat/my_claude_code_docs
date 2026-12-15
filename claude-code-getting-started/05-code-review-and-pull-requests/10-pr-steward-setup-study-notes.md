# Set up PR Steward — Study Notes

> **Source:** [Set up PR Steward – Claude Code Docs](https://code.claude.com/docs/en/pr-steward-setup)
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

### Purpose
Enable PR Steward for the Claude organization, then per repository: require reviews, add repos, set spend limits, and choose start mode and authors.

### Prerequisites
- **Claude side:** Owner role, usage credits, and the GitHub connector on (Organization settings > Connectors).
- **GitHub side:** GitHub org Owner (install the Claude GitHub App and link it), repo Admin (branch rules; private repos need a paid GitHub plan), and push access for the connected account.

### Require reviews first
Create a ruleset on the default branch requiring a PR with ≥1 approval; dismiss stale approvals on new pushes (or require approval of the latest push); keep the Claude GitHub App (or the self-hosted runner's git identity) off the bypass list; protect other branches and block force pushes where history matters. A Claude Approvals policy or a self-hosted session's approval can count as that one approval.

### Turn on and add repos (Claude Ship page)
- First repo: a dialog asks what Claude does; **Code review** is preselected. Choosing Steward there enables it before a spend limit exists. Adding a repo can start billed reviews.
- Steps: add repo (click **Not now** if asked) → set **Runs for** (All eligible authors / Listed users only; GHES needs instance usernames, possibly both) → flip the **Steward** switch → set the monthly limit at Organization settings > Usage → Edit the repo, set Steward to **Manual (@claude steward)** and a **Steward spend cap** in USD → test by commenting `@claude steward`.

### Roll out
Once fixes look like what reviewers would do, set repos to **On**. Up to 256 repositories.

### Start modes
Manual, On, On (including drafts), Off. In Manual repos, a developer's own "act on its own" setting can still auto-start Steward for their PRs.

### Authors and spend
- **Excluded users** skips authors.
- Monthly limit or org credit limit hit → pause, resumes on next push/comment. Spend cap hit → stops on that PR (can overshoot); restart gives a fresh cap; sessions longer than ~a week may start a new session with a new cap.
- No credits → "Steward cannot start on pull requests".

### Build environment
Pick a default environment under **Where it runs**, or override per repo. Without one, it may use the org default; with no org default, an Anthropic-hosted env with no setup script or variables.
- **Self-hosted:** runners need Claude Code v2.1.317+; may push with runner git credentials; GitHub credentials readable in the session can produce approvals Anthropic can't refuse; CLAUDE.md/rules from the runner checkout aren't loaded. Remove `CLAUDE_CODE_AUTO_MODE_SERVER=0` once the proxy allows auto mode review.
- **Credentials:** use a Claude Tag bundle (Anthropic-hosted only), scoped tightly; one switch covers every credential in the bundle. Missing switch → 403 "denied by policy…".

### Turn off
Org switch, repo set to Off, or author in Excluded users. Labelled PRs keep being worked for a while (up to ~a week for an author), so remove labels.

> ⚠️ Source note: the page says to remove labels *first*, then also says removing them *afterward* works — except when a GitHub org links to several Claude orgs. Slightly inconsistent ordering advice.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Owner role | Needed to configure Steward | The grown-up in charge |
| 2 | Usage credits | Pay for Steward's work | Pocket money for the helper |
| 3 | GitHub connector | Lets members link GitHub to Claude | A bridge between two playgrounds |
| 4 | Claude GitHub App | App installed by GitHub org Owner | The helper's ID card |
| 5 | Ruleset | GitHub branch rule set | Playground rules on a sign |
| 6 | Require an approval | ≥1 approval before merge | Someone must say "OK" |
| 7 | Dismiss stale approvals | New push needs new approval | Old OKs don't count after changes |
| 8 | Bypass list | Actors who skip rules | Kids allowed to skip the line — keep the helper off |
| 9 | Block force pushes | Keep history safe | No erasing the diary |
| 10 | Claude Ship page | Where repos and Steward settings live | The control room |
| 11 | Runs for | Whose PRs Steward serves | The guest list |
| 12 | Listed users only | Pilot with named users | A small trial group |
| 13 | Steward switch | Org-wide on/off | The main power button |
| 14 | Monthly limit | Org Usage page cap | Monthly allowance |
| 15 | Steward spend cap | Per-repo, per-PR USD cap | Cost limit per chore |
| 16 | Manual mode | Starts only on `@claude steward` or label | Helper comes when called |
| 17 | On mode | Auto-starts on eligible PRs | Helper always shows up |
| 18 | On (including drafts) | On plus drafts | Also helps with rough drafts |
| 19 | Off mode | Never starts | Helper stays home |
| 20 | 256 repos | Maximum repos for Steward | The biggest class size |
| 21 | Excluded users | Authors skipped | Kids who said "no thanks" |
| 22 | Pause vs stop | Credits → pause; cap → stop | Snack break vs going home |
| 23 | Where it runs | Default environment selection | Choosing the workshop |
| 24 | Self-hosted environment | Your runners; v2.1.317+ | Helper working in your garage |
| 25 | `CLAUDE_CODE_AUTO_MODE_SERVER` | Temporary var; remove when proxy allows | A temporary detour sign |
| 26 | Claude Tag bundle | Credential store for Steward | A locked key box |
| 27 | 403 denied by policy | Bundle not enabled for Steward | The door says "not for you" |
| 28 | Turn off lag | Labelled PRs continue a while | Helper finishes current chores |

## Frameworks and mental models

**1. Setup order**
```
Prereqs → Branch rules → Add repo → Runs for → Org switch → Monthly limit → Repo: Manual + cap → Test → Roll out (On)
```

**2. Start modes**

| Mode | Starts when |
|---|---|
| Manual | Comment/label by write-access user |
| On | Open/reopen/ready/first push |
| On (incl. drafts) | Same + drafts |
| Off | Never |

**3. Limits behavior**

| Limit hit | Result |
|---|---|
| Monthly / org credits | Pause, resume on next push/comment |
| Repo spend cap | Stop on that PR |
| No credits | Won't start |

**4. Environment fallback chain**
```
Repo override → Default env (Where it runs) → Org default cloud env → Anthropic-hosted bare env
```

**5. Turn-off scope** — Org switch / repo Off / Excluded users; then remove labels.

**6. Credential hygiene** — least privilege per credential; bundle switch is all-or-nothing.

## Short quotes
1. "Keep the Claude GitHub App off the ruleset's bypass list." — *Require reviews with branch rules*
2. "You can turn on PR Steward in up to 256 repositories." — *Roll out*
3. "Spend can pass the cap before it stops." — *Set PR Steward's spend limits*
4. "Limit each credential to the hosts and permissions that building and testing your code needs." — *Claude Tag bundle*

## Q&A
1. **Claude-side prerequisites?** Owner role, usage credits, GitHub connector on.
2. **GitHub-side prerequisites?** Org Owner to install the app, repo Admin for rules, push access.
3. **Why require new approval after pushes?** So Steward's pushes can't ride an old approval.
4. **What must stay off the bypass list?** The Claude GitHub App (or runner git identity).
5. **What's preselected in the first-repo dialog?** Code review.
6. **Recommended initial repo mode?** Manual (`@claude steward`).
7. **How do you test?** Comment `@claude steward` on a qualifying PR; look for the label and a "Claude PR Steward" comment.
8. **Max repos?** 256.
9. **What happens at the spend cap?** Stops on that PR; restart gets a full cap.
10. **What happens when credits run out mid-work?** Pauses; resumes at next push/comment.
11. **Minimum runner version for self-hosted?** Claude Code v2.1.317.
12. **Why are self-hosted approvals risky?** GitHub credentials in the session can approve and Anthropic can't block it.
13. **How to give Steward a private registry login?** Put it in a Claude Tag bundle and enable the PR Steward switch.
14. **What does the 403 "denied by policy" mean?** The host's bundle isn't enabled for Steward.
15. **After turning off, why remove labels?** Labelled PRs keep being worked for a while.

## Flashcards

| Front | Back |
|---|---|
| Connector location | Organization settings > Connectors |
| Branch rule #1 | Require PR with ≥1 approval |
| Stale approvals | Dismiss on new commits |
| Private repo rules need | Paid GitHub plan |
| Pilot setting | Runs for → Listed users only |
| GHES usernames | Use instance usernames (both if mixed) |
| Monthly limit location | Organization settings > Usage > Services |
| Per-repo cap unit | US dollars |
| Test command | `@claude steward` |
| Repo limit | 256 |
| Skip an author | Excluded users |
| Cap restart | Full cap again |
| Self-hosted min version | v2.1.317 |
| Credential store | Claude Tag bundle |
| No org default env | Anthropic-hosted, no setup script |
| Turn off for one repo | Edit → Steward Off |
