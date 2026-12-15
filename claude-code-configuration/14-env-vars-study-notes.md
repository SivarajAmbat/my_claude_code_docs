# Environment Variables — Study Notes

> **Source:** [Environment variables – Claude Code Docs](https://code.claude.com/docs/en/env-vars)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail. This is a very long reference; variables are grouped by theme and only the most important are covered.
> ⚠️ **Capture limit:** the fetch was cut at 100,000 characters, ending around `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`. Later variables (e.g. the rest of `CLAUDE_CODE_*` from S onward, `DISABLE_*`, `MAX_THINKING_TOKENS`, `MCP_*`, `OTEL_*`, proxy vars) and the feature-flag section were not read in full; items from them mentioned here come only from cross-references earlier on the page.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What the page covers
Env vars steer model choice, auth, request routing and feature toggles. Many overlap with settings keys or in-session commands. The page explains how to set them, which source wins, the variable list, and which features die when feature-flag fetching is off.

### Set variables in your shell
Set before launching `claude`; lasts for that terminal. Persist via shell profile (`~/.zshrc`), PowerShell `[Environment]::SetEnvironmentVariable(..., "User")`, or CMD `setx`. Verify with `echo $VAR` / `echo $env:VAR` / `echo %VAR%`.

### Set variables in settings files
Put them under the `env` key in a `settings.json`. They apply however `claude` is launched. Saving the file updates a running session (except startup-only features); removal only takes effect next launch. Values are literal — no shell, so `$HOME` isn't expanded; use absolute paths (e.g. for `CLAUDE_CONFIG_DIR`). Scope by file: `~/.claude/settings.json` (you, everywhere), `.claude/settings.json` (team, committed), `.claude/settings.local.json` (you, this project), managed settings (whole org).

### Precedence
- Var vs settings key: differs per key. E.g. `CLAUDE_CODE_AUTO_CONNECT_IDE` is read before `autoConnectIde`.
- Shell vs settings `env`: settings usually wins (it overwrites the inherited value).
- You can't unset in settings, but an empty string (e.g. `"CLAUDE_CODE_USE_VERTEX": ""`) counts as unset for provider selection; subprocesses still see the empty value.
- Between settings files, normal settings precedence applies (managed beats user/project).
- Project/local settings can't set some vars (e.g. `CLAUDE_CONFIG_DIR`, OTel exporters, many screen-reader and auth vars).
- Shell vars are read at startup; settings `env` is reapplied live.

### Value parsing
Numbers accept scientific notation and digit separators (e.g. `64_000`) unless marked "plain digits only"; before v2.1.211 these could silently become tiny values. Booleans: 1/true/yes/on vs 0/false/no/off, any case. A few vars are "set at all = on": `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`, `CLAUDE_CODE_TMUX_TRUECOLOR` — even `0` turns them on.

### Variables by theme (selected)
- **Auth:** `ANTHROPIC_API_KEY` (overrides subscription; interactive asks once), `ANTHROPIC_AUTH_TOKEN` (Bearer), `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`), `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` + `_SCOPES`, `ANTHROPIC_PROFILE`, workload identity federation (`ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_WORKSPACE_ID`), mTLS (`CLAUDE_CODE_CLIENT_CERT`/`_KEY`/`_KEY_PASSPHRASE`).
- **Routing/providers:** `ANTHROPIC_BASE_URL` (proxy/gateway; disables Remote Control for non-Anthropic hosts), Bedrock (`ANTHROPIC_BEDROCK_BASE_URL`, `AWS_BEARER_TOKEN_BEDROCK`, `CLAUDE_CODE_SKIP_BEDROCK_AUTH`), Vertex/Agent Platform (`ANTHROPIC_VERTEX_PROJECT_ID`), Foundry (`ANTHROPIC_FOUNDRY_RESOURCE`/`_BASE_URL`/`_API_KEY`/`_AUTH_TOKEN`), Claude Platform on AWS (`ANTHROPIC_AWS_*`), `ANTHROPIC_CUSTOM_HEADERS`, `ANTHROPIC_BETAS`, `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`.
- **Models:** `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_MODEL` (v2.1.236+), alias pins `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU,FABLE}_MODEL` (+ `_NAME`/`_DESCRIPTION`/`_SUPPORTED_CAPABILITIES`), `ANTHROPIC_CUSTOM_MODEL_OPTION`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_EFFORT_LEVEL` (beats `--effort`, `/effort`), `CLAUDE_CODE_SUBAGENT_EFFORT`. `ANTHROPIC_SMALL_FAST_MODEL` is deprecated.
- **Timeouts & retries:** `API_TIMEOUT_MS` (default 600000; time to response headers), `API_FORCE_IDLE_TIMEOUT`, `CLAUDE_CODE_MAX_RETRIES` (default 10), `CLAUDE_CODE_RETRY_WATCHDOG` (unattended retrying of 429/529), overload backoff vars, `BASH_DEFAULT_TIMEOUT_MS` (120000) / `BASH_MAX_TIMEOUT_MS` (600000), `BASH_MAX_OUTPUT_LENGTH` (30000), `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS`.
- **Context & output:** `CLAUDE_CODE_MAX_OUTPUT_TOKENS`, `CLAUDE_CODE_MAX_CONTEXT_TOKENS`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, `CLAUDE_CODE_DISABLE_1M_CONTEXT`, `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` (25,000), `CLAUDE_CODE_PROMPT_CACHE_TTL` (5m/1h).
- **Feature off-switches:** `CLAUDE_CODE_DISABLE_AUTO_MEMORY`, `_CLAUDE_MDS`, `_FILE_CHECKPOINTING`, `_BACKGROUND_TASKS`, `_AGENT_VIEW`, `_CRON`, `_WEB_FETCH`, `_FAST_MODE`, `_BUNDLED_SKILLS`, `_GIT_INSTRUCTIONS`, `_THINKING`, `_EXPERIMENTAL_BETAS`, `_FEATURE_FLAGS` (old name `DISABLE_GROWTHBOOK`), `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`.
- **Subagents:** `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (≥20), `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (3), `CLAUDE_AUTO_BACKGROUND_TASKS`, `CLAUDE_CODE_FORK_SUBAGENT`, `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS`.
- **MCP:** `CLAUDE_CODE_MCP_ALLOWLIST_ENV`, `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`, `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`, `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`.
- **Shell & terminal UI:** `CLAUDE_CODE_SHELL` (bash/zsh only), `CLAUDE_CODE_SHELL_PREFIX` (wrapper), `CLAUDE_CODE_GIT_BASH_PATH` (Windows), `CLAUDE_CODE_NO_FLICKER` / `_DISABLE_ALTERNATE_SCREEN`, mouse vars, `CLAUDE_CODE_HIDE_CWD`, accessibility vars (`CLAUDE_AX_*`, `CLAUDE_CODE_ACCESSIBILITY`).
- **Set by Claude Code (read-only for you):** `CLAUDECODE`, `CLAUDE_CODE_CHILD_SESSION`, `CLAUDE_CODE_SESSION_ID`, `CLAUDE_CODE_REMOTE`, `CLAUDE_CODE_REMOTE_SESSION_ID`, `CLAUDE_CODE_BRIDGE_SESSION_ID`, messaging socket/token.
- **Safety & launch-env-only:** several rm-guard vars (`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT`, `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS`, …) and `CLAUDE_CODE_RESTRICTED` are ignored in settings `env` — set them in the launching environment.
- **Telemetry:** `CLAUDE_CODE_ENABLE_TELEMETRY` (required before OTel exporters), `CLAUDE_CODE_OTEL_*` timeouts/limits.
- **Removed/no-op:** `CLAUDE_CODE_CONNECT_TIMEOUT_MS`, `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`, `CLAUDE_CODE_ENABLE_AUTO_MODE`, fast-mode override vars.

### Inconsistencies noticed
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=0` still disables traffic — opposite of the general boolean rule (the page does flag this).
- `CLAUDE_AX_PREPARK_MS`: the accessibility page implies it only matters "when you set it", while this page gives a default of 0 (was 50 before v2.1.287). Compatible, but phrased differently.
- Several version numbers are very high (e.g. v2.1.341) — fine for this capture, but check against your installed version.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Environment variable | Named value a process reads at start | A sticky note on Claude's door |
| 2 | Shell export | Var set for one terminal session | A note that lasts until you leave the room |
| 3 | Shell profile | File that sets vars for every new shell | A note glued on permanently |
| 4 | `env` settings key | Vars defined in `settings.json` | Notes in Claude's own notebook |
| 5 | Literal values | Settings `env` isn't shell-expanded | `$HOME` stays the word `$HOME` |
| 6 | Live reapply | Settings `env` changes apply mid-session | Updating the note while Claude reads |
| 7 | Startup-only | Some features read vars only at launch | Rules read once at breakfast |
| 8 | Scope by file | User / project / local / managed | Whose notebook it's in |
| 9 | Settings over shell | `env` block replaces inherited values | The notebook beats the door note |
| 10 | Empty-string override | `""` acts as unset for provider choice | Erasing a note by writing blank |
| 11 | Project-blocked vars | Some vars ignored in project/local | Guests can't change house rules |
| 12 | Launch-env-only vars | Ignored in settings `env` | Must be told in person |
| 13 | Boolean spellings | 1/true/yes/on vs 0/false/no/off | Yes or no, any way you say it |
| 14 | Presence-only vars | Any non-empty value turns on | Just putting the note up counts |
| 15 | Numeric spellings | Sci notation and `_` separators accepted | 64_000 is still sixty-four thousand |
| 16 | `ANTHROPIC_API_KEY` | API key overriding subscription | A key that beats your membership card |
| 17 | `CLAUDE_CODE_OAUTH_TOKEN` | OAuth token for automation | A pass for robots |
| 18 | `ANTHROPIC_BASE_URL` | Route requests via proxy/gateway | Sending letters via another post office |
| 19 | Provider vars | Bedrock / Vertex / Foundry / AWS settings | Choosing which bakery makes your cake |
| 20 | Alias pin vars | `ANTHROPIC_DEFAULT_*_MODEL` map aliases to IDs | "Sonnet" means this exact one |
| 21 | `CLAUDE_CODE_EFFORT_LEVEL` | Effort; beats flag and command | How hard Claude thinks |
| 22 | `API_TIMEOUT_MS` | Time to get response headers | How long to wait for the door to open |
| 23 | Retry watchdog | Keeps retrying capacity errors unattended | Knocking until someone answers |
| 24 | Bash timeouts | Default/max foreground command time | Timer for each chore |
| 25 | Auto-compact vars | When context gets summarized | When to tidy the desk |
| 26 | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Stops updates, telemetry, extras | Turn off the chatter |
| 27 | Feature-flag fetching | Remote flags; off breaks Remote Control | The switchboard upstairs |
| 28 | Subagent limits | Concurrency and depth caps | How many helpers, how many layers |
| 29 | Claude-set vars | `CLAUDECODE`, session IDs in subprocesses | Claude's name badge on its helpers |
| 30 | `CLAUDE_CODE_SHELL_PREFIX` | Wraps spawned commands for audit | A guard who logs every chore |
| 31 | `CLAUDE_CODE_ENABLE_TELEMETRY` | Turns on OpenTelemetry | Switching on the trip recorder |
| 32 | Deprecated/no-op vars | Kept for compatibility only | Old buttons that do nothing |

