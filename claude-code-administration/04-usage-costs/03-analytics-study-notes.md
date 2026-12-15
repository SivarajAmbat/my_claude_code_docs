# Track Team Usage with Analytics — Study Notes

> **Source:** [Track team usage with analytics – Claude Code Docs](https://code.claude.com/docs/en/analytics)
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

### Two dashboards, by plan
Claude Code has analytics dashboards that show how developers use it, what they ship with it, and how it affects engineering speed. Which one you get depends on your plan:
- **Claude for Teams / Enterprise** → `claude.ai/analytics/claude-code`. Usage metrics, GitHub-based contribution metrics, a leaderboard and CSV export.
- **API (Claude Console)** → `platform.claude.com/claude-code`. Usage, spend and per-user team insights.
- Code Review has a separate dashboard of its own.

### Team and Enterprise access
Only Admins and Owners can open the dashboard. It shows usage (lines accepted, accept rate, daily users and sessions), contributions (PRs and lines shipped with Claude's help), a leaderboard and a CSV export. For per-user token counts and cost estimates, use monitoring (OpenTelemetry) or the per-user usage export in the org analytics settings.

### Enabling contribution metrics
- Public beta, Teams and Enterprise only. Covers claude.ai org users only. Console API and third-party provider usage is **not** counted.
- Not available when Zero Data Retention (ZDR) is on. You only get usage metrics then.
- Roles: a **GitHub admin** installs the app, and a **Claude Owner** changes the settings.
- Steps: install the Claude GitHub app (`github.com/apps/claude`) → enable Claude Code analytics at `claude.ai/admin-settings/claude-code` → turn on "GitHub analytics" → authenticate and pick the GitHub orgs.
- Data usually shows up within about 24 hours and then refreshes daily. Only github.com repos are covered. Other hosts (for example, GitHub Enterprise Server) get usage metrics only.

### Summary metrics
These are deliberately conservative, so they likely undercount the real impact:
- **PRs with Claude Code**: merged PRs with at least one Claude-written line, shown as a count and as a share of all merged PRs.
- **LOC with Claude Code**: Claude-assisted "effective lines" in merged PRs, meaning lines longer than 3 characters after normalization.
- **Suggestion accept rate**: how often users accept Edit, Write or NotebookEdit suggestions.
- **Lines of code accepted**: lines added or removed in accepted edits. Rejected edits don't count, and deleting lines later doesn't lower the total.

### Charts
- **PRs per user** = merged PRs per day ÷ daily active users.
- **PR breakdown**: Claude PRs vs all PRs each day. You can toggle it to lines of code.
- **Leaderboard**: top 10 users by PRs or by lines. "Export all users" downloads a CSV for everyone, not just the top 10.

### PR attribution
When a PR merges: the added lines are taken from the diff → Claude sessions that touched the same files inside a time window are found → lines are matched against Claude's output using several strategies → metrics are computed. Normalization trims whitespace, collapses repeated spaces, standardizes quotes and lowercases the text. The window runs from 21 days before the merge to 2 days after. Generated content is excluded: lock files, protobuf output, build output, minified files, `dist/`, `build/`, `node_modules/`, `target/`, snapshots and fixtures, and any line over 1,000 characters. Code rewritten by more than 20% is not credited to Claude. Branch names play no part in matching.

### Getting value
- **Monitor adoption**: watch the users and sessions charts. Dips can point to friction.
- **Measure ROI**: track PRs per user over time and compare Claude vs total output. Use it alongside DORA metrics and sprint velocity.
- **Identify power users**: use the leaderboard to find champions who can share techniques and onboard others.
- **Programmatic access**: on Enterprise only, an Analytics API key with the `read:analytics` scope (created by the Primary Owner) gives per-user reports. The API is not offered on the Teams plan.

### API (Console) customers
You need the **UsageView** permission. The Developer, Billing, Admin, Owner and Primary Owner roles have it. The Console dashboard shows lines accepted, accept rate, active users and sessions, and daily spend in dollars. There are no GitHub contribution metrics. The team insights table lists Members (API keys by key name, OAuth users by email), Spend and Lines accepted, over 30 days by default. Spend here is an estimate. The Cost page shows actual billing. For daily per-user data in code, use the Claude Code Analytics Admin API with an Admin API key.

> ⚠️ **Source inconsistencies:** the page says "Claude for Teams" in some places and "Team" in others. The fetched text also drops several link labels (for example, the API names and the non-github.com host), so a few names above are my inference.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Analytics dashboard | Web page with Claude Code usage and impact metrics | A scoreboard for how the team uses Claude |
| 2 | `claude.ai/analytics/claude-code` | Teams/Enterprise dashboard URL | The scoreboard for subscription teams |
| 3 | `platform.claude.com/claude-code` | Console (API) dashboard URL | The scoreboard for API users |
| 4 | Usage metrics | Lines accepted, accept rate, DAU, sessions | How much Claude got used |
| 5 | Contribution metrics | PRs and lines shipped with Claude help (beta) | How much Claude's work ended up in the product |
| 6 | Claude GitHub app | App a GitHub admin installs to feed PR data | A mailbox that tells Claude what got merged |
| 7 | Owner role | Claude role needed to configure analytics | The person with the settings key |
| 8 | Zero Data Retention | Mode that disables contribution metrics | "Forget everything", so nothing can be counted |
| 9 | PRs with Claude Code | Merged PRs with at least one Claude line | Homework where Claude wrote at least one line |
| 10 | Effective line | A line longer than 3 characters after normalization | Only real words count, not just a bracket |
| 11 | Suggestion accept rate | Share of accepted Edit/Write/NotebookEdit suggestions | How often you say "yes" to Claude |
| 12 | Lines of code accepted | Lines added or removed in accepted edits | Bricks you let Claude lay |
| 13 | Conservative metrics | Counted only when confidence is high, so likely an undercount | Only counting goals everyone saw |
| 14 | PRs per user | Daily merged PRs ÷ DAU | How many jobs each person finishes |
| 15 | Leaderboard | Top 10 users by PRs or lines | The top-players list |
| 16 | Export all users | CSV of every user's contribution data | Download the whole class list |
| 17 | PR attribution | Matching session output to merged PR lines | Working out which bricks Claude placed |
| 18 | Normalization | Trim, collapse spaces, standardize quotes, lowercase | Tidying words before comparing them |
| 19 | Attribution window | 21 days before to 2 days after the merge | Only recent playtime counts |
| 20 | Excluded files | Lock files, generated code, build dirs, fixtures | Ignoring the stuff machines wrote |
| 21 | 1,000-char rule | Very long lines are skipped as likely minified | Super-long scribbles don't count |
| 22 | 20% rewrite rule | Heavily rewritten code isn't credited to Claude | If you redid most of it, it's yours |
| 23 | ROI | Whether Claude Code is worth its cost | Was the toy worth the money? |
| 24 | DORA metrics | Industry delivery KPIs to pair with this data | The grown-up report card |
| 25 | Power users | Heavy adopters who can coach others | The kids who teach the game |
| 26 | `read:analytics` | API key scope for the Enterprise Analytics API | A pass to read the scoreboard by robot |
| 27 | UsageView | Console permission to see the dashboard | A ticket to look at the API scoreboard |
| 28 | Team insights | Per-user Spend and Lines table in the Console | Who spent what, and who built what |
| 29 | Estimated spend | Analytics cost figure, not the actual bill | A guess at the price tag |
| 30 | OpenTelemetry | Real-time metrics export to observability tools | A live feed to your own monitors |

## Frameworks and mental models

**1. Which dashboard?**

| You are on | Go to | Get |
|---|---|---|
| Teams / Enterprise | claude.ai/analytics/claude-code | Usage, contributions, leaderboard, CSV |
| API / Console | platform.claude.com/claude-code | Usage, spend, team insights |
| Code Review | Its own dashboard | Review activity and spend |

**2. Contribution-metrics setup pipeline**
```
GitHub admin: install Claude app ─> Owner: enable Claude Code analytics
   ─> toggle "GitHub analytics" ─> GitHub auth + pick orgs ─> ~24h ─> daily data
```

**3. Attribution funnel**
```
Merged PR diff → added lines → normalize → match against sessions (−21d…+2d)
   → drop excluded files / >1000-char lines / >20% rewrites → Claude vs total
```

**4. Who is counted in contribution metrics?**

| Usage source | Counted? |
|---|---|
| claude.ai org users, github.com repos | Yes |
| Console API users | No |
| Bedrock / Vertex / other providers | No |
| ZDR organizations | No (usage only) |
| Repos not on github.com | No (usage only) |

**5. Three uses of the data:** Adoption (users/sessions) → ROI (PRs per user, Claude share, plus DORA) → People (leaderboard champions).

**6. Data access paths:** UI dashboard · CSV export · Enterprise Analytics API (`read:analytics`) · Console Admin API · OpenTelemetry for real-time data.

## Short quotes
1. "deliberately conservative and represent an underestimate" — *Review summary metrics*
2. "Contribution metrics are not available for organizations with Zero Data Retention enabled." — *Enable contribution metrics*
3. "Sessions from 21 days before to 2 days after the PR merge date" — *Time window*
4. "Spend figures in the Console dashboard are estimates for analytics purposes." — *View team insights*

## Q&A
1. **Who can view the Teams/Enterprise dashboard?** Admins and Owners.
2. **What role configures analytics settings?** Owner. A GitHub admin installs the app.
3. **Is Console API usage in contribution metrics?** No. Only claude.ai org users are counted.
4. **What happens under ZDR?** Contribution metrics are off. Only usage metrics show.
5. **How long until data appears?** Usually within 24 hours, then it updates daily.
6. **What counts as an effective line?** A line longer than 3 characters after normalization.
7. **Do later deletions reduce "lines accepted"?** No.
8. **How is PRs per user calculated?** Merged PRs per day divided by daily active users.
9. **Does the CSV export include only the top 10?** No, it includes all users.
10. **What is the attribution window?** 21 days before to 2 days after the merge.
11. **Name three excluded file types.** Lock files, minified or generated code, and build folders such as `dist/` or `node_modules/`.
12. **When is rewritten code not credited to Claude?** When it differs by more than 20%.
13. **Does the branch matter for attribution?** No.
14. **Which plan has the Analytics API?** Enterprise, not Teams.
15. **What permission does the Console dashboard need?** UsageView.
16. **Is Console spend the real bill?** No, it's an estimate. Check the Cost page.
17. **How are API-key users shown in team insights?** By key name. OAuth users show by email.

## Flashcards

| Front | Back |
|---|---|
| Teams/Enterprise dashboard | `claude.ai/analytics/claude-code` |
| Console dashboard | `platform.claude.com/claude-code` |
| GitHub app URL | `github.com/apps/claude` |
| Admin settings page | `claude.ai/admin-settings/claude-code` |
| Contribution metrics status | Public beta, Teams/Enterprise |
| Blocked by | Zero Data Retention |
| First-data latency | ~24 hours |
| Effective line | >3 chars after normalization |
| Accept-rate tools | Edit, Write, NotebookEdit |
| Leaderboard size | Top 10 |
| Attribution window | −21 days to +2 days |
| Long-line cutoff | 1,000 characters |
| Rewrite threshold | >20% difference |
| Analytics API scope | `read:analytics` |
| Who creates that key | Primary Owner |
| Console permission | UsageView |
| Team insights default range | Last 30 days |
| Real-time metrics | OpenTelemetry monitoring |
| Pair metrics with | DORA, sprint velocity |
| Repo host covered | github.com only |
