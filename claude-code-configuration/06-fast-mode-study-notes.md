# Speed Up Responses with Fast Mode — Study Notes

> **Source:** [Speed up responses with fast mode – Claude Code Docs](https://code.claude.com/docs/en/fast-mode)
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

### What fast mode is
Fast mode runs the same model through a different API configuration that favors speed. It can be up to 2.5× faster and costs more per token. Quality and capabilities don't change. It is supported on Fable 5.2, Opus 5.5 and Opus 5 (Opus 5 is a research preview). Fast mode for Opus 4.8 was removed on Nov 30, 2026, so requests fail if you still have it on. Switch to Opus 5.5 or run `/fast off`. Opus 4.7 lost fast mode earlier.

### Toggle fast mode
Run `/fast`, press Space to toggle, then Enter. Or set `"fastMode": true` in user settings. VS Code has a "Toggle fast mode" command. When it's on you see "Fast mode ON" and a ↯ icon. If your model doesn't support fast mode, turning it on switches you to Opus (Opus 5.5 is the default from v2.1.280). Turning it off keeps your current model. On the Anthropic API the setting persists across sessions. On Fable 5.2 it only persists if you turned it on while using Fable 5.2. In `-p` mode it works only when launched with `--settings '{"fastMode": true}'`.

### Mid-turn and model switches
A toggle during a turn applies from the next turn. Switching to an unsupported model turns fast mode off. Switching back restores it if your saved preference is on. Opus 4.8 with fast mode fails on the API.

### Cloud sessions
Type `/fast on` (needs v2.1.271+). It lasts for that session only. claude.ai/code also has a switch in the model menu.

### Cost
Anthropic rates per million input/output tokens: Fable 5.2 $16/$80, Opus 5.5 $8/$40, Opus 5 $10/$50. The price is flat across the 1M window. Turning it on mid-conversation bills the existing context as a cache write at fast pricing, and every switch can re-bill because fast and standard keep separate caches. So it's cheapest to enable at the start. Where to see the spend: Pro/Max/Ultra in Settings > Usage (not broken out); Team/Enterprise via `/usage`; Console via Usage/Cost grouped by Speed.

### When to use it
Use it for interactive, latency-sensitive work: rapid iteration, live debugging, tight deadlines. Use standard speed for long autonomous jobs, batch or CI work, and cost-sensitive loads. Fast mode keeps quality and costs more. Lower effort is faster but can lose quality. The two can be combined.

### Requirements
- A supported provider: Anthropic Console API, subscription plans via usage credits, or Agent Platform with conditions. Not available on Bedrock, Foundry or Claude Platform on AWS.
- Subscription plans need usage credits turned on. Fast mode always draws from credits, even if you still have plan usage left.
- Console needs a paid organization (the free Evaluation plan is blocked), and Opus 5 needs provisioned access.
- Team and Enterprise need an Owner to enable it (it's off by default).
- It can be blocked by managed `fastMode: false`, by `fastModePerSessionOptIn` (outside interactive terminals), or by an `availableModels` list that excludes the target model. `CLAUDE_CODE_DISABLE_FAST_MODE=1` turns it off completely.

### Agent Platform
Fable 5.2 only, v2.1.322+. The region must be `global`, `us` or `eu` (for example `VERTEX_REGION_CLAUDE_FABLE_5_2=global`). Settings `fastMode` has no effect there. Use `/fast` interactively, or `--model claude-fable-5-2 --settings '{"fastMode": true}'` with `-p`. If refused (403/404), it pauses for 30 minutes.

### Proxies and gateways
The availability check calls `api.anthropic.com` directly and ignores `ANTHROPIC_BASE_URL`. Fixes:
- Network-error message → allow egress to that host, or set `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1`.
- "Currently unavailable" (gateway key or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`) → the same variable.
- False "disabled by your organization" (only `ANTHROPIC_AUTH_TOKEN`, or a TLS-inspecting proxy) → `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1`.

These only affect the client-side check. The API can still refuse.

### Per-session opt-in
`fastModePerSessionOptIn: true` makes every session start with fast mode off, which helps control cost when people run many sessions. Your saved preference is kept.

### Rate limits
Fast mode has its own rate limits. When you hit them it falls back to standard speed, the ↯ icon turns gray, and fast mode comes back after the cooldown. Running out of credits retries at standard speed: interactive sessions turn fast mode off with a notice, while stream-json/SDK runs emit a notification and leave it on.

> **Inconsistencies flagged:** the intro says Fable 5.2 and Opus 5.5 fast mode is generally available and only Opus 5 is a research preview, but the "Research preview" section's general caveats read as if they might apply to the whole feature. Also, the page title mentions "Opus and Fable", yet fast mode on Agent Platform covers Fable 5.2 only.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Fast mode | Speed-prioritized API config of the same model | Same runner, express lane |
| 2 | `/fast` | Command to toggle fast mode | The turbo button |
| 3 | `fastMode` setting | Persists the fast-mode preference | Remembering you like turbo |
| 4 | ↯ icon | Shows fast mode is active (gray = cooldown) | The turbo light |
| 5 | Up to 2.5× faster | Maximum speedup | Two and a half times quicker |
| 6 | Higher per-token price | Pays for speed | Express shipping costs more |
| 7 | Supported models | Fable 5.2, Opus 5.5, Opus 5 | Only some cars have turbo |
| 8 | Research preview | Opus 5 fast mode may change | A test version |
| 9 | Deprecated Opus 4.8 fast | Removed Nov 30, 2026; requests fail | Old turbo got unplugged |
| 10 | Auto switch to Opus | Enabling on an unsupported model moves you to Opus | Switching to a car that has turbo |
| 11 | Cache write cost | Existing context re-billed at fast price on switch | Paying again to move your stuff |
| 12 | Separate caches | Fast and standard don't share a cache | Two different lockers |
| 13 | Flat pricing | Same rate across the 1M window | One price per mile, however far |
| 14 | Usage credits | Paid credits subscription fast mode draws from | A prepaid turbo card |
| 15 | Owner enablement | Team/Enterprise must turn it on | The principal has to say yes |
| 16 | `fastModePerSessionOptIn` | Every session starts with fast off | Turbo resets each morning |
| 17 | `CLAUDE_CODE_DISABLE_FAST_MODE` | Env var that disables it entirely | Removing the turbo button |
| 18 | Availability check | Direct call to `api.anthropic.com` | Asking HQ if turbo is allowed |
| 19 | `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` | Treats a failed check as available | "If you can't call HQ, assume yes" |
| 20 | `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK` | Skips the check entirely | Don't call HQ at all |
| 21 | Fast-mode rate limit | Separate limit; falls back during cooldown | Turbo needs to cool down |
| 22 | Agent Platform region | Must be global/us/eu for Fable 5.2 | Turbo only works on certain roads |
| 23 | Fast mode vs effort | Speed with the same quality vs less thinking | Running faster vs thinking less |
| 24 | Cloud session `/fast on` | Session-only toggle in cloud | Turbo for this trip only |

## Frameworks and mental models

**1. Fast or standard?**

| Situation | Choose |
|---|---|
| Live debugging, rapid iteration | Fast |
| Tight deadline | Fast |
| Long autonomous run | Standard |
| CI / batch | Standard |
| Cost-sensitive | Standard |

**2. Speed levers**
```
Want speed?
 ├─ keep quality, pay more ──> fast mode
 ├─ accept less depth, pay less ──> lower effort
 └─ maximum speed on easy tasks ──> both
```

**3. Cost timing rule**
```
enable at session start  → small cache write
toggle mid-conversation  → whole context re-billed at the new speed's cache
```

**4. Gateway troubleshooting**

| Message | Cause | Fix |
|---|---|---|
| Network connectivity issues | `api.anthropic.com` blocked | Allow egress or `..._NETWORK_ERRORS=1` |
| Currently unavailable | Gateway key / nonessential traffic off | `..._NETWORK_ERRORS=1` |
| Disabled by your organization (false) | Auth-token only / TLS proxy | `..._ORG_CHECK=1` |

**5. Rate-limit lifecycle**
```
fast ON → hit limit → standard speed (↯ gray) → cooldown ends → fast ON again
```

**6. Gates that can block `/fast`**

| Gate | Message hint |
|---|---|
| Org not enabled / managed `fastMode: false` | Disabled by your organization |
| Per-session opt-in outside a terminal | Disabled by your organization |
| Allowlist excludes the target | Not in your organization's allowed models |
| No usage credits | Requires usage credits |
| Unsupported provider | Not available on this provider |

## Short quotes
1. "quality and capabilities stay the same" — *Introduction*
2. "Fast mode usage draws directly from usage credits, even if you have remaining usage on your plan." — *Requirements*
3. "For the best cost efficiency, enable fast mode at the start of a session rather than switching mid-conversation." — *Toggle fast mode*
4. "Fast mode has separate rate limits from standard speed" — *Handle rate limits*
5. "Same model quality, lower latency, higher cost" — *Fast mode vs effort level*

## Q&A
1. **Does fast mode change the model's quality?** No. It's the same model with a faster API configuration.
2. **How much faster is it?** Up to 2.5×.
3. **Which models support it on the Anthropic API?** Fable 5.2, Opus 5.5 and Opus 5.
4. **What happens with Opus 4.8 plus fast mode now?** The API rejects requests. Switch to Opus 5.5 or run `/fast off`.
5. **What does `/fast` do on an unsupported model?** On the Anthropic API it switches you to Opus (5.5 by default).
6. **Why enable it at the start of a session?** Switching re-bills the context as a cache write, and the caches are separate.
7. **What are Opus 5.5's fast rates?** $8 input / $40 output per MTok.
8. **Is fast mode included in subscription limits?** No. It's billed to usage credits only.
9. **Which providers lack fast mode?** Bedrock, Microsoft Foundry and Claude Platform on AWS.
10. **Who enables it for Team/Enterprise?** An Owner, at Organization settings > Claude Code.
11. **How do you make each session start with fast off?** `fastModePerSessionOptIn: true`.
12. **What happens at the fast-mode rate limit?** It falls back to standard, the icon turns gray, and fast mode returns after cooldown.
13. **Why might `/fast` fail behind a gateway?** The availability check goes directly to `api.anthropic.com`, ignoring `ANTHROPIC_BASE_URL`.
14. **Which variable fixes a false "disabled by organization" from a TLS proxy?** `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1`.
15. **How do you use fast mode in `-p` on Agent Platform?** `--model claude-fable-5-2 --settings '{"fastMode": true}'`, with a global/us/eu region.
16. **How do you see fast-mode spend in Console?** On the Usage/Cost pages, group by Speed.

## Flashcards

| Front | Back |
|---|---|
| Toggle command | `/fast` |
| Setting key | `"fastMode": true` |
| Active indicator | ↯ icon |
| Cooldown indicator | Gray ↯ |
| Max speedup | 2.5× |
| Fable 5.2 fast price | $16 / $80 per MTok |
| Opus 5.5 fast price | $8 / $40 per MTok |
| Opus 5 fast price | $10 / $50 per MTok |
| Research-preview model | Opus 5 |
| Opus 4.8 fast removed | Nov 30, 2026 |
| Default fast model (v2.1.280+) | Opus 5.5 |
| Disable fast entirely | `CLAUDE_CODE_DISABLE_FAST_MODE=1` |
| Per-session opt-in key | `fastModePerSessionOptIn` |
| Skip check on network errors | `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1` |
| Skip org check | `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1` |
| Agent Platform region var | `VERTEX_REGION_CLAUDE_FABLE_5_2` |
| Allowed Vertex regions | global, us, eu |
| Cloud session toggle | `/fast on` (session only) |
| Out of credits (interactive) | Fast turned off, retried at standard |
| Turn on credits (Pro/Max) | `/usage-credits` |
| Fast vs low effort | Fast keeps quality; low effort trades it |
| Unsupported providers | Bedrock, Foundry, Claude Platform on AWS |
