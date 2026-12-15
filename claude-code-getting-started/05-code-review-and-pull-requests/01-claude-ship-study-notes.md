# Claude Ship — Study Notes

> **Source:** [Claude Ship – Claude Code Docs](https://code.claude.com/docs/en/claude-ship)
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

### What Claude Ship is
Claude Ship is a bundle of three agents that help move GitHub pull requests toward merge:
- **Code Review** finds problems such as logic bugs, security holes and missed edge cases.
- **PR Steward** fixes things: failing checks, merge conflicts and review comments.
- **Claude Approvals** checks a PR against an approval policy you write.

Together they can take a PR through review, fixes and an approval decision. What actually merges is still decided by your settings and GitHub branch rules. Turn the agents on under Organization settings › Claude Ship. For a quick local version on your own PR, run `/ship` in Claude Code.

### Each agent's role
- **Code Review** reads the diff in the context of surrounding code. It posts inline comments ranked by severity.
- **PR Steward** handles failing CI, conflicts, and comments from people and bots (including Code Review), and pushes fix commits. It's designed *not* to approve or merge. Use branch protection to require the approvals you want.
- **Claude Approvals** is a check reporting who still needs to approve. Its policy file can set how many approvers each path needs and where Claude may post an approving review. It only blocks merges if you make it a *required* check, and normally not in observe mode.
- **Caution:** auto-merge or a merge queue combined with a policy that needs no human approval means a change can merge without anyone acting.
- The whole system is AI and can miss bugs or vulnerabilities.

### Setup order (one agent, one repo at a time)
1. Code Review.
2. PR Steward. Start the repo on **Manual (`@claude steward`)**. Steward has *no spend limit* until you set one.
3. Claude Approvals. Adding a policy file to the repo starts it. Begin in **observe mode** (reports only, but still billed).

### Existing Code Review users
Code Review settings moved to the Claude Ship page. Once `.claude/approvals.yml` is on the default branch, automatic reviews normally stop on a PR unless a matching rule names the `claude/code_review` classifier. This applies in both enforced and observe mode.

### Plans and billing
- Team and Enterprise plans only. Code Review is GA. Steward and Approvals are public beta.
- Not available with certain compliance or data-retention configurations, or with customer-managed encryption keys.
- Each agent is billed on tokens through usage credits, separate from plan usage. Approvals bills for its own runs and for Code Reviews its policy requests. Eligible Enterprise orgs may claim promotional credits.
- Turning off usage credits does **not** stop running agents from billing. You must turn the agents off.

### Turning it off (order matters)
Approvals → PR Steward → Code Review. Approvals goes first because a policy can trigger billed reviews even when Code Review is off. The `/ship` and `/steward` commands stay available afterward.

*Source notes:* the page title metadata is generic ("Claude Code Docs"). Several sentences are cut where links were stripped (e.g. which features or org configurations block availability, and how to keep automatic reviews). The page refers to a diagram that isn't in the text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Ship | Suite of PR agents: review, fix, approve | A team that gets homework ready to hand in |
| 2 | Code Review | Agent that finds bugs and posts inline comments | The checker with a red pen |
| 3 | Severity ranking | Findings ordered by importance | Biggest boo-boos first |
| 4 | PR Steward | Agent that fixes CI, conflicts and comments | The helper who fixes the mistakes |
| 5 | Steward won't merge | Designed not to approve or merge | The fixer can't grade its own work |
| 6 | Claude Approvals | Policy-driven approval check | The rule-keeper at the gate |
| 7 | Approval policy file | `.claude/approvals.yml` rules | The rulebook you write |
| 8 | Required check | GitHub setting that makes a check block merges | A gate that must be green |
| 9 | Observe mode | Approvals reports without blocking; still billed | Watching, not stopping |
| 10 | Branch protection | GitHub rules requiring approvals | A lock on the main door |
| 11 | Auto-merge / merge queue risk | Can merge with no human if policy allows | The door opens by itself |
| 12 | `/ship` | Local review plus fixes on your own PR | Do-it-yourself check |
| 13 | `@claude steward` | Manual trigger mode for Steward | Calling the helper by name |
| 14 | Steward spend limit | None until you set one | No allowance cap yet |
| 15 | `claude/code_review` classifier | Policy rule name that keeps auto-reviews | A ticket saying "review this" |
| 16 | Organization settings › Claude Ship | Where agents are configured | The control panel |
| 17 | Team/Enterprise only | Plan requirement | Only for big clubs |
| 18 | GA vs public beta | Review is GA; Steward and Approvals are beta | Finished toy vs test toy |
| 19 | Usage credits billing | Token-based, separate from plan usage | A separate piggy bank |
| 20 | Promotional credits | Eligible Enterprise orgs can claim them | Free coupons |
| 21 | Credits-off caveat | Agents keep billing unless turned off | Hiding the wallet doesn't stop the meter |
| 22 | Turn-off order | Approvals → Steward → Review | Switch off the boss first |
| 23 | Availability exclusions | Some data or encryption configs block it | Some houses can't have this toy |
| 24 | AI fallibility | Agents can miss issues | Even helpers make mistakes |

## Frameworks and mental models

**1. The PR pipeline**
```
PR opened → Code Review (finds) → PR Steward (fixes) → Claude Approvals (policy) → GitHub rules (merge)
```

**2. Who decides what**

| Step | Owner |
|---|---|
| Finding issues | Code Review |
| Pushing fixes | PR Steward |
| Approval status | Claude Approvals + your policy |
| Actual merge | You + GitHub branch rules |

**3. Safe rollout ladder**
```
Code Review → Steward (Manual, set spend limit) → Approvals (observe mode) → enforce
```

**4. Shutdown order**

| Order | Agent | Why |
|---|---|---|
| 1 | Approvals | Can trigger billed reviews |
| 2 | PR Steward | — |
| 3 | Code Review | — |

**5. Unattended-merge risk check**
```
Auto-merge/merge queue ON + policy needs no human → merges without anyone acting
```

## Short quotes
1. "Claude Ship uses AI and may miss bugs, security vulnerabilities, or other issues." — *Claude Ship agents*
2. "Steward is designed not to approve or merge pull requests." — *PR Steward pushes fixes*
3. "PR Steward has no spend limit of its own until you set one." — *Set up Claude Ship*

## Q&A
1. **What are the three agents?** Code Review, PR Steward and Claude Approvals.
2. **Who decides what merges?** Your settings and GitHub branch rules.
3. **How do I get a local review on my own PR?** Run `/ship`.
4. **How does Code Review report findings?** Inline comments on affected lines, ranked by severity.
5. **What does Steward work on?** Failing checks, merge conflicts, and comments from people and bots.
6. **Can Steward merge?** No, it's designed not to approve or merge.
7. **When does Approvals block a merge?** Only when it's a required check, and normally not in observe mode.
8. **What's the setup order?** Code Review, then Steward, then Approvals, one repo at a time.
9. **How should Steward start?** In Manual (`@claude steward`) mode, with a spend limit set.
10. **Is observe mode free?** No, it's billed.
11. **Why might my automatic reviews stop?** `.claude/approvals.yml` is on the default branch without a rule naming `claude/code_review`.
12. **Which plans support it?** Team and Enterprise.
13. **Does turning off usage credits stop charges?** No, you must turn the agents off.
14. **Why turn off Approvals first?** Its policy can start billed reviews even with Code Review off.
15. **What risk do auto-merge or merge queues add?** Changes can merge with no human acting.

## Flashcards

| Front | Back |
|---|---|
| Finds issues | Code Review |
| Pushes fixes | PR Steward |
| Applies approval policy | Claude Approvals |
| Policy file | `.claude/approvals.yml` |
| Local command | `/ship` |
| Steward manual trigger | `@claude steward` |
| Steward default spend limit | None |
| Approvals starting mode | Observe mode |
| Observe mode billed? | Yes |
| Classifier to keep auto-reviews | `claude/code_review` |
| GA agent | Code Review |
| Beta agents | Steward, Approvals |
| Plans | Team, Enterprise |
| Settings location | Organization settings › Claude Ship |
| Turn-off order | Approvals → Steward → Review |
| Blocks merges only if | Required check |
| Billing basis | Tokens via usage credits |
