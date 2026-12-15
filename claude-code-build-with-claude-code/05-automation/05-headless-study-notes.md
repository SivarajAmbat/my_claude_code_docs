# Run Claude Code Programmatically (Headless) — Study Notes

> **Source:** [Run Claude Code programmatically – Claude Code Docs](https://code.claude.com/docs/en/headless)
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
The Agent SDK offers Claude Code's tools, agent loop and context management as a CLI (`claude -p`) for scripts and CI, or as Python/TypeScript packages. This page covers the CLI. Example: `claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"`.

### Basic usage
`-p`/`--print` makes any command non-interactive. Some flags conflict: `--bg` is rejected; `--cloud` with a task description is rejected. Common companions: `--continue`, `--allowedTools`, `--output-format`. Exit code 0 = success, non-zero = failure. Invalid flags go to stderr before the run; in-run failures (e.g. no auth) print as the result on stdout.

### Bare mode (`--bare`)
Skips auto-discovery of hooks, skills, commands, plugins, MCP servers, auto memory and `CLAUDE.md` for faster startup; still reads settings files. `--add-dir` folders still contribute skills (not commands/agents). **Without** `--bare`, `-p` runs a project's hooks and MCP servers even in an untrusted folder, with no trust dialog — a security consideration. Bare mode auth: `ANTHROPIC_API_KEY` or `apiKeyHelper` in `--settings`; no claude.ai/Console login. Cloud providers use their own credentials. Tools: Bash, read, edit. Load context explicitly with `--append-system-prompt(-file)`, `--settings`, `--mcp-config`, `--agents`, `--plugin-dir`/`--plugin-url`. Hooks never run in bare mode (even via `--settings` or plugins). Also: only CLI-supplied MCP servers, no system reminders, no background tasks (timeouts stop commands). Fully enforced from v2.1.286. Recommended for scripted calls and will become the `-p` default.

### Background tasks at exit
After the turn ends and stdin closes, the run may wait for background work, capped at 10 minutes idle (`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`, 0 = no cap). Main-conversation background commands are waited on until exit/timeout, then Claude takes one more turn (cap doesn't apply). Subagents/workflows wait up to the cap. Monitor watches wait until timeout (default 5 min) or cap. Pending self-paced `/loop` wakeups run to completion past the cap (text prompts only). A "Waiting for background work…" note goes to stderr after 5 s (suppressed when JSON goes to a terminal). Work can stop early if stdout is closed in stream-json input mode or `--max-budget-usd` is reached. Each triggered turn's result prints with text output (v2.1.295+); JSON prints the last.

### Other runtime edge cases
- Long subagent commands: raise `BASH_DEFAULT_TIMEOUT_MS` or the run may exit 0 early.
- MCP background work isn't awaited: remote MCP tasks continue (resume the session to follow); auto-backgrounded MCP call results are lost.
- **SIGTERM** → exit 143, in-progress turn left unfinished with no result; kills Bash process trees, runs SessionEnd hooks only. Use SIGINT or SDK `interrupt()` to end the turn cleanly.
- Deleted working directory: session continues; shell commands fail until it returns.
- Sandboxed commands needing credentials (aws, SSH-signed git) may fail; unattended approval is denied.

### Examples
- **Pipe data:** `cat build-error.txt | claude -p '...' > output.txt`. Stdin cap 10MB (use a file path for bigger). JSON output includes `total_cost_usd` and per-model breakdown (estimates; cumulative on continue).
- **Build script:** a `package.json` script piping `git diff main` into Claude as a typo linter; piping avoids needing Bash permission.
- **Structured output:** `--output-format text|json|stream-json`. `--json-schema` puts schema-conformant data in `structured_output`; invalid schemas error out; `format` isn't enforced; field may be missing if Claude declines — check first. Use `jq` to extract `.result` or `.structured_output`.
- **Streaming:** `stream-json --verbose --include-partial-messages`; filter `stream_event` text deltas with `jq -rj`. Don't stop at the first result message — more turns may follow. Up to 30 s drain on exit.
- **Subagent messages:** carry `parent_tool_use_id` (null for main). Default: tool_use/tool_result blocks; `--forward-subagent-text` or `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` adds text/thinking. Prompt-started forked skills use a `forked-command-` prefix and arrive after finishing. Several version minimums apply.
- **API retries:** `system/api_retry` event with `attempt`, `max_retries`, `retry_delay_ms`, `error_status`, optional `no_response`, `error` category, `uuid`, `session_id`.
- **Session metadata:** `system/init` lists model, tools, MCP servers, plugins and a `capabilities` array for feature detection (ignore unknown values). May be preceded by plugin_install or SessionStart/Setup hook events.
- **CI gates:** fail on non-empty `plugin_errors` or `mcp_server_errors` (skip types like `unknown_type`, `invalid_config`). stderr warnings vanish when captured, so rely on these fields.
- **Plugin installs:** `system/plugin_install` events (started/installed/failed/completed) when `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` is set.
- **Auto-approve:** `--allowedTools "Bash,Read,Edit"`. Unlisted approval-needing calls are denied in Manual mode. `--permission-mode` baselines: `auto` (classifier), `dontAsk` (deny anything that would prompt), `acceptEdits` (file writes + common fs commands).
- **No prompts:** `--permission-prompts none` (v2.1.259+) denies unresolved prompts without waiting for a host; persistent equivalent `permissions.denyInsteadOfPrompting`. Denials appear as `permission_denied` and in `permission_denials`.
- **Commit:** `--allowedTools "Bash(git commit *)"`; the space before `*` matters (otherwise matches `git commit-tree`).
- **Slash commands in `-p`:** user skills work; MCP skills don't; terminal-only commands like `/login` don't; `/model sonnet`, `/config key=value`, `/output-style` work as args.
- **System prompt:** `--append-system-prompt` keeps defaults; `--system-prompt` replaces them.
- **Continue:** `--continue` (latest finished session) or `--resume <session_id or .jsonl path>`; capture `session_id` via `jq`. Works across directories.
- **Compaction:** `-p` and SDK sessions default to an `auto` per-model window.

> **Inconsistency flag:** The page opens mid-sentence in my capture (the product name and some link text were dropped), and several inline values are missing (e.g. which env var resumes an interrupted turn, the Manual-mode condition for v2.1.302). Also, the "bare mode" section implies it's recommended for CI, yet bare mode disables hooks that some CI setups rely on — the page does warn about this.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agent SDK | Claude Code engine for programs | Claude's engine without the car body |
| 2 | Headless / `-p` | Non-interactive run that prints and exits | Leaving Claude a note and getting one back |
| 3 | Exit code | 0 success, non-zero failure | Thumbs up or thumbs down |
| 4 | `--bare` | Skip auto-discovery for speed | Traveling with an empty backpack |
| 5 | Workspace trust gap | Non-bare `-p` runs project hooks/MCP without a trust prompt | Strangers' rules run without asking |
| 6 | `ANTHROPIC_API_KEY` | API key required in bare mode | The key bare mode needs |
| 7 | `apiKeyHelper` | Script that supplies a key via settings | A helper who fetches the key |
| 8 | Explicit context flags | `--settings`, `--mcp-config`, `--agents`, `--plugin-dir` | Packing only what you choose |
| 9 | System reminders | Extra notes Claude Code adds; off in bare | Whispered hints, turned off |
| 10 | Background wait cap | 10 min idle by default | How long Claude waits for slow friends |
| 11 | `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` | Changes the cap (0 = none) | Changing the waiting time |
| 12 | `--max-budget-usd` | Spending limit for a run | Pocket money limit |
| 13 | `BASH_DEFAULT_TIMEOUT_MS` | Default command timeout | How long a chore may take |
| 14 | SIGTERM | Kill signal → exit 143, turn unfinished | Pulling the plug |
| 15 | SIGINT / `interrupt()` | Cleanly ends the turn | Saying "stop, please" |
| 16 | Piping stdin | Feed data into `claude -p` | Pouring juice into the cup |
| 17 | 10MB stdin cap | Max piped input | The cup's size |
| 18 | `total_cost_usd` | Estimated cost in JSON output | The price tag (estimate) |
| 19 | `--output-format` | text, json or stream-json | How you want the answer wrapped |
| 20 | `--json-schema` | Forces output into a schema | A form to fill in |
| 21 | `structured_output` | Field holding schema data | The filled-in form |
| 22 | `--include-partial-messages` | Stream tokens as generated | Hearing words as they're spoken |
| 23 | `parent_tool_use_id` | Links subagent messages to their caller | A family-tree tag |
| 24 | `forked-command-` | ID prefix for prompt-started forked skills | A special name badge |
| 25 | `system/api_retry` | Event describing a retry | "Trying again, attempt 2" |
| 26 | `system/init` | First event with session metadata | The welcome card |
| 27 | `capabilities` array | Feature-detection list | A list of tricks this version knows |
| 28 | `plugin_errors` / `mcp_server_errors` | Load failures to gate CI on | Report card of broken toys |
| 29 | `--allowedTools` | Pre-approve tools/rules | A permission slip |
| 30 | `--permission-mode` | Baseline: auto, dontAsk, acceptEdits | House rules for the whole visit |
| 31 | `--permission-prompts none` | Deny unresolved prompts, don't wait | No one's home to answer, so it's a no |
| 32 | `denyInsteadOfPrompting` | Persistent version in settings | A permanent "no one's home" sign |
| 33 | Rule spacing `Bash(git commit *)` | Space prevents prefix over-match | Leaving a gap so words don't stick together |
| 34 | `--append-system-prompt` vs `--system-prompt` | Add to vs replace default prompt | Adding a note vs rewriting the rulebook |
| 35 | `--continue` / `--resume` | Continue latest or specific session | Picking up yesterday's game |

## Frameworks and mental models

**1. Output format picker**

| Need | Format |
|---|---|
| Human reading | `text` |
| Script parsing one result | `json` (+ `--json-schema`) |
| Live UI / progress | `stream-json --verbose` |

**2. Bare vs default `-p`**

| Aspect | Default `-p` | `--bare` |
|---|---|---|
| Hooks, skills, CLAUDE.md | Auto-loaded | Skipped |
| MCP | Project + config | CLI-supplied only |
| Auth | Subscription login OK | API key / helper |
| Background tasks | Yes | No |

**3. Permission ladder for CI**
```
--allowedTools (specific)  ─> --permission-mode acceptEdits
   ─> auto (classifier)   ─> dontAsk (lock down)
   + --permission-prompts none for no-human runs
```

**4. Ending a run**

| Signal | Effect |
|---|---|
| SIGINT / `interrupt()` | Turn ends cleanly |
| SIGTERM | Exit 143, turn unfinished, SessionEnd hooks |
| Budget cap | Background work stopped |

**5. CI health gate**
```
read system/init ─> plugin_errors non-empty? ─> fail
                 └> mcp_server_errors non-empty? ─> fail
```

**6. Multi-step script**
```
id=$(claude -p "Start" --output-format json | jq -r .session_id)
claude -p "Next" --resume "$id"
```

## Short quotes
1. "Claude Code exits with code 0 on success and a non-zero code when the run fails" — *Basic usage*
2. "You see no workspace trust dialog and no per-server approval prompt." — *Start faster with bare mode*
3. "Piped stdin is capped at 10MB." — *Pipe data through Claude*
4. "Before your script uses structured_output, check that the field is present." — *Get structured output*
5. "The --permission-prompts none flag lasts for one run." — *Turn off permission prompts*

## Q&A
1. **How do you run Claude Code non-interactively?** Add `-p` (`--print`) with a prompt.
2. **How do scripts detect failure?** Non-zero exit code; in-run failures also print as the stdout result.
3. **What does `--bare` skip?** Hooks, skills, commands, plugins, MCP servers, auto memory and CLAUDE.md discovery.
4. **What auth does bare mode use?** `ANTHROPIC_API_KEY` or an `apiKeyHelper`, not your subscription login.
5. **What's the security risk of non-bare `-p`?** Project hooks and MCP servers run even in untrusted folders without prompts.
6. **How long does `-p` wait for background work?** Up to 10 minutes idle by default, with exceptions for main background commands and loop wakeups.
7. **What does SIGTERM do?** Exits 143, leaves the turn unfinished, kills Bash trees, runs SessionEnd hooks.
8. **Max piped input?** 10MB; use a file path for more.
9. **Where does schema output go?** The `structured_output` field of JSON output.
10. **How do you stream tokens?** `--output-format stream-json --verbose --include-partial-messages`.
11. **How do you tell subagent messages apart?** By `parent_tool_use_id`.
12. **How do you fail CI on a broken MCP config?** Check `mcp_server_errors` in `system/init`.
13. **What do the permission modes do?** `auto` uses a classifier, `dontAsk` denies prompts, `acceptEdits` allows file writes and common fs commands.
14. **When to use `--permission-prompts none`?** Unattended runs where no one can answer prompts.
15. **Why the space in `Bash(git commit *)`?** Without it, `git commit-tree` would also match.
16. **How to resume a specific conversation?** Capture `session_id` from JSON and pass `--resume`.
17. **Append vs replace system prompt?** `--append-system-prompt` adds; `--system-prompt` replaces.
18. **Are cost figures exact?** No, they're estimates and may differ from your bill.

## Flashcards

| Front | Back |
|---|---|
| Non-interactive flag | `-p` / `--print` |
| Fast, minimal startup | `--bare` |
| Bare-mode auth | `ANTHROPIC_API_KEY` |
| Output formats | text, json, stream-json |
| Schema flag | `--json-schema` |
| Schema result field | `structured_output` |
| Text result field | `result` |
| Stream tokens | `--include-partial-messages` |
| Stdin cap | 10MB |
| Background wait cap | 10 minutes |
| Cap env var | `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` |
| SIGTERM exit code | 143 |
| Clean stop | SIGINT or `interrupt()` |
| Retry event | `system/api_retry` |
| Metadata event | `system/init` |
| CI gate fields | `plugin_errors`, `mcp_server_errors` |
| Pre-approve tools | `--allowedTools` |
| Lockdown mode | `--permission-mode dontAsk` |
| No-human prompts | `--permission-prompts none` |
| Persistent equivalent | `permissions.denyInsteadOfPrompting` |
| Subagent text forwarding | `--forward-subagent-text` |
| Continue latest | `--continue` |
| Cost field | `total_cost_usd` |
