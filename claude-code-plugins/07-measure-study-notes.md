# Measure plugin cost and usage — Study Notes

> **Source:** [Measure plugin cost and usage – Claude Code Docs](https://code.claude.com/docs/en/plugins/measure)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)
7. [Source inconsistencies flagged](#source-inconsistencies-flagged)

## Summary

### Why this page exists
Each enabled plugin puts the names and descriptions of its skills, agents and commands into Claude's context in every session. That costs tokens even when nothing from the plugin runs. The page is for plugin authors and maintainers. It covers how to see that cost, how to cut it, and how to tell whether people still use the plugin. Evals (for behavior) and trimming your own session's context are covered on other pages.

### Measure what a plugin costs
Run `claude plugin details <name>` in your **shell**, not inside a session. The plugin must be loaded: installed, in a skills directory, or passed with `--plugin-dir` in the same command (e.g. `claude --plugin-dir ./formatter plugin details formatter`). The output has three parts:
- **Component inventory** — what was found. Commands are counted under Skills. Hooks and MCP servers are listed but get no cost estimate. For MCP tool cost, run `/context` in a session and check the MCP tools category.
- **Always-on** — tokens added to *every* session by names and descriptions. This is the number to shrink.
- **Per-component** — each skill, agent or command split into an always-on share and an on-invoke cost (the body that loads only when it runs).
Numbers are estimates.

### Lower the always-on figure
The figure counts each component's name plus its description / `when_to_use` frontmatter. To cut it, shorten descriptions, or split a big plugin so users install only what they need. Watch out: the description is also what Claude matches requests against. Trimming it too much can stop a skill triggering, so re-check triggering with evals. Users (not maintainers) can only disable or uninstall.

### Cost shown before install
Plugins in the official marketplace show a **Context cost** section in the `/plugin` details pane, with "Every turn:" and "When invoked:" lines. "Every turn" is highlighted at 2,000 tokens or more. Plugins in your own marketplace don't get this section.

### Check whether a plugin is used
Claude Code doesn't send usage data back to the plugin author. Usage stays on each user's machine. What you can learn depends on who you are:
- **Org admin** — OpenTelemetry events and the Analytics API (fleet view).
- **Teammates you can ask** — they can check `/plugin`, `/skill-doctor`, `/doctor` and `/usage` on their own machine.
- **Neither** — you get no signal from Claude Code. (Plugins in Anthropic's directory have their own usage view on claude.com.)

Per-user signals:
- **`/plugin` "Not used recently"** — an enabled marketplace plugin moves under this header after at least 14 days *and* 10 sessions unused. A last-used time is also shown. The header never appears for `--plugin-dir` or skills-directory plugins, managed or seed-directory plugins, or plugins with a theme, output style, monitor or workflow. An LSP server counts as used when it delivers diagnostics or navigation answers. An org setting can hide both the header and the time.
- **`/skill-doctor`** — cost and use per skill. It flags skills that are listed but never invoked. In interactive mode it opens in the `/plugin` Stats tab.
- **`/doctor`** — lists user-installed skills, MCP servers and plugins, and recommends disabling unused ones.
- **`/usage`** — on Pro, Max, Ultra, Team or Enterprise, shows usage share by skill, subagent, plugin and MCP server.

### Measure across a fleet
There are two sources: **OpenTelemetry** (exported to your own backend once you configure an exporter) or the **Analytics API** (from Anthropic's records, no exporter needed).
- Events: `claude_code.plugin_installed` (one per install), `claude_code.plugin_loaded` (one per enabled plugin at session start), `claude_code.skill_activated` (with `plugin.name` / `marketplace.name`), `claude_code.hook_plugin_metrics` (official-marketplace hooks only). The cost counter also carries plugin attributes when the active skill or subagent belongs to a plugin.
- **Redaction:** official-marketplace names are sent as-is. All others, including your org's own marketplace, are redacted by default. Loaded events and the cost counter say `third-party`. Installed and activated events leave the name out, and the skill name becomes `custom_skill`. Set `OTEL_LOG_TOOL_DETAILS=1` on exporting machines to get real names. The cost counter's marketplace name stays absent even then. `plugin_id_hash` lets you count distinct third-party plugins.
- **Analytics API (Enterprise):** `GET /v1/organizations/analytics/plugins` gives per-plugin, per-day install and invocation counts across Claude Code and Cowork. You can group by user, RBAC group or product. It needs an API key with `read:analytics`, created by a Primary Owner. Unnamed activity is grouped into a single third-party bucket.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Context cost | Tokens a plugin adds to Claude's context | How much room the plugin's sticky notes take on Claude's desk |
| 2 | Always-on cost | Tokens from names and descriptions in every session | A backpack you carry even if you never open it |
| 3 | On-invoke cost | Tokens from a component body when it runs | Opening the lunchbox only when you're hungry |
| 4 | `claude plugin details` | Shell command that prints inventory and token estimates | Asking the toy box what's inside and how heavy it is |
| 5 | Loaded plugin | Installed, in a skills dir, or passed via `--plugin-dir` | The toy has to be in the room to weigh it |
| 6 | `--plugin-dir` | Load a plugin from a local folder for this command | Bringing a toy from your own shelf |
| 7 | Component inventory | List of skills, agents, hooks, MCP and LSP servers found | The list of pieces in a LEGO set |
| 8 | Commands counted as skills | Commands appear in the Skills count | Calling a hammer a tool too |
| 9 | Harness-only hook | Hook that costs no model context | A helper who works backstage |
| 10 | MCP tool cost | Not counted by details; check `/context` | Weigh this bag separately |
| 11 | `/context` | In-session view of context usage by category | Peeking at what's on Claude's desk |
| 12 | Description / `when_to_use` | Frontmatter counted in always-on cost; also used for triggering | The name tag that tells Claude when to call you |
| 13 | Trigger risk | Short descriptions may stop a skill being chosen | Too small a sign and nobody finds the shop |
| 14 | Splitting a plugin | Break a big plugin into smaller installable ones | Selling crayons separately, not just the giant box |
| 15 | Context cost section | Pre-install cost display for official marketplace plugins | A price tag on the shelf |
| 16 | 2,000-token highlight | Every-turn line highlighted at or above 2k | A red sticker on heavy items |
| 17 | No author telemetry | Usage isn't reported to plugin authors | The toy maker can't see who plays with it |
| 18 | Not used recently | `/plugin` header after 14 days and 10 sessions idle | Toys gathering dust go to the back |
| 19 | Exemptions | Dev, managed, seed and theme/style/monitor/workflow plugins never flagged | Some toys are always "in use" |
| 20 | `/skill-doctor` | Report of skill cost and invocations; flags never-run skills | A check-up for each skill |
| 21 | `/doctor` | Health check that recommends disabling unused items | The doctor says "you don't need this" |
| 22 | `/usage` | Share of usage by skill, subagent, plugin, MCP server | A pie chart of who ate the cake |
| 23 | OpenTelemetry events | Exported telemetry for fleet-wide questions | Every classroom sends a report to the principal |
| 24 | `plugin_installed` | Event per install | "A new toy arrived" |
| 25 | `plugin_loaded` | Event per enabled plugin at session start | "This toy is out today" |
| 26 | `skill_activated` | Event when a skill runs, with plugin attribution | "Someone played with this piece" |
| 27 | `hook_plugin_metrics` | Hook metrics, official-marketplace plugins only | Only certified toys send play reports |
| 28 | Cost counter attributes | Plugin names on API spend metric | Labeling who spent the pocket money |
| 29 | Redaction | Non-official plugin names hidden by default | Writing "a friend" instead of a name |
| 30 | `OTEL_LOG_TOOL_DETAILS=1` | Env var to export real names | Permission to say names out loud |
| 31 | `plugin_id_hash` | Stable hashed id to count distinct plugins | A secret code number per toy |
| 32 | Analytics API | Enterprise endpoint for plugin installs and invocations | Asking head office for the totals |
| 33 | `read:analytics` scope | API key permission needed for analytics | The key to the records room |

## Frameworks and mental models

**1. Cost anatomy**
```
Plugin cost
├── Always-on (every session): names + descriptions  ← reduce this
├── On-invoke (per use): skill/agent body
├── MCP tools: not in details → check /context
└── Hooks: harness-only, no model context
```

**2. Who can learn what**

| Your role | Usage signal |
|---|---|
| Org admin | OpenTelemetry + Analytics API |
| Teammate you can ask | Their `/plugin`, `/skill-doctor`, `/doctor`, `/usage` |
| Anyone else | None from Claude Code |

**3. Reduction loop**
```
details → find biggest always-on row → shorten description / split
   ↑                                                   ↓
   └──────── run trigger evals to confirm still fires ←┘
```

**4. Fleet question → event**

| Question | Signal |
|---|---|
| Installed where? | `plugin_installed` |
| Active in how many sessions? | `plugin_loaded` |
| Which skills fire? | `skill_activated` |
| Hook output? | `hook_plugin_metrics` (official only) |
| API spend? | cost counter + plugin attrs |

**5. Name visibility**

| Plugin origin | Default | With `OTEL_LOG_TOOL_DETAILS=1` |
|---|---|---|
| Official marketplace | Real names | Real names |
| Anything else | `third-party` or omitted | Real names (cost counter's marketplace still absent) |

**6. "Not used recently" gate:** idle ≥ 14 days **AND** ≥ 10 sessions **AND** not exempt **AND** not hidden by org policy.

## Short quotes
1. "those tokens count against the user's usage whether or not the plugin gets used" — *intro*
2. "This is the number every user carries, and the one to reduce." — *Measure what a plugin costs*
3. "Claude Code doesn't report a plugin's usage back to its author." — *Check whether a plugin is used*
4. "Token counts are estimates and may differ from actual usage." — *Measure what a plugin costs (sample output)*

## Q&A
1. **Why does an unused plugin still cost tokens?** Its component names and descriptions are loaded into every session where it's enabled.
2. **Where do you run `claude plugin details`?** In your shell, not at the Claude Code prompt.
3. **How do you measure a plugin that isn't installed?** Pass it with `--plugin-dir` in the same command.
4. **Which output number matters most?** The always-on figure.
5. **What's on-invoke cost?** The body tokens that load each time a skill or agent runs.
6. **Why doesn't details count MCP tools?** Their schemas are resolved at runtime. Use `/context` instead.
7. **Two ways to cut always-on cost?** Shorter descriptions, or split the plugin.
8. **What's the risk of shorter descriptions?** The skill may stop triggering. Check with evals.
9. **When does the Every turn line get highlighted?** At 2,000 tokens or more, for official marketplace plugins.
10. **Do private marketplace plugins show a Context cost?** No.
11. **When is a plugin listed as Not used recently?** After at least 14 days and 10 sessions without use.
12. **Name two cases never marked unused.** `--plugin-dir` plugins, and plugins with a theme, output style, monitor or workflow.
13. **What does `/skill-doctor` flag?** Skills that are listed but never invoked.
14. **Which plans show usage shares in `/usage`?** Pro, Max, Ultra, Team and Enterprise.
15. **How does an admin get real third-party plugin names in OTel?** Set `OTEL_LOG_TOOL_DETAILS=1` on exporting machines.
16. **How can you count distinct third-party plugins without names?** Use `plugin_id_hash`.
17. **What's the Analytics API endpoint and requirement?** `GET /v1/organizations/analytics/plugins`. Enterprise plan, key with `read:analytics`.
18. **Which event only covers official-marketplace plugins?** `claude_code.hook_plugin_metrics`.

## Flashcards

| Front | Back |
|---|---|
| Show plugin cost | `claude plugin details <name>` (shell) |
| Measure local plugin | `claude --plugin-dir ./dir plugin details <name>` |
| Always-on | Names + descriptions, every session |
| On-invoke | Body loaded when the component runs |
| MCP tool cost | `/context` → MCP tools |
| Hook cost | None in model context |
| Commands counted under | Skills |
| Reduce always-on | Shorten descriptions; split plugin |
| Highlight threshold | 2,000 tokens every turn |
| Unused threshold | 14 days and 10 sessions |
| Find never-run skills | `/skill-doctor` |
| Recommends disabling unused | `/doctor` |
| Usage share by plugin | `/usage` |
| Install event | `claude_code.plugin_installed` |
| Session-start event | `claude_code.plugin_loaded` |
| Skill run event | `claude_code.skill_activated` |
| Unredact names | `OTEL_LOG_TOOL_DETAILS=1` |
| Default third-party label | `third-party` / `custom_skill` |
| Count distinct plugins | `plugin_id_hash` |
| Analytics endpoint | `GET /v1/organizations/analytics/plugins` |
| Analytics scope | `read:analytics` (Enterprise) |

## Source inconsistencies flagged
- The example describes the plugin as having "two skills, a command", but the inventory shows `Skills (3)`. This is consistent once you know commands are counted as skills, but it reads as a mismatch at first.
- The per-component rows (~40 + ~50 + ~40 + <20) add up to roughly 130–150, against an always-on total of ~146. That's fine as rounding, but you can't check it exactly.
- Several sentences in the fetched text have missing link text (e.g. "an administrator ... covers", "The plugin's ... decides which"), so some cross-references are unclear.
