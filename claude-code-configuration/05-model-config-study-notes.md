# Model Configuration — Study Notes

> **Source:** [Model configuration – Claude Code Docs](https://code.claude.com/docs/en/model-config)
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

### Available models
The `model` setting takes either an alias or a provider-specific name: a full model name on the Anthropic API, an inference profile ARN on Bedrock, a deployment name on Foundry, or a version name on Agent Platform. `ANTHROPIC_BASE_URL` changes where requests go, not which model answers them.

### Model aliases
- `default`: your account's runtime default.
- `best`: same as `opus`.
- `opus`: the recommended starting point for complex work.
- `sonnet`: lighter, well-scoped tasks.
- `haiku`: fast, simple tasks.
- `fable`: the hardest, longest-running tasks.
- `sonnet[1m]` / `opus[1m]`: 1M-token context variants.
- `opusplan`: Opus while planning, Sonnet while executing.

Aliases resolve differently by provider. On the Anthropic API they point to Opus 5.5, Sonnet 5.5 and Haiku 5.5. Bedrock and others lag behind (for example, Sonnet 4.5 and Haiku 4.5 on Bedrock). To pin a version, use the full ID (such as `claude-opus-5-5`) or the `ANTHROPIC_DEFAULT_*_MODEL` variables.

### Fable models
Fable is the most capable family. It works well on long autonomous sessions, investigates before acting, and checks its own work. It is never the default, so you pick it with `/model fable` or `--model fable` (Fable 5.2 needs v2.1.321+). Tips: describe the outcome rather than the steps, give it ambiguous problems, skip the "remember to test" reminders, and hand it big tasks. Depending on your plan it may bill to usage credits, with a consent prompt that times out after 5 minutes in some sessions.

### Setting your model (priority order)
1. `/model` during a session
2. `--model` at startup
3. `ANTHROPIC_MODEL`
4. `model` in settings
5. `ANTHROPIC_DEFAULT_MODEL` (default for new sessions, v2.1.236+)

In the picker, Enter switches and saves as your default, while `s` switches for this session only. Subagents follow the session model unless their definition sets one. Mistyped IDs aren't rejected up front; you get a "did you mean" warning. Resumed sessions keep their saved model, with exceptions such as alias pins or a retired model.

### Restricting models (admins)
- `availableModels`: an allowlist of families, version prefixes or full IDs. It applies to `/model`, flags, env vars, subagents, skills, the advisor, fast mode and more. If an alias's newest version is blocked, Claude Code substitutes the newest permitted version.
- `enforceAvailableModels: true`: also applies the list to the Default option.
- `deniedModels` and `availableModelsMatch: "exact"` (v2.1.283+): hold back specific releases. These are read from managed settings only.
- Enterprise admins can also disable models per organization or role in the claude.ai console. Haiku can't be disabled. They can set an **organization default model**, which can optionally override user choices.
- Delivery differs by surface. Cloud sessions need server-managed settings. Third-party providers need MDM or managed files.

### Default model by account
Opus 5.5 for most plans and providers. Sonnet 5.5 on Microsoft Foundry.

### Fallbacks
- **Availability fallback:** `--fallback-model sonnet,haiku` or the `fallbackModel` array, capped at 3. It lasts for the current turn only and skips models with smaller context during compaction.
- **Content fallback:** Fable, Opus 5.5, Sonnet 5.5 and Opus 5 run safety classifiers. Cyber-flagged requests re-run on Opus 4.8 (or on Sonnet 5 when the refusing model is Sonnet 5.5). Bio-flagged requests re-run on Opus 5, except that Sonnet 5.5 and Opus 5 refuse with no fallback. You can have Claude Code ask you before each switch. Subagents with "Ask each time" fail instead of switching. Security and biology workloads trigger this often, which is expected.

### Effort levels
Effort controls adaptive reasoning. Levels are low, medium, high, xhigh and max (Opus/Sonnet 4.6 have no xhigh). Resolution order: `CLAUDE_CODE_EFFORT_LEVEL` → in-session pick (`/effort`) → `--effort` → settings (`modelSettings`, `effortLevel`) → model default. Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 default to medium, Opus 4.7 to xhigh, and the rest to high. `max` can't be saved in settings. **Ultracode** is a separate Claude Code toggle that orchestrates workflows. `ultrathink` in a prompt gives one turn deeper reasoning (shown in rainbow colors). Phrases like "think hard" are just ordinary text. Organizations can cap effort.

### Thinking
Toggle with `Option+T`/`Alt+T`. Set the default via `/config` (`alwaysThinkingEnabled`). Disable with `MAX_THINKING_TOKENS=0`. You can't turn it off on Opus 5.5, Sonnet 5.5, Haiku 5.5 or Fable.

### Extended context and auto-compaction
Newer models (Fable, Sonnet 5+, Haiku 5.5, Opus 4.7+) have a native 1M window. Opus 4.6 and Sonnet 4.6 need a `[1m]` suffix, with plan-dependent billing. `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` treats them as 200K. The auto-compact default for native-1M models is now about **400K** (compacting at roughly 367K), to keep long sessions cheaper. Opt out with `/autocompact 1m`. Set it per model with `/autocompact`, for all models with `autoCompactWindow`, per launch with `--autocompact`, or via the env var `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (minimum 100K). For gateway or custom IDs, correct the assumed window with `modelOverrides`, a `[1m]` suffix or `CLAUDE_CODE_MAX_CONTEXT_TOKENS`.

### Custom options and pinning
`ANTHROPIC_CUSTOM_MODEL_OPTION` (plus `_NAME` and `_DESCRIPTION`) adds a picker row. On third-party providers, pin each alias with `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU,FABLE}_MODEL`. Companion `_NAME`, `_DESCRIPTION` and `_SUPPORTED_CAPABILITIES` variables (effort, xhigh_effort, max_effort, thinking, adaptive_thinking, interleaved_thinking) describe the pinned model. `modelOverrides` maps Anthropic IDs to ARNs or deployment names. `CLAUDE_CODE_SUBAGENT_MODEL` sets the default model for subagents. Sonnet 4.5 is retiring, so replace it wherever it is configured.

> **Inconsistencies flagged:** (a) The provider alias table shows Bedrock `sonnet` → Sonnet 4.5, while other text says the Sonnet 4.5 fallback on Agent Platform and Foundry only applies before v2.1.332. (b) Several sentences in the fetched copy are cut off (for example around Fable alias resolution and the opusplan allowlist example), so some details could not be confirmed. (c) The "version history" table was empty in the fetch.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Model alias | Short name that resolves to a recommended version | A nickname that always points to the newest kid |
| 2 | `opus` | Default recommendation for complex work | The smart older sibling |
| 3 | `sonnet` | Mid-tier for scoped tasks | The reliable middle child |
| 4 | `haiku` | Fast and cheap for simple tasks | The quick little one |
| 5 | `fable` | Most capable, for long hard tasks | The expert you call for big jobs |
| 6 | `opusplan` | Opus plans, Sonnet executes | The architect draws, the builder builds |
| 7 | `[1m]` suffix | Requests the 1M-token context variant | A bigger backpack |
| 8 | Pinning | Fixing an alias to a specific version | Gluing the nickname to one kid |
| 9 | `ANTHROPIC_MODEL` | Env var for the session model | A sticky note saying which helper to use |
| 10 | `ANTHROPIC_DEFAULT_MODEL` | Lowest-priority default for new sessions | The backup choice |
| 11 | `/model` picker | Switch model; Enter saves, `s` this session only | The helper menu |
| 12 | `availableModels` | Admin allowlist of models | The approved helpers list |
| 13 | `enforceAvailableModels` | Applies the allowlist to Default too | No sneaking in through the default door |
| 14 | `deniedModels` | Blocks specific models | The "not allowed" list |
| 15 | `availableModelsMatch: "exact"` | Each ID permits only that version | Only this exact kid, not younger siblings |
| 16 | Organization default model | Admin-set Default for members | The class's assigned helper |
| 17 | Fallback chain | Models tried when the primary is unavailable | Backup players |
| 18 | Content fallback | Re-run on another model after a safety flag | A different teacher answers tricky subjects |
| 19 | Effort level | How much the model reasons per step | How hard to think |
| 20 | `ultrathink` | Keyword for one turn of deeper reasoning | "Think really hard this once!" |
| 21 | Ultracode | Setting that plans a workflow per task | Making a plan for every chore |
| 22 | Adaptive reasoning | Model decides when and how much to think | Thinking only when needed |
| 23 | Extended thinking toggle | `Alt/Option+T`, `MAX_THINKING_TOKENS=0` | The think-out-loud switch |
| 24 | Context window | Max tokens the model can see | How much fits on the desk |
| 25 | Auto-compact window | Fill level at which the conversation is summarized | When to clean up the desk |
| 26 | `/autocompact` | Sets the compaction window per model | Choosing when to tidy |
| 27 | `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | Declares the real window for unknown IDs | Telling Claude how big the desk really is |
| 28 | `modelOverrides` | Maps Anthropic IDs to provider IDs | A translation dictionary |
| 29 | `_SUPPORTED_CAPABILITIES` | Declares what a pinned model can do | A skills badge for the helper |
| 30 | `CLAUDE_CODE_SUBAGENT_MODEL` | Default model for subagents | Which helper the little helpers use |
| 31 | Usage credits | Billing beyond the plan's included usage | Extra tokens bought separately |
| 32 | Retirement warning | Notice when a model is going away | "This toy is being discontinued" |