## Frameworks and mental models

**1. Where to set it**

| Want | Put it in |
|---|---|
| This terminal only | `export` |
| Every shell | shell profile / `setx` |
| Every launch, you | `~/.claude/settings.json` `env` |
| Team | `.claude/settings.json` `env` |
| Whole org | managed settings `env` |

**2. Precedence stack**
```
managed settings env
  ↓ beats
user / project / local settings env
  ↓ beats (usually)
shell-inherited value
(var vs settings KEY: check per key)
```

**3. Boolean rule check**
```
Is it presence-only? (NONESSENTIAL_TRAFFIC, DISABLE_TELEMETRY, ...)
  yes → any non-empty value = ON; unset to turn off
  no  → 1/true/yes/on = ON, 0/false/no/off = OFF
```

**4. Gateway / proxy toolkit**

| Problem | Var |
|---|---|
| Route traffic | `ANTHROPIC_BASE_URL` |
| Gateway rejects betas | `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` |
| Rejects thinking param | `CLAUDE_CODE_DISABLE_THINKING` |
| Wrong context size | `CLAUDE_CODE_MAX_CONTEXT_TOKENS` |
| Show gateway models | `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` |
| Gateway signs requests | `CLAUDE_CODE_SKIP_*_AUTH` |

**5. Unattended / CI kit:** `CLAUDE_CODE_OAUTH_TOKEN` · `CLAUDE_CODE_RETRY_WATCHDOG` · `CLAUDE_CODE_MAX_TURNS` · `CLAUDE_CODE_SKIP_PROMPT_HISTORY` · `CLAUDE_CODE_PLUGIN_PREFER_HTTPS`.

