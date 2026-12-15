# Work with Claude Tag — Study Notes

> **Source:** [Work with Claude Tag – Claude Code Docs](https://code.claude.com/docs/en/claude-tag)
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

### What Claude Tag is
Claude Tag puts Claude into Slack channels, with access controlled by admins. Anyone in a channel can tag `@Claude` and hand it work, such as reproducing a bug and opening a PR, turning a thread into a doc, or summarizing a project. Claude posts a progress checklist in the thread, and the whole exchange stays visible to the channel. The page's example: Claude looks into slow checkout by pulling Datadog latency, diffing a deploy, reproducing the slow query and opening a fix PR.

### Plans
Claude Tag is available only on Team and Enterprise plans, on Anthropic's first-party service. It isn't offered on Free, Pro, Max or Ultra plans, or through third-party deployments. The org pairs its Slack workspace with its Claude organization. For team work in shared channels, use Claude Tag. For personal work on your own files, use Cowork or Claude Code.

### Who needs a seat
- **Channels:** by default, anyone in the paired workspace can tag Claude. An Owner can limit this to Claude org members or, on Enterprise, to specific roles. Usage bills to the org's usage balance, under a spend limit.
- **Group DMs:** the same restrictions and the same org billing.
- **1:1 DMs:** these run on the sender's connected Claude account and seat. The seat must include Claude Code, or on Enterprise, Cowork access on a Standard seat or a usage-based Chat seat. A sender who hasn't connected an account can bill to the org for a limited time.

### Where it runs
You talk to it in Slack, and mentioning `@Claude` guarantees it picks up the message. The work runs in an ephemeral cloud sandbox that is created when a conversation starts and thrown away when it goes idle. It doesn't run on your computer. Access to repos, ticketing, warehouses and custom tools comes from connections that admins set for all of Slack, for one workspace or for one channel. With permission, members' own claude.ai connectors can be used for their own requests.

### Billing and spend limits
There is no per-seat charge. Channel, thread and group DM work draws on a usage balance that an Owner funds, and a spend limit caps it each billing period. 1:1 DMs from connected members use the sender's seat limits instead. The suggestion is to run a pilot with a spend limit and watch the per-channel breakdown.

### Put it to work (end users)
If Claude is in your channel, you can use it right away, and the org pays. To see what it can reach, ask `@Claude what can you access from this channel?`, or click **Configure** in a reply footer (this link doesn't appear in org-shared channels). Owners can turn off DMs for the whole org.

### Common uses
Watching monitors and alerts (Datadog, Sentry, PagerDuty), triaging intake requests (Slack alone is enough), answering questions from docs (Drive, Notion, Confluence), answering data questions (warehouse), tracking projects and chasing approvals, turning threads into docs and tickets, fixing bugs as draft PRs (GitHub), and working from your own channel.

### For administrators
An Owner runs setup once at `claude.ai/admin-settings/claude-tag`: send `@Claude connect` in Slack to get a pairing code, enter it, set a monthly spend limit, add Claude to channels, then launch. There's no per-user setup. Claude starts with **no** external access, so after launch you connect services and grant repos to the Claude GitHub App.

> ⚠️ **Source note:** several link labels were missing from the fetched text (e.g. "see  for the full prerequisites"), so some cross-referenced page names couldn't be read. The page is also hosted under Claude.ai documentation even though the URL is on code.claude.com.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Tag | Claude working inside Slack channels for teams | A helper who sits in the group chat |
| 2 | `@Claude` mention | Tagging Claude so it reliably picks up a message | Calling its name so it hears you |
| 3 | Thread checklist | Progress steps Claude posts as it works | A to-do list it ticks off out loud |
| 4 | Channel visibility | Everyone in the channel sees the work | Doing homework at the class table |
| 5 | Team / Enterprise only | The only plans that include it | Only for big clubs, not single members |
| 6 | First-party only | Not offered through third-party deployments | Only from the original shop |
| 7 | Workspace pairing | Linking Slack to the Claude org | Shaking hands between two clubs |
| 8 | Pairing code | Code you get from `@Claude connect` | A secret handshake number |
| 9 | Owner | Claude org role that sets up and controls Tag | The club boss |
| 10 | Usage restriction | Limit users to org members or Enterprise roles | Saying who can ask the helper |
| 11 | Usage balance | Funded pot that pays for channel work | The class piggy bank |
| 12 | Spend limit | Cap per billing period | Max coins out of the piggy bank |
| 13 | No per-seat charge | Adding Tag doesn't add seats | You don't buy a ticket per kid |
| 14 | Group DM | Small group chat; billed like channels | A mini table, same piggy bank |
| 15 | 1:1 DM | Runs on your own connected Claude account | Using your own allowance |
| 16 | Seat requirement for DMs | Needs Claude Code, or Enterprise Cowork/usage Chat seat | You need the right membership card |
| 17 | Ephemeral sandbox | Temporary cloud workspace per conversation | A sandbox that vanishes after play |
| 18 | Idle discard | Sandbox is deleted when the conversation goes quiet | Toys put away when everyone leaves |
| 19 | Connections scope | Admin tools set for all Slack, a workspace or a channel | Which toy boxes each room gets |
| 20 | Personal connectors | Your own claude.ai connectors, used for your requests | Lending your own toys, when you say ok |
| 21 | Configure link | Footer link that shows a channel's connections | A peek at the toy box list |
| 22 | Org-shared channels | Channels with no Configure link | Shared rooms without the label |
| 23 | Claude GitHub App | Grants repo access for PRs | The key to the code garage |
| 24 | Pilot | Trial with a spend limit to learn costs | A test run before buying |
| 25 | Triage channel | Intake where Claude answers, dedupes and routes | A front desk that sorts the mail |
| 26 | Bug → draft PR | Reported bug comes back as a pull request | Tell it what's broken, get a fix |
| 27 | Cowork vs Tag | Personal files vs shared team channels | Your desk vs the team table |

## Frameworks and mental models

**1. Which Claude for Slack-shaped work?**

| Work type | Product |
|---|---|
| Team work in shared channels | Claude Tag |
| Personal work on your own files | Cowork / Claude Code |

**2. Billing matrix**

| Where | Who can use | Billed to |
|---|---|---|
| Channel / thread | Workspace members (restrictable) | Org usage balance |
| Group DM | Same restriction | Org usage balance |
| 1:1 DM (connected) | Member with an eligible seat | Member's seat |
| 1:1 DM (not connected) | Member | Org, limited time |

**3. Admin setup flow**
```
@Claude connect → pairing code → admin page → spend limit → add to channels → launch → connect services + GitHub App
```

**4. Sandbox lifecycle:** conversation starts → sandbox created (code/files) → work → idle → discarded.

**5. Use case → connection needed**

| Use | Needs |
|---|---|
| Alerts | Datadog / Sentry / PagerDuty |
| Docs answers | Drive / Notion / Confluence |
| Data questions | Warehouse |
| Bug fixes | GitHub |
| Triage | Slack only |

## Short quotes
1. "Tag @Claude in. Get results back in the thread." — *Intro*
2. "Slack users don't each need a Claude seat to work with Claude in channels." — *Who needs a Claude seat*
3. "Adding Claude to Slack doesn't add a per-seat charge." — *Billing and spend limits*
4. "Claude Tag starts with no access of its own to your external systems." — *For administrators*

## Q&A
1. **Which plans include Claude Tag?** Team and Enterprise, on first-party Anthropic only.
2. **Do all Slack users need a Claude seat?** No, not for channel work.
3. **Who pays for channel work?** The org's usage balance, capped by a spend limit.
4. **How are 1:1 DMs billed?** To the sender's connected Claude seat, under that seat's limits.
5. **What seat does a 1:1 DM require?** One with Claude Code, or on Enterprise, Cowork on a Standard seat or a usage-based Chat seat.
6. **Where does Claude actually run the work?** In an ephemeral cloud sandbox, not on your machine.
7. **When is the sandbox discarded?** When the conversation goes idle.
8. **How do you find out what Claude can reach in a channel?** Ask it, or click Configure in a reply footer.
9. **Who can run setup, and where?** An Owner, at `claude.ai/admin-settings/claude-tag`.
10. **How do you get the pairing code?** Send `@Claude connect` in Slack.
11. **What access does Claude have right after launch?** None to external systems. You connect services and grant repos afterwards.
12. **How can an Owner limit usage?** Restrict it to Claude org members or, on Enterprise, to specific roles. DMs can also be turned off.
13. **What's a good way to estimate cost?** Run a pilot with a spend limit and check the per-channel breakdown.
14. **Which use case works with Slack content alone?** Triaging requests.

## Flashcards

| Front | Back |
|---|---|
| Claude Tag lives in | Slack |
| Plans | Team, Enterprise |
| Not available on | Free, Pro, Max, Ultra, third-party |
| Pairing command | `@Claude connect` |
| Admin setup URL | `claude.ai/admin-settings/claude-tag` |
| Setup role | Owner |
| Channel billing | Org usage balance |
| Balance cap | Spend limit per billing period |
| 1:1 DM billing | Sender's seat |
| Execution environment | Ephemeral sandbox |
| Sandbox ends when | Conversation goes idle |
| See channel connections | Configure link in reply footer |
| No Configure link in | Org-shared channels |
| Repo access via | Claude GitHub App |
| Initial external access | None |
| Personal work alternative | Cowork / Claude Code |
| Bug fix output | Draft pull request |
| Ask about access | `@Claude what can you access from this channel?` |