## Frameworks and mental models

**1. Model selection priority**
```
/model (in session)  >  --model  >  ANTHROPIC_MODEL  >  settings "model"  >  ANTHROPIC_DEFAULT_MODEL  >  org/account default
```

**2. Which alias for which job**

| Job | Alias |
|---|---|
| Quick, simple | `haiku` |
| Scoped feature | `sonnet` |
| Most coding | `opus` |
| Huge, ambiguous, multi-hour | `fable` |
| Plan big, build cheap | `opusplan` |

**3. Admin control stack**

| Key | Effect |
|---|---|
| `model` | Initial pick only |
| `availableModels` | What users can switch to |
| `enforceAvailableModels` | Also limits Default |
| `deniedModels` / `availableModelsMatch` | Hold back specific releases |
| `ANTHROPIC_DEFAULT_*_MODEL` | What aliases mean |

**4. Effort resolution**
```
CLAUDE_CODE_EFFORT_LEVEL → /effort pick → --effort → settings → model default
```

**5. Effort picker guide**

| Level | Use when |
|---|---|
| low | Brainstorming, renames |
| medium | Clear-scope features (default on newest models) |
| high | Bug fixes, edge cases |
| xhigh | Deeper reasoning |
| max | Hard solo problems; may overthink |

**6. Content fallback map**

