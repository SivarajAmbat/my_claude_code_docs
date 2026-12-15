# Code Review costs and usage — Study Notes

> **Source:** [Code Review costs and usage – Claude Code Docs](https://code.claude.com/docs/en/code-review-costs)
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

### Cost model
There's no flat price per review. Spend = cost per review × number of reviews. Cost per review grows with the review level, the size of the change, the complexity of the surrounding code, and how many candidate issues need verifying. The number of reviews depends on each repo's trigger setting.

### Pricing
Billing is by token usage through **usage credits**, separate from the plan's included usage. The organization pays, not the developer. Charges appear on the Anthropic bill even if the org uses Bedrock, Google Cloud Agent Platform or Microsoft Foundry for other features.

### How often reviews run
- New repos default to *After every push*, the highest volume.
- *Once after PR creation*: open, reopen or ready.
- *After every push*: cost multiplies by the number of pushes.
- *Manual*: nothing automatic.
Adjustments: `@claude review always` adds per-push cost in Once or Manual modes but changes nothing in Every-push mode. `@claude review` is a single review. Drafts and forks add no automatic reviews. A Claude Approvals policy can start reviews outside the setting.

### Estimate spend (pilot)
1. Set a monthly spend limit.
2. Enable a few representative repos on Once or Manual.
3. After several reviews, read the average cost per review (Claude Ship → Edit on the repo → Cost).
4. Multiply by PRs per month, and by pushes per PR if you use Every push.
Averages shift with PR size and the review level.

### Limit spend
Code Review has **no limit until you set one**, even on a trial. Set the Claude Code Review service limit (org-wide). Reviews get skipped when any of these runs out:
- the Code Review limit (resets each billing period; raising it resumes reviews sooner),
- the organization spend limit,
- the usage-credits balance.
Reviews are also skipped if what remains is below the expected cost of one review. Developers see a budget message naming the cause.

### View usage
The analytics page shows PRs reviewed per day, cost this month (only shown for the current month), feedback (auto-resolved comments), findings by severity, and a per-repo breakdown. Analytics costs are estimates at list price, before discounts, and count only posted reviews. The invoice is authoritative.

> ⚠️ **Flag:** analytics totals can differ from the invoice by design. Use the bill for accounting.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | No flat price | Cost varies per review | Paying by the bite, not the plate |
| 2 | Cost per review | Driven by level, size, complexity, verification | Bigger homework takes longer to grade |
| 3 | Review count | Set by trigger mode | How many times the teacher checks |
| 4 | Token billing | Charged on tokens used | Paying for every word read |
| 5 | Usage credits | Prepaid balance funding reviews | Tokens in your arcade card |
| 6 | Separate from plan usage | Doesn't use included allowance | A separate piggy bank |
| 7 | Org-billed | Organization pays, not the developer | The school pays, not the kid |
| 8 | Anthropic bill | Where charges appear regardless of cloud provider | The one bill at home |
| 9 | Review level effect | Deep costs more than Quick | Magnifying glass costs extra |
| 10 | After every push | Cost × pushes | Pay each time you change it |
| 11 | Once after PR creation | About one review per PR | Pay once |
| 12 | Manual | Pay only on request | Pay when you ask |
| 13 | `always` subscription | Adds per-push cost in Once/Manual modes | Signing up for every check |
| 14 | Draft/fork skip | No automatic cost | Unfinished work is free |
| 15 | Approvals-policy reviews | Can add reviews outside the setting | A side door that costs money |
| 16 | Pilot | Small trial to estimate spend | Taste before buying the whole cake |
| 17 | Average cost per review | Per-repo figure under Cost | Typical price tag |
| 18 | Estimate formula | avg × PRs (× pushes) | Price × how many |
| 19 | No default limit | Uncapped until set | No ceiling until you build one |
| 20 | Code Review spend limit | Monthly cap for this service | A monthly allowance |
| 21 | Org spend limit | Overall usage-credit cap | The family's total budget |
| 22 | Credits balance | Remaining credits | Coins left in the jar |
| 23 | Insufficient remainder | Skip if under one review's cost | Not enough coins for one more ride |
| 24 | Budget message | PR comment explaining the skip | A note saying "out of money" |
| 25 | Analytics cost card | Month-to-date spend (current month only) | This month's receipt |
| 26 | Feedback metric | Comments auto-resolved after fixes | Counting fixed mistakes |
| 27 | Repository breakdown | Per-repo PRs, resolves, runs, estimated cost | Receipts per room |
| 28 | List-price estimate | Analytics before discounts | Sticker price, not what you paid |

## Frameworks and mental models

**1. Spend equation**
```
Monthly spend ≈ avg cost/review × PRs/month × (pushes/PR if Every push)
avg cost/review ← level + diff size + code complexity + verification load
```

**2. Trigger → volume**

| Mode | Volume | Cost risk |
|---|---|---|
| Manual | Lowest | Low |
| Once after PR creation | ~1 per PR | Medium |
| After every push | Per push | High |

**3. Three budget gates**
```
Code Review limit ─┐
Org spend limit ───┼─ any exhausted (or < 1 review left) → review skipped + message
Credits balance ───┘
```

**4. Pilot plan**

| Step | Action |
|---|---|
| 1 | Set a limit |
| 2 | Few repos, Once/Manual |
| 3 | Read average cost |
| 4 | Extrapolate |

**5. Analytics vs invoice**

| Source | Accuracy |
|---|---|
| Analytics | Estimate, list price, posted reviews only |
| Anthropic bill | Authoritative |

## Short quotes
1. "Reviews are billed to your organization, not to the developer who opened the PR" — *Pricing*
2. "Code Review has no monthly spend limit of its own, including on a trial of your plan, until one is set." — *Limit your spend*
3. "Cost figures in analytics can differ from your invoice." — *View usage*

## Q&A
1. **Is there a per-review price?** No, billing is by tokens.
2. **What drives cost per review?** The level, the diff size, the code complexity and the amount of verification.
3. **Who pays?** The organization.
4. **Does using Bedrock change billing?** No, charges still go on the Anthropic bill.
5. **Which trigger costs the most?** After every push.
6. **Does `always` raise costs in Every-push mode?** No.
7. **Do drafts add cost?** Not automatically.
8. **How do you estimate spend?** Run a pilot, read the average cost, then multiply by PR volume (and pushes).
9. **Is there a default limit?** No, you must set one.
10. **Name the three things that can run out.** The Code Review limit, the org spend limit and the credits balance.
11. **When does the Code Review limit reset?** At the start of the next billing period.
12. **Why might a review be skipped with budget remaining?** The remainder is below the expected cost of one review.
13. **When does the cost card show an amount?** Only when the current month is selected.
14. **Which figure is authoritative?** The Anthropic invoice.

## Flashcards

| Front | Back |
|---|---|
| Billing basis | Token usage via usage credits |
| Who is billed | Organization |
| Highest-volume trigger | After every push |
| New repo default | After every push |
| Pilot triggers | Once or Manual |
| Avg cost location | Claude Ship → Edit row → Cost |
| Default spend limit | None |
| Limit scope | Whole organization |
| Limit reset | Next billing period |
| Three gates | CR limit, org limit, credits |
| Skip threshold | Remainder < one review's cost |
| Developer signal | Budget message on PR |
| Feedback metric | Auto-resolved comments |
| Breakdown pricing | List price estimate |
| Accurate spend | Anthropic bill |
| `always` in Manual | Adds per-push cost |
