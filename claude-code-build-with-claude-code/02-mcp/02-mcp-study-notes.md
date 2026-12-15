# Connect Claude Code to tools via MCP — Study Notes

> **Source:** [Connect Claude Code to tools via MCP – Claude Code Docs](https://code.claude.com/docs/en/mcp)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source caveat:** The fetched page text had gaps (some sentences cut mid-way, e.g. around status markers, the stdio env-var note and the channels section). Where details looked incomplete, these notes stay general. Version numbers quoted below come from the page as captured and may change.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Why MCP
The Model Context Protocol (MCP) is an open standard that lets Claude Code talk to outside tools, databases and APIs. Rule of thumb: if you keep pasting data from another system (issue tracker, dashboard) into chat, connect that system as a server instead. Examples: build a feature from a Jira ticket, check Sentry/Statsig usage, query Postgres, update templates from Figma, draft Gmail messages, or react to pushed events (channels).

### Finding or building servers
Reviewed connectors live in the Anthropic Directory and work with Claude Code. To scaffold your own, install the `mcp-server-dev` plugin from `claude-plugins-official` and run `/mcp-server-dev:build-mcp-server`. If the marketplace or plugin isn't found, add or refresh the marketplace and retry.

### Installing servers — four transports
- **HTTP (recommended for remote):** `claude mcp add --transport http <name> <url>`, optional `--header`.
- **SSE (legacy remote):** Claude Code now tries HTTP first and falls back to SSE automatically on newer versions; or force `--transport sse`.
- **stdio (local process):** `claude mcp add <name> -- <command> [args]`. The `--` separates Claude's flags from the server's command. Put another option between `--env` and the name, or the name is parsed as an env pair.
- **WebSocket:** added via `claude mcp add-json` with `"type":"ws"`; suits servers that push events. Prefer HTTP for request/response servers (HTTP supports OAuth).
- Shutdown: on macOS/Linux, stdio servers get SIGINT → SIGTERM → SIGKILL in quick succession; on Windows stdin is closed then the process tree ended.

### Using instructions written for other clients
Look at what the instructions give you: a URL (remote → `--transport http`), a launch command such as `npx` (local stdio → put after `--`), or an `mcpServers` JSON block (pass the inner entry to `add-json`). Fix entries that have a `url` but no `type`, and names with characters other than letters, digits, `-` and `_`.

### Managing servers
`claude mcp list`, `claude mcp get <name>`, `claude mcp remove <name>`, and `/mcp` inside a session. Removing a remote server deletes locally stored OAuth tokens but doesn't revoke them at the issuer. Status markers show things like pending approval (project `.mcp.json` servers), rejected, disabled for this project, or blocked by policy. `disabledMcpServers` is an opt-out list; `enabledMcpServers` turns on default-off built-ins such as computer-use.

### Connection behaviour
- Tools from a still-connecting server: Claude waits (inside ToolSearch by default, or via `WaitForMcpServers` without tool search).
- Discovery cache: tool lists can load from a cache and the server connects on first use.
- Mid-session drops of remote servers: up to five reconnect attempts with doubling backoff; failed first HTTP/SSE connections retry up to three times on transient errors.
- stdio crashes: interactive sessions mark them failed (Reconnect in `/mcp`); `claude -p` and SDK sessions restart them on the next tool call.
- A newer "v2" client runtime negotiates a newer protocol revision and is stricter with OAuth (HTTPS token endpoints, issuer checks).

### Timeouts and long work
`MCP_TIMEOUT` = startup timeout. Per-server `timeout` field (ms) overrides `MCP_TOOL_TIMEOUT`. Idle limit via `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`. Long calls can auto-move to the background (`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`, `0` turns it off).

### MCP tasks
Servers that support tasks can answer a long call with a task handle (`resultType: "task"`, `taskId`, `status`, timestamps, optional `pollIntervalMs`). Claude Code polls with `tasks/get` and hands the result to Claude when done. Exiting doesn't cancel a remote task; resuming the same session interactively picks it up again. Server authors should keep results for at least an hour and pick poll intervals of ~2 s (short jobs) to 10–30 s (long jobs).

### Plugins, scopes and precedence
Plugins can ship servers in `.mcp.json` or inline in `plugin.json`, using `${CLAUDE_PLUGIN_ROOT}`; they start automatically when the plugin is enabled. Three scopes: **local** (default, private, this project), **project** (`.mcp.json`, shared via git, needs approval), **user** (all your projects). On conflict, one whole entry wins (no merging): local > project > user > plugin > claude.ai connectors. Config supports `${VAR}` and `${VAR:-default}` expansion.

### Authentication
OAuth 2.0 via `/mcp` or `claude mcp login <name>` (add `--no-browser` if needed). `--callback-port` fixes the redirect port. For servers without dynamic client registration, register an app and pass `--client-id` / `--client-secret` (secret stored in keychain, settable only when adding). You can override metadata discovery (`authServerMetadataUrl`), request specific `scopes`, or compute headers with a `headersHelper` script (must print JSON, 10-second limit).

### Other features
- `claude mcp add-json` and `claude mcp add-from-claude-desktop` (macOS/WSL).
- claude.ai connectors appear in Claude Code; `claude mcp add --web <name> <url>` adds one from the terminal. Turn them off with `disableClaudeAiConnectors` or `ENABLE_CLAUDEAI_MCP_SERVERS=false`.
- `claude mcp serve` runs Claude Code itself as a stdio MCP server (use full path if `claude` isn't on PATH, or you get `spawn claude ENOENT`).
- Output limits: `MAX_MCP_OUTPUT_TOKENS`; servers can set `_meta` hints such as `anthropic/maxResultSizeChars`.
- Elicitation: servers can ask you for input mid-task (form mode or URL mode).
- Resources: reference with `@server:protocol://path`.
- MCP prompts become slash commands like `/mcp__github__list_prs`.
- MCP-served skills can be controlled with `Skill(...)` permission rules.
- Tool search: tools are deferred and loaded on demand; tune with `ENABLE_TOOL_SEARCH` (`true`, `auto`, `auto:N`, `false`) or `alwaysLoad`.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | MCP | Open protocol connecting AI apps to external tools and data | A universal plug for Claude's gadgets |
| 2 | MCP server | Program exposing tools/resources/prompts over MCP | A shop Claude can order from |
| 3 | HTTP transport | Recommended remote transport | A phone line to a far-away shop |
| 4 | SSE transport | Older remote streaming transport; auto-fallback | The old phone line, still works |
| 5 | stdio transport | Local server run as a child process | A helper living in your house |
| 6 | WebSocket (`ws`) | Persistent two-way connection for push events | A walkie-talkie that stays on |
| 7 | `--` separator | Splits Claude's flags from the server command | A fence: Claude's stuff left, server's stuff right |
| 8 | `claude mcp add-json` | Add a server from a JSON entry | Handing over a filled-in form |
| 9 | Local scope | Default; private, current project, in `~/.claude.json` | Your secret toy box in one room |
| 10 | Project scope | Shared via `.mcp.json` in the repo | The class toy box everyone shares |
| 11 | User scope | Yours across all projects | A backpack you take everywhere |
| 12 | Precedence | One whole entry wins: local > project > user > plugin > connectors | The closest grown-up's rule counts |
| 13 | Project approval | `.mcp.json` servers need your OK first | Checking a new friend before they come in |
| 14 | `disabledMcpServers` | Opt-out list of servers not to connect | A "not today" list |
| 15 | `enabledMcpServers` | Opt-in list for default-off built-ins | A "yes please" list |
| 16 | Env var expansion | `${VAR}` and `${VAR:-default}` in config | Blanks filled in at the last minute |
| 17 | OAuth 2.0 sign-in | Browser login via `/mcp` or `claude mcp login` | Showing your ID card at the door |
| 18 | `--callback-port` | Fixed port for the OAuth redirect | Always using the same mailbox |
| 19 | Pre-configured credentials | `--client-id`/`--client-secret` when no dynamic registration | Bringing your own membership card |
| 20 | `headersHelper` | Script that prints auth headers as JSON | A machine that prints a fresh ticket each time |
| 21 | Discovery cache | Saved tool list so startup doesn't wait | Remembering the menu from last time |
| 22 | Auto reconnection | Backoff retries after drops | Calling back if the line goes dead |
| 23 | Tool timeouts | `MCP_TIMEOUT`, `MCP_TOOL_TIMEOUT`, per-server `timeout` | A kitchen timer for each job |
| 24 | MCP tasks | Long calls answered with a pollable task handle | A ticket number at the bakery |
| 25 | `pollIntervalMs` | How often Claude Code checks a task | How often you peek at the oven |
| 26 | Channels | Servers that push messages into a session | A doorbell for Claude |
| 27 | Plugin MCP servers | Servers bundled with plugins, auto-started | Batteries included in the toy |
| 28 | `${CLAUDE_PLUGIN_ROOT}` | Path to the plugin's install folder | "Where my toy box is" |
| 29 | claude.ai connectors | Servers added on claude.ai that sync into Claude Code | Toys from your online account |
| 30 | `claude mcp serve` | Run Claude Code as an MCP server | Claude becomes the shop |
| 31 | Elicitation | Server asks you for input via form or URL | The shop asks you a question |
| 32 | MCP resources | Data referenced with `@server:...` | Pointing at a book on the shop shelf |
| 33 | MCP prompts | Server prompts exposed as `/mcp__server__prompt` | Ready-made recipe cards |
| 34 | Tool search | Defer tool definitions; load on demand | Keep the toys in the box until needed |
| 35 | `alwaysLoad` | Force a server's/tool's tools to load upfront | Favourite toy always on the table |
| 36 | `MAX_MCP_OUTPUT_TOKENS` | Cap on tool output size | A limit on how long the answer can be |

## Frameworks and mental models

**1. Pick a transport**

| Your server… | Use |
|---|---|
| Is remote, request/response | `--transport http` |
| Only offers an SSE endpoint | HTTP (auto-fallback) or `--transport sse` |
| Runs on your machine (npx, uvx, binary) | stdio with `--` |
| Is remote and pushes events | `add-json` with `"type":"ws"` |

**2. Read foreign setup instructions**
```
Instructions give a…
 ├─ URL ─────────────> claude mcp add --transport http <name> <url>
 ├─ launch command ──> claude mcp add <name> --env K=V -- <command>
 └─ mcpServers JSON ─> claude mcp add-json <name> '<inner entry>'
                        (add "type" if url-only; fix bad names)
```

**3. Scope chooser**

| Question | Scope |
|---|---|
| Just me, just this repo, maybe secrets? | local |
| Whole team should get it? | project (`.mcp.json`) |
| Me, everywhere? | user |

**4. Precedence ladder (no field merging)**
```
local  >  project  >  user  >  plugin  >  claude.ai connectors
(in -p, SDK and VS Code sessions, connectors outrank plugins)
```

**5. Auth decision tree**
```
Server needs auth?
 ├─ OAuth w/ dynamic registration ──> /mcp or claude mcp login
 ├─ OAuth, no dynamic registration ─> register app → --client-id/--client-secret
 ├─ Static token ───────────────────> --header "Authorization: Bearer …"
 └─ Rotating token ─────────────────> headersHelper script
```

**6. Failure handling by session type (stdio)**

| Session | Process dies mid-session | First connect fails |
|---|---|---|
| Interactive | Failed → Reconnect in `/mcp` | Failed → Reconnect |
| `claude -p` | Restarted on next tool call | Run continues without tools |
| Agent SDK | Restarted on next tool call | Your code can reconnect |

**7. Tool search setting (`ENABLE_TOOL_SEARCH`)**

| Value | Effect |
|---|---|
| unset / `true` | Defer MCP tools, load on demand |
| `auto` / `auto:N` | Load upfront until tools exceed 10% / N% of context |
| `false` | Load everything upfront |

## Short quotes
1. "HTTP servers are the recommended option for connecting to remote MCP servers." — *Option 1: Add a remote HTTP server*
2. "Everything after `--` is passed to the server untouched." — *Option 3: Add a local stdio server*
3. "The entire server entry from that source is used; fields are not merged across scopes." — *Scope hierarchy and precedence*
4. "Claude Code supports OAuth 2.0 for secure connections." — *Authenticate with remote MCP servers*

## Q&A
1. **When should you connect an MCP server?** When you keep copying data from another tool into chat.
2. **Which transport is recommended for remote servers?** HTTP.
3. **What does `--` do in `claude mcp add`?** Ends Claude's options; everything after is the server command and its args.
4. **Why can't the server name follow `--env` directly?** `--env` takes several pairs and would treat the name as one; put another flag in between.
5. **What's the default scope and where is it stored?** Local, in `~/.claude.json` under the project path.
6. **How do you share a server with your team?** Use `--scope project`, which writes `.mcp.json` to commit.
7. **If a server is defined at local and user scope, which wins?** Local, and its whole entry is used.
8. **How do you sign in to an OAuth server?** Run `/mcp` in a session or `claude mcp login <name>` in the shell.
9. **What if the server doesn't support dynamic client registration?** Register an OAuth app and pass `--client-id`, `--client-secret` and usually `--callback-port`.
10. **Does `claude mcp remove` revoke OAuth tokens?** No, it deletes them locally only.
11. **What must a `headersHelper` output?** A JSON object of string headers on stdout, within 10 seconds.
12. **How do you fix a JSON entry with `url` but no `type`?** Add `"type": "http"`, `"sse"` or `"ws"`; otherwise it's treated as stdio.
13. **How do you set an MCP startup timeout?** `MCP_TIMEOUT` (ms), e.g. `MCP_TIMEOUT=10000 claude`.
14. **What happens to a remote MCP task when you exit?** It isn't cancelled; resume the same session interactively to collect the result.
15. **How do you expose Claude Code to another MCP client?** `claude mcp serve`, configured as a stdio server.
16. **How do you reference an MCP resource in a prompt?** `@server:protocol://path`, e.g. `@github:issue://123`.
17. **What does tool search do?** Keeps MCP tool definitions out of context until Claude needs them.
18. **How do you turn off claude.ai connectors?** `disableClaudeAiConnectors: true` in settings or `ENABLE_CLAUDEAI_MCP_SERVERS=false`.

## Flashcards

| Front | Back |
|---|---|
| Add remote HTTP server | `claude mcp add --transport http <name> <url>` |
| Add stdio server | `claude mcp add <name> -- <command> [args]` |
| Add WebSocket server | `claude mcp add-json <name> '{"type":"ws",...}'` |
| List servers | `claude mcp list` |
| Server details | `claude mcp get <name>` |
| Remove server | `claude mcp remove <name>` |
| In-session MCP panel | `/mcp` |
| Shell OAuth login | `claude mcp login <name>` (`--no-browser`) |
| Project-shared config file | `.mcp.json` |
| Local/user config file | `~/.claude.json` |
| Scope flag values | `local`, `project`, `user` |
| Precedence order | local > project > user > plugin > connectors |
| Env default syntax | `${VAR:-default}` |
| Startup timeout var | `MCP_TIMEOUT` |
| Tool call timeout var | `MCP_TOOL_TIMEOUT` (per-server `timeout` overrides) |
| Output cap var | `MAX_MCP_OUTPUT_TOKENS` |
| Fixed OAuth redirect port | `--callback-port` |
| Dynamic auth headers | `headersHelper` |
| Import from Claude Desktop | `claude mcp add-from-claude-desktop` |
| Run Claude as MCP server | `claude mcp serve` |
| Plugin path placeholder | `${CLAUDE_PLUGIN_ROOT}` |
| MCP prompt command form | `/mcp__<server>__<prompt>` |
| Resource mention form | `@server:protocol://path` |
| Tool search variable | `ENABLE_TOOL_SEARCH` |
| Disable connectors setting | `disableClaudeAiConnectors` |
| Add claude.ai connector from terminal | `claude mcp add --web <name> <url>` |