| Refusing model | Cyber → | Bio → |
|---|---|---|
| Fable / Opus 5.5 | Opus 4.8 | Opus 5 |
| Sonnet 5.5 | Sonnet 5 | Refusal |
| Opus 5 | Opus 4.8 | Refusal |

**7. Auto-compaction knobs**
```
CLAUDE_CODE_AUTO_COMPACT_WINDOW (wins) > --autocompact > /autocompact (per model) > autoCompactWindow > default (~400K for 1M models)
```

## Short quotes
1. "ANTHROPIC_BASE_URL changes where requests are sent, not which model answers them." — *Available models*
2. "No Fable model is the account-type default on any plan or provider." — *Model aliases*
3. "setting is an initial selection, not enforcement." — *Control the model users run on* (the setting is `model`)
4. "max may show diminishing returns and is prone to overthinking, so test before adopting it broadly" — *Choose an effort level*
5. "This is expected routing for these domains, not an account flag." — *Security research and biology workloads*

## Q&A
1. **What is the recommended starting alias for most coding?** `opus`.
2. **How do you switch model for this session only from the picker?** Press `s` on the row.
3. **Which has higher priority, `ANTHROPIC_MODEL` or the settings `model`?** `ANTHROPIC_MODEL`.
4. **What does `opusplan` do?** Uses Opus in plan mode and Sonnet for execution.
5. **How do you pin an alias to a version on Bedrock?** Set `ANTHROPIC_DEFAULT_OPUS_MODEL` (and so on) to the provider ID or ARN.
6. **Does `model` in managed settings stop users switching?** No. Use `availableModels` (plus `enforceAvailableModels`).
7. **What happens if an allowlist blocks the newest Opus but permits an older one?** The alias resolves to the newest permitted Opus, with a notice.
8. **Where can `deniedModels` be set?** Managed settings only.
9. **How many fallback models are honored?** Up to 3.
10. **Why might the first request of a session trigger content fallback?** It carries workspace context (CLAUDE.md, git status) that may contain security or biology material.
11. **What is the default effort on Opus 5.5?** medium.
12. **How do you get one deep-reasoning turn without changing effort?** Put `ultrathink` in the prompt.
13. **Can you turn thinking off on Sonnet 5.5?** No. Lower the effort instead, or pick a model ID that allows it.
14. **What is the new default auto-compact point on native-1M models?** About 400K tokens (compacting near 367K).
15. **How do you use the full 1M again?** `/autocompact 1m`.
16. **A gateway ID gets the wrong context assumption. What are the fixes?** `claude update`, `modelOverrides`, a `[1m]` suffix, or `CLAUDE_CODE_MAX_CONTEXT_TOKENS`.
17. **How do you add a custom picker entry?** `ANTHROPIC_CUSTOM_MODEL_OPTION` with optional `_NAME` and `_DESCRIPTION`.
18. **Which Enterprise model can't be disabled?** Haiku.

## Flashcards

| Front | Back |
|---|---|
| Switch model in session | `/model <alias>` |
| Model at launch | `claude --model opus` |
| Alias equal to `opus` | `best` |
| Hybrid alias | `opusplan` |
| 1M variant suffix | `[1m]` |
| Allowlist key | `availableModels` |
| Allowlist also covers Default | `enforceAvailableModels: true` |
| Block a release | `deniedModels` |
| Fallback flag | `--fallback-model sonnet,haiku` |
| Fallback settings key | `fallbackModel` |
| Effort env var | `CLAUDE_CODE_EFFORT_LEVEL` |
| Effort command | `/effort` |
| Clear saved effort | `/effort auto` |
| One-turn deep reasoning | `ultrathink` |
| Thinking toggle | `Alt+T` / `Option+T` |
| Disable thinking via env | `MAX_THINKING_TOKENS=0` |
| Disable 1M context | `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` |
| Set compaction window | `/autocompact 500k` |
| Compaction env var | `CLAUDE_CODE_AUTO_COMPACT_WINDOW` |
| Min compaction window | 100K tokens |
| Unknown ID window | `CLAUDE_CODE_MAX_CONTEXT_TOKENS` |
| Map IDs to ARNs | `modelOverrides` |
| Subagent default model | `CLAUDE_CODE_SUBAGENT_MODEL` |
| Default model on Foundry | Sonnet 5.5 |
| Opus 4.7 default effort | xhigh |
| Check current model | `/status` or status line |
