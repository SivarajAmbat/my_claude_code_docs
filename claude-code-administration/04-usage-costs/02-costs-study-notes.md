# Manage Costs Effectively — Study Notes

> **Source:** [Manage costs effectively – Claude Code Docs](https://code.claude.com/docs/en/costs)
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

### Overview
Claude Code costs come from API token use. Spend varies with the model, codebase size and habits such as running parallel instances or automation. Enterprise benchmarks: about **$13 per developer per active day**, **$150–250 per month**, and under **$30 per active day for 90%** of users. Run a small pilot to set a baseline before rolling out widely.

### Track your costs
- **`/usage` Session block:** an estimated local cost at list price, or at contracted rates if an admin set a rates table. It also shows API and wall-clock duration, code changes and a per-model token breakdown. Totals reset on `/clear` (v2.1.211+). Responses billed at a 1.1× multiplier are counted that way. Subscribers should look at plan bars, not the dollar figure.
- **Prompt cache line** (v2.1.251+): request count, the share of input served from cache, misses (with a likely cause on v2.1.260+), expected rebuilds after compaction, and warm/cold status with the TTL. Main conversation only.
- **Plan usage breakdown** (Pro to Enterprise): attribution by skill, subagent, plugin and MCP server, plus recommendations for any behavior at 10% or more of usage (shares can add up to over 100%), and Loops rows. You can toggle 24 h or 7 days. The data comes from this machine only.
- **Fix shortcut `f`** (v2.1.305+): runs suggested `/effort` commands, then sends Claude one prompt for the other fixable rows. Rows ending in "run …" need you to run the command yourself. It doesn't work while Remote Control is connected.
- **Usage-credits row:** monthly spend against your limit.
- **Rate-limited usage request:** shows the last-known bars from the past 60 minutes, and you can retry.
- **Spinner token count:** live output tokens for the current turn only.
- **`/insights`:** an HTML report on how you work (up to 200 new sessions), saved in `~/.claude/usage-data/`. Its tokens count against your usage.
- **`/usage-credits`:** go past plan limits. Subscribers manage it themselves, billing admins open org settings, and other members send a request to admins. It needs claude.ai login, not an API key.

### Manage costs for your organization

| Setup | See spend | Cap spend | Per-user |
|---|---|---|---|
| Teams/Enterprise | Org analytics spend report | Admin spend limits | CSV; Enterprise Analytics API |
| Console (API) | Cost page | Workspace limits | Dashboard; Claude Code Analytics API |
| Cloud providers | Cloud billing | Cloud budgets | OTel or gateway |

*(Condensed from the source table.)* OpenTelemetry works on every setup.

- **Contracted rates setting** (v2.1.242+): a managed-only setting that makes reported figures match your contract. It doesn't change what you're billed, and `/model` prices stay at list. *(Flag: the setting's key name is missing from the captured text.)*
- **Teams/Enterprise:** per-seat allowance with a rolling 5-hour window plus a weekly window, shared with chat and Cowork, sized by Standard or Premium seat. Budget more for coding seats.
- **Console:** a "Claude Code" workspace is created automatically and counts toward org rate limits. You can cap it.
- **Rate-limit guide:** per-user TPM drops as team size grows, from about 200–300k for 1–5 users to 10–15k for 500+. Example: 200 users × 20k = 4M TPM. Limits apply at org level.
- **Cloud providers:** no metrics go back to Anthropic. Use OTel, a Claude apps gateway or an LLM gateway (for example LiteLLM, which is unaffiliated and unaudited).

### When a developer hits a limit
- **Session or weekly limit:** switching model doesn't help. Use `/usage-credits` or wait and auto-continue (v2.1.234+, controlled by `autoContinueAtUsageLimit`).
- **Model-family limit (Opus/Sonnet):** switching to another family works.
- **Spend-limit messages:** raise the named limit in Organization settings > Usage.
- **Gateway cap:** raise it on your gateway.
- **Context or auto-compact warning:** not a usage limit.
- **High API spend:** usually uncleared sessions or Opus left as default.

### Agent teams
Each teammate has its own context. Use Sonnet, keep teams small and spawn prompts focused, and shut teammates down when done. Teams are off by default (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). In plan mode they use about 7× the tokens of a normal session.

### Reduce token usage
- `/clear` between tasks (`/rename` first, `/resume` later). Steer `/compact` with instructions, or add a compact section to CLAUDE.md.
- Opus for complex work, Sonnet for lighter tasks, `model: haiku` for simple subagents.
- MCP tools load lazily. Prefer CLIs (`gh`, `aws`), turn off unused servers with `/mcp`, and check `/context`.
- Code intelligence plugins cut down file reads.
- Hooks can preprocess output (for example a PreToolUse hook that tails test output to 100 lines). Skills can carry domain knowledge.
- Keep CLAUDE.md under about 200 lines and move specialist workflows into skills.
- Thinking tokens bill as output. Lower effort, turn thinking off in `/config`, or set `MAX_THINKING_TOKENS` (fixed-budget models only).
- Hand verbose work to subagents. Write specific prompts. Use plan mode, Escape or `/rewind`, verification targets and incremental tests.

### Background and long-session usage
Session recap, idle compaction and prompt suggestions use tokens in the background. Long sessions climb because of resent context, cache misses after breaks, scheduled tasks, background-command check-ins, cross-session messages (`crossSessionInbound: hold`), goal check-ins (`CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0` turns them off), subagents, teammates and compaction itself. `/clear` costs nothing.

### Behavior changes and billing help
Check your version with `claude --version`. Get billing help through Get help on claude.ai or platform.claude.com.

> ⚠️ **Source flags:** (1) Several link targets and key names are missing in the captured text (the contracted-rates setting name, the `/usage` toggle key, the "press …" shortcuts). (2) Model guidance changed: the page says to start with Opus and step down to Sonnet, while older guidance defaulted to Sonnet. (3) The example output shows `claude-sonnet-4-6` while other text mentions Opus 5.5 and Sonnet 5.5, so the version labels in the samples look out of date.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Token-based billing | Cost depends on tokens processed | Paying per word read and written |
| 2 | Active-day benchmark | About $13 per dev per active day | What a typical workday costs |
| 3 | Pilot baseline | Measure a small group first | Taste before buying the whole cake |
| 4 | `/usage` Session block | Local estimated session cost and tokens | A receipt for this session |
| 5 | List price vs contracted rates | Default estimate vs your contract rates | Sticker price vs your discount |
| 6 | Prompt cache line | Cache hits, misses, warm/cold | How much Claude remembered vs re-read |
| 7 | Cache miss | Re-processing content the cache had | Forgetting and rereading the book |
| 8 | Expected rebuild | Miss caused by compaction or clearing | Rereading because you tidied up |
| 9 | Cache TTL | How long the cache stays warm | How long the oven stays hot |
| 10 | Plan usage breakdown | Attribution and recommendations | A pie chart of where your candy went |
| 11 | Fix shortcut `f` | Auto-apply fixable recommendations | A "fix it for me" button |
| 12 | Usage credits | Pay to go past plan limits | Buying extra tickets |
| 13 | `/usage-credits` | Manage or request credits | The ticket booth |
| 14 | Spinner token count | Output tokens for the current turn | A live word counter |
| 15 | `/insights` | HTML report on work patterns | A report card on how you work |
| 16 | Seat allowance | Per-member quota (5 h + weekly windows) | Your daily and weekly snack allowance |
| 17 | Standard vs Premium seat | Seat tiers with different allowances | Small or large lunchbox |
| 18 | Spend limits | Caps at org, group or member level | A piggy-bank lock |
| 19 | "Claude Code" workspace | Auto-created Console workspace | Claude's own drawer |
| 20 | TPM / RPM | Tokens and requests per minute | How fast the tap can run |
| 21 | Org-level rate limits | Shared pool, not per user | One big shared juice jug |
| 22 | LLM gateway | Proxy that tracks spend per key | A cashier at the door |
| 23 | Claude apps gateway | Self-hosted gateway with per-user caps | Your own toll booth |
| 24 | Session vs model limit | Shared window vs model-family cap | Whole playground closed vs one slide closed |
| 25 | `autoContinueAtUsageLimit` | Managed setting for auto-resume after reset | Keep playing when the gate reopens |
| 26 | Agent teams | Multiple Claude instances, each with its own context | Many helpers, each with a backpack |
| 27 | `/clear` | Fresh context, costs nothing | An empty plate |
| 28 | `/compact` | Summarizes history (itself costs tokens) | Squishing notes onto one page |
| 29 | Model selection | Opus for hard work, Sonnet lighter, Haiku simple | Big truck vs car vs bike |
| 30 | MCP overhead | Tool listings use context | Every toy box label takes shelf space |
| 31 | Preprocessing hook | Filters output before Claude sees it | Picking out only the important pages |
| 32 | CLAUDE.md → skills | Load specialist instructions on demand | Keep manuals in the cupboard, not your pocket |
| 33 | Extended thinking | Thinking tokens billed as output | Paying for thinking-out-loud |
| 34 | `MAX_THINKING_TOKENS` | Thinking budget cap on fixed-budget models | A thinking time limit |
| 35 | Subagent delegation | Verbose output stays outside main context | Send a helper to read the long book |
| 36 | Background usage | Recaps, idle compaction, suggestions, check-ins | The fridge hums even when you're asleep |

## Frameworks and mental models

**1. Where do I see, cap and report spend?** See the condensed table in the Summary.

**2. Limit message triage**
```
Session/weekly limit ──> /usage-credits or wait (auto-continue)
Opus/Sonnet limit ─────> /model to another family
Spend limit ───────────> Admin raises limit in Org settings > Usage
Gateway cap ───────────> Raise cap on gateway
Context warning ───────> Not a limit; reduce context
```

**3. Cost levers (biggest wins first)**

| Lever | Action |
|---|---|
| Context | `/clear` between tasks, focused compaction |
| Model | Opus → Sonnet → Haiku by task weight |
| Thinking | Lower effort or `MAX_THINKING_TOKENS` |
| Tools | CLI over MCP, disable unused servers |
| Preprocessing | Hooks and skills |
| Delegation | Subagents for verbose work |

**4. TPM per user shrinks with team size**
```
1-5: 200-300k → 5-20: 100-150k → 20-50: 50-75k
→ 50-100: 25-35k → 100-500: 15-20k → 500+: 10-15k
```

**5. Why long sessions get expensive**
- Full context resent on every request
- Cache goes cold after breaks
- Idle work: scheduled tasks, check-ins, cross-session messages, goal check-ins
- Extra agents: subagents, teammates
- Compaction itself reads everything

**6. Fix-shortcut row handling**

| Row ends with | On `f` |
|---|---|
| `/effort …` (no "run") | Claude Code runs it |
| "run /command" | You run it |
| Anything else | Maybe a prompt step for Claude |

## Short quotes
1. "Claude Code charges by API token consumption." — *Intro*
2. "The setting changes what Claude Code reports, not what Anthropic charges." — *Report spend at your contracted rates*
3. "Token costs scale with context size" — *Reduce token usage*
4. "Thinking tokens are billed as output tokens" — *Adjust extended thinking*
5. "When you want a fresh start instead of continuity, /clear costs nothing" — *Why usage climbs in a long session*

## Q&A
1. **What is the typical enterprise cost per active day?** About $13 per developer. 90% stay under $30.
2. **Is the `/usage` cost figure authoritative?** No. It's a local estimate at list price or configured rates.
3. **When do Session totals reset?** On `/clear` (v2.1.211+).
4. **What does a cache "expected rebuild" mean?** A miss caused by Claude Code's own compaction or tool-result clearing.
5. **Does a recommendation's share show how much you'd save?** No. It shows how much of your usage the row applies to.
6. **Where can the contracted-rates setting be set?** Only in managed settings.
7. **How do Teams/Enterprise allowances reset?** On a rolling 5-hour window and a weekly window.
8. **Can you create API keys in the "Claude Code" Console workspace?** No.
9. **About how much TPM should 200 users get?** About 20k each, so 4M total.
10. **How do you attribute per-user cost on Bedrock?** OpenTelemetry, a Claude apps gateway or an LLM gateway.
11. **Does switching models help after a weekly limit?** No. It only helps after a model-family limit.
12. **How much more do agent teams in plan mode use?** About 7× the tokens.
13. **How can a hook save tokens?** By filtering output (for example keeping the last 100 test lines) before Claude reads it.
14. **What size should CLAUDE.md be?** Under about 200 lines.
15. **How do you cap thinking on fixed-budget models?** `MAX_THINKING_TOKENS`, for example 8000.
16. **Why prefer `gh` over an MCP server?** CLIs add no per-tool listing to context.
17. **What turns off goal check-ins?** `CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0`.
18. **Where is the `/insights` report saved?** `~/.claude/usage-data/report.html`.

## Flashcards

| Front | Back |
|---|---|
| Avg cost per active day | ~$13 |
| Monthly per dev | $150–250 |
| 90th-percentile day | Under $30 |
| Session cost command | `/usage` |
| Cache stats requires | v2.1.251+ |
| Fix shortcut | `f` (v2.1.305+) |
| Work-pattern report | `/insights` |
| Go past plan limits | `/usage-credits` |
| Seat windows | 5-hour rolling + weekly |
| Console auto-workspace | "Claude Code" |
| 500+ users TPM | 10–15k per user |
| Cloud per-user cost | OTel / gateways |
| Auto-resume setting | `autoContinueAtUsageLimit` |
| Enable agent teams | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| Agent teams in plan mode | ~7× tokens |
| Free fresh start | `/clear` |
| Steer compaction | `/compact <instructions>` |
| See context use | `/context` |
| Manage MCP servers | `/mcp` |
| Thinking budget var | `MAX_THINKING_TOKENS` |
| CLAUDE.md target size | <200 lines |
| Hold cross-session messages | `crossSessionInbound: hold` |
| Check version | `claude --version` |
| Thinking tokens bill as | Output |