**6. Variable families by prefix**
```
ANTHROPIC_*      → auth, endpoints, models
CLAUDE_CODE_*    → behavior toggles & limits
CLAUDE_AX_*      → screen reader
BASH_*           → shell tool limits
API_*            → request timeouts
```

## Short quotes
1. "Claude Code copies these values into its environment as written." — *Set variables in settings files*
2. "In a settings file you can set a variable but you can't remove one." — *Precedence*
3. "Claude Code reads shell environment variables at startup" — *Precedence*
4. "Setting it to 0 or false still disables this traffic" — *Variables, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`*

## Q&A
1. **How long does a shell-exported var last?** That terminal session.
2. **Where do vars go in settings?** Under the `env` key of a `settings.json`.
3. **Does `$HOME` expand in settings `env`?** No; use absolute paths.
4. **Shell vs settings `env` — which wins?** Usually the settings file.
5. **How do you neutralize a stale exported var from settings?** Set it to `""`.
6. **Do settings `env` edits need a restart?** Usually not; startup-only features and removals do.
7. **Is `64_000` valid?** Yes, read as 64000 (unless plain-digits-only).
8. **Does `DISABLE_TELEMETRY=0` re-enable telemetry?** No; it's presence-only — unset it.
9. **What does `ANTHROPIC_API_KEY` do when you're logged in?** Overrides the subscription (after one-time approval interactively; always with `-p`).
10. **What's `API_TIMEOUT_MS` default?** 600000 ms (10 min), to response headers.
11. **Default Bash command timeout?** 120000 ms; max 600000 ms by default.
12. **How do you keep retrying through outages unattended?** `CLAUDE_CODE_RETRY_WATCHDOG=1`.
13. **What breaks when feature-flag fetching is off?** Remote Control and other flag-dependent features.
14. **How can a script detect it runs under Claude Code?** Check `CLAUDECODE=1` (or `CLAUDE_CODE_CHILD_SESSION`).
15. **Which shells can `CLAUDE_CODE_SHELL` select?** bash or zsh only.
16. **Which vars must be set in the launch environment?** The rm-safety vars, `CLAUDE_CODE_RESTRICTED` and others noted as ignored in settings `env`.
17. **What overrides `--effort`?** `CLAUDE_CODE_EFFORT_LEVEL`.
18. **Default max subagent nesting depth?** 3.

## Flashcards

| Front | Back |
|---|---|
| Settings key for vars | `env` |
| Persist on CMD | `setx VAR "value"` |
| Check on PowerShell | `echo $env:VAR` |
| Effectively unset in settings | `""` |
| Presence-only vars | NONESSENTIAL_TRAFFIC, DISABLE_TELEMETRY, DISABLE_ERROR_REPORTING, TMUX_TRUECOLOR |
| API key header | `X-Api-Key` |
| Bearer token var | `ANTHROPIC_AUTH_TOKEN` |
| Make OAuth token | `claude setup-token` |
| Proxy endpoint | `ANTHROPIC_BASE_URL` |
| Default model for new sessions | `ANTHROPIC_DEFAULT_MODEL` |
| Pin sonnet alias | `ANTHROPIC_DEFAULT_SONNET_MODEL` |
| Subagent model | `CLAUDE_CODE_SUBAGENT_MODEL` |
| API timeout default | 600000 ms |
| Max retries default | 10 |
| Bash output default | 30000 chars |
| File read token cap | 25,000 |
| Prompt cache TTL values | `5m`, `1h` |
| Turn off 1M context | `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` |
| Turn off feature flags | `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` (old `DISABLE_GROWTHBOOK`) |
| Enable OTel | `CLAUDE_CODE_ENABLE_TELEMETRY=1` |
| Concurrent subagents default | at least 20 |
| Windows Git Bash path | `CLAUDE_CODE_GIT_BASH_PATH` |
| Fullscreen renderer | `CLAUDE_CODE_NO_FLICKER=1` |
| Minimal mode | `CLAUDE_CODE_SIMPLE=1` (= `--bare`) |
| Hide path in logo | `CLAUDE_CODE_HIDE_CWD=1` |
| Cloud session flag | `CLAUDE_CODE_REMOTE=true` |
