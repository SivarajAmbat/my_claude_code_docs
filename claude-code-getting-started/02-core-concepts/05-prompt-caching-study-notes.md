# How Claude Code Uses Prompt Caching — Study Notes

> **Source:** [How Claude Code uses prompt caching – Claude Code Docs](https://code.claude.com/docs/en/prompt-caching)
> **Captured:** 2026-12-13
> **Note:** These are my own study notes, paraphrased. They do not copy the original page. Check the source for the authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Why caching matters
The model keeps no memory between API calls, so each turn Claude Code sends the whole context again. Prompt caching lets the API reuse the unchanged start of that request. Reused tokens are billed at a cheaper cached rate, and only the new tail is fully processed. Claude Code manages caching for you, but some actions break the cache and make the next turn slower and more expensive.

### How the cache is organized
- Caching matches the **prefix** (the start of the request) exactly. Change anything in the prefix and everything after it is recomputed. Nothing is cached per file or per segment.
- Claude Code orders each request from most stable to least stable: **system prompt** (instructions plus tool definitions) → **project context** (CLAUDE.md, auto memory, unscoped rules) → **conversation**.
- The **model** and, on most models, the **effort level** each have their own cache. On API key or subscription auth, newer models (Fable 5.1+, Opus 5.5, Sonnet 5.5, Haiku 5.5) keep the cache when effort changes.
- Tip: pick the model and effort at the start, and run `/compact` only at natural breaks.

### Where the cache lives
It lives on the server: Anthropic for an API key, subscription or Claude Platform on AWS; the cloud provider for Bedrock or Google Cloud's Agent Platform; and for Foundry it depends on the deployment. With a gateway or a custom `ANTHROPIC_BASE_URL`, it depends on how the gateway treats `cache_control` markers:
- If it passes them through, caching works normally.
- If it rejects them with a 400 error, Claude Code moves the marker to the last message.
- If it silently strips them, the whole history is billed uncached on every turn.

### Actions that invalidate the cache
Switching models (including `opusplan` plan toggles, and skills or commands that set a model), changing effort level, toggling fast mode, connecting or removing MCP servers when tools are loaded upfront, plugins that add MCP or code-intelligence tools, denying a whole tool when tool search is off, compaction, piling up images (the oldest are dropped in batches), and upgrading Claude Code.
- **MCP detail:** with tool search on (the default), the tool list stays frozen from the first request. Late servers arrive as deferred tools. The advisor tool sits after the cache breakpoint, so toggling it is safe.
- **Plugins:** skills, commands, agents, hooks, monitors and themes are appended, so the cache is kept. If a reload would force a full re-read, `/reload-plugins` warns you; `--force` applies it anyway.
- **Compaction:** the summary request reuses the warm cache, so a mid-session `/compact` is cheap. After an idle period longer than the TTL it is expensive. `/rewind` returns to a prefix that is already cached.

### Actions that keep the cache
Editing repo files, editing CLAUDE.md mid-session (the change is not picked up until `/clear` or `/compact`), changing permission mode (except with `opusplan`), changing output style (sent as a message from v2.1.251), invoking skills and commands, `/recap`, `/rewind`, spawning subagents, and `/fork`.

### Cache lifetime (TTL)
Every cache hit resets the timer. There are two TTLs: 5 minutes and 1 hour (1 hour has a higher cache-write cost). Requests fall into two buckets: the **main conversation** and **everything else** (subagents, compaction, titles and so on). By default, only a subscription within plan usage gets 1 hour for the main conversation. You can override with `promptCacheTtl` / `CLAUDE_CODE_PROMPT_CACHE_TTL` and `subagentPromptCacheTtl` / `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL`. Precedence runs: `FORCE_PROMPT_CACHING_5M` → bucket env var → setting → subagent frontmatter → `ENABLE_PROMPT_CACHING_1H` → default.

### Cache scope
In practice the cache is scoped to one machine and one directory, because the prompt embeds memory paths, the working directory, the OS and a git snapshot. Parallel sessions in the same directory can share a cache.

### Checking performance
Compare `cache_read_input_tokens` with `cache_creation_input_tokens`. Use `/usage` (the Prompt cache (main) line, which can name the likely cause of a miss), status line scripts, OpenTelemetry, or the cache clock in VS Code.

### Subagents, forks and disabling
A subagent builds its own cache and gets the 5-minute TTL by default. A fork inherits the parent's prefix, so it reads the parent's cache. The `DISABLE_PROMPT_CACHING*` variables turn caching off, but only for debugging.

> ⚠️ **Source inconsistency flagged:** in the disable section, the sentence about the Sonnet and Opus variables looks garbled. The two variable names run together, and both are described as applying to the "opus alias". Most likely, `_SONNET` applies to the sonnet alias.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Prompt caching | API reuse of previously processed request prefixes | Not re-reading the book from page 1 every time |
| 2 | Prefix | The leading part of a request that is matched against the cache | The pages you've already read |
| 3 | Exact match | Any change in the prefix recomputes all later content | One wrong word and you start over from there |
| 4 | System prompt layer | Core instructions and tool definitions; the most stable layer | The rulebook |
| 5 | Project context layer | CLAUDE.md, auto memory, unscoped rules | The note on the fridge |
| 6 | Conversation layer | Messages and tool results; grows every turn | Today's chat |
| 7 | Per-model cache | Each model keeps a separate cache | Each friend has their own memory |
| 8 | Effort-level cache | On most models, a new effort level means a new cache | Changing how hard you think means starting fresh |
| 9 | Cache hit rate | Share of input tokens served from cache | How often you skip re-reading |
| 10 | `cache_control` marker | Tag that tells the API what to cache | A bookmark |
| 11 | LLM gateway | Proxy between Claude Code and the API; may alter markers | A mail sorter who might lose your bookmarks |
| 12 | Cache invalidation | A change that forces reprocessing | Spilling juice on the book |
| 13 | `opusplan` | Opus in plan mode, Sonnet when executing; each toggle switches model | Two drivers swapping seats |
| 14 | Fast mode cache | Fast and standard speeds keep separate caches | Two separate notebooks |
| 15 | Tool search / deferred tools | MCP tools load on demand; the tool list stays fixed | Toys kept in a box until asked for |
| 16 | Advisor tool | Sits after the cache breakpoint, so toggling it is cache-safe | A sticky note added at the end |
| 17 | `/reload-plugins --force` | Applies a plugin reload even if it will cause a full re-read | "Yes, I know it's slow, do it" |
| 18 | `/compact` | Replaces history with a summary; rebuilds the conversation cache | Squishing the diary into one page |
| 19 | `/rewind` | Truncates back to an earlier, already-cached turn | Going back to a saved game |
| 20 | `/recap` | Shows a summary without replacing history | Telling the story without rewriting it |
| 21 | Image eviction | The oldest images or PDFs are dropped in batches when limits are hit | Clearing old photos off the fridge |
| 22 | TTL | How long an idle cache survives (5 min or 1 h) | How long the ice cream stays frozen |
| 23 | Request buckets | Main conversation vs everything else | Your desk vs the helpers' desks |
| 24 | `promptCacheTtl` | Setting for the main conversation's TTL | A timer knob for your desk |
| 25 | `subagentPromptCacheTtl` | TTL setting for the "everything else" bucket | A timer knob for the helpers |
| 26 | `FORCE_PROMPT_CACHING_5M` | Forces 5 minutes for both buckets; highest precedence | Boss says "5 minutes, period" |
| 27 | `ENABLE_PROMPT_CACHING_1H` | Requests 1 hour for both buckets | Ask for a longer timer |
| 28 | Cache scope | Effectively per machine and directory | Each room has its own shelf |
| 29 | `cache_read_input_tokens` | Tokens served from cache at the cheap rate | Pages you skipped |
| 30 | `cache_creation_input_tokens` | Tokens written to the cache at the write rate | New pages bookmarked |
| 31 | `/usage` Prompt cache line | Shows session hit ratio, misses, warmth and likely miss cause | A report card for caching |
| 32 | Subagent cache | A separate prefix; builds its own cache | A helper with their own notebook |
| 33 | Fork | Inherits the parent's prefix, so it reads the parent's cache | A twin sharing your notebook |
| 34 | `DISABLE_PROMPT_CACHING` | Env var that turns caching off (for debugging) | Turning off the freezer to test it |
| 35 | `DISABLE_AUTOUPDATER` | Controls when upgrades, and the cache rebuild they cause, happen | Choosing when to get new shoes |

## Frameworks and mental models

**1. The layer stack (most stable on top)**
```
[ System prompt + tools ]  ← changes rarely (tool set changes)
[ Project context       ]  ← session start, /clear, /compact
[ Conversation          ]  ← every turn (appended)
A change at layer N rebuilds layer N and everything below it.
```

**2. Break vs keep**

| Breaks the cache | Keeps the cache |
|---|---|
| Model or effort switch, fast mode toggle | Editing repo files or CLAUDE.md |
| MCP tool set change (tools loaded upfront) | Permission mode change (not opusplan) |
| `/compact`, image eviction | Skills, commands, output style |
| Upgrade, denying a bare tool (no tool search) | `/recap`, `/rewind`, subagents, `/fork` |

**3. Gateway marker handling**

| Gateway behavior | Result |
|---|---|
| Passes markers through | Normal caching |
| Rejects with 400 | Marker moved to last message; system block uncached |
| Strips silently | Whole history uncached on every turn ⚠️ |

**4. TTL precedence ladder**
```
FORCE_PROMPT_CACHING_5M → bucket env var → bucket setting
 → subagent frontmatter cacheTtl → ENABLE_PROMPT_CACHING_1H → default
```

**5. Default TTL matrix**

| Bucket | Subscription (within plan) | API key / cloud / overage |
|---|---|---|
| Main conversation | 1 h | 5 min |
| Everything else | 5 min (some helpers 1 h) | 5 min |

**6. Compact vs rewind decision**
```
Want to keep the gist, drop detail? → /compact at a natural break (while the cache is warm)
Want to abandon a wrong path?       → /rewind (reuses the cached prefix)
Just want a reminder?               → /recap (cache untouched)
```

## Short quotes
1. "The match is exact, so a change anywhere in the prefix recomputes everything after it." — *How the cache is organized*
2. "Each model has its own cache." — *Switching models*
3. "For normal use, leave caching enabled." — *Disable prompt caching*
4. "In Claude Code, the cache is effectively scoped to one machine and directory." — *Cache scope*
5. "A high read-to-creation ratio means caching is working well." — *Check cache performance*

## Q&A
1. **Why does Claude Code resend the whole history?** The model keeps no state between requests.
2. **What does the cache match on?** An exact prefix of the request.
3. **Why does a system prompt change hurt most?** Everything after it sits behind a new prefix, so the whole request is recomputed.
4. **Does switching models reuse the cache?** No. Each model has its own cache.
5. **When does `/model` ask you to confirm?** When the cache is still warm and the new model didn't produce the last response.
6. **How should you handle fast mode?** Turn it on at the start of a session. The first toggle bills the conversation so far as uncached.
7. **Why doesn't connecting an MCP server usually break the cache?** Tool search defers MCP tools and freezes the tool list from the first request.
8. **Which plugin components are always cache-safe?** Skills, commands, agents, hooks, monitors and themes.
9. **Why is `/compact` after a long break costly?** The cache has expired, so the summary request reprocesses the full history uncached.
10. **What is cheaper than compaction for abandoning a path?** `/rewind`, because it goes back to an already-cached prefix.
11. **Does editing CLAUDE.md mid-session break the cache?** No. It stays in memory until `/clear` or `/compact`.
12. **What are the two TTL buckets?** The main conversation, and everything else (subagents, compaction, titles and so on).
13. **How do you get a 1-hour TTL with an API key?** Set `promptCacheTtl` (or `CLAUDE_CODE_PROMPT_CACHE_TTL`).
14. **What has the highest TTL precedence?** `FORCE_PROMPT_CACHING_5M=1`.
15. **How can you verify which TTL was used?** Run `claude -p "hello" --output-format json` and check the `ephemeral_1h_input_tokens` / `ephemeral_5m_input_tokens` counts.
16. **Do two sessions in different directories share a cache?** No. Their prefixes differ.
17. **Does a subagent read the parent's cache?** No, but a fork does.
18. **What do many screenshots do to the cache?** The oldest images are dropped in batches, so you get one slower turn per batch.

## Flashcards

| Front | Back |
|---|---|
| Cache matching unit | Exact request prefix |
| Request layer order | System prompt → project context → conversation |
| Effect of a model switch | Full cache miss |
| Newer models that keep the cache on effort change | Fable 5.1+, Opus 5.5, Sonnet 5.5, Haiku 5.5 (API key or subscription) |
| Gateway that strips markers | Every turn billed uncached |
| `opusplan` plan toggle | Counts as a model switch |
| Default MCP behavior | Tool search defers tools; list frozen |
| Plugin reload override | `/reload-plugins --force` |
| Cheap way to abandon a path | `/rewind` |
| Summary without replacing history | `/recap` |
| Two TTLs | 5 minutes and 1 hour |
| Main conversation TTL setting | `promptCacheTtl` |
| Subagent TTL setting | `subagentPromptCacheTtl` |
| Force 5-minute TTL | `FORCE_PROMPT_CACHING_5M=1` |
| Request 1-hour TTL everywhere | `ENABLE_PROMPT_CACHING_1H=1` |
| Cache written field | `cache_creation_input_tokens` |
| Cache read field | `cache_read_input_tokens` |
| Per-session cache stats | `/usage` → Prompt cache (main) |
| Cache scope in practice | One machine and one directory |
| Fork vs subagent | Fork reads the parent's cache; a subagent does not |
| Disable caching for all models | `DISABLE_PROMPT_CACHING` |
| Control upgrade timing | `DISABLE_AUTOUPDATER=1` |
