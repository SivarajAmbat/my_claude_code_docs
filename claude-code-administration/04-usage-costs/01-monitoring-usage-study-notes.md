# Monitoring (OpenTelemetry) — Study Notes

> **Source:** [Monitoring – Claude Code Docs](https://code.claude.com/docs/en/monitoring-usage)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> ⚠️ **Coverage note:** The page is very long (over 100k characters). The fetch was cut off partway through the event reference (at the internal error event), so later sections may be missing here.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Purpose
Claude Code can export telemetry through OpenTelemetry (OTel) so an org can track usage, cost and tool activity. Metrics go out as time series, events go out through the logs protocol, and traces are an optional beta.

### Quick start
Set `CLAUDE_CODE_ENABLE_TELEMETRY=1`. Then pick exporters (`OTEL_METRICS_EXPORTER`: otlp/prometheus/console/none, `OTEL_LOGS_EXPORTER`: otlp/console/none), set the protocol and endpoint, add auth headers if needed, and run `claude`. Metrics export every 60 s by default and logs every 5 s. Shorten the intervals only while debugging. To verify, look for the `claude_code.session.count` metric, or the `claude_code.user_prompt` event for a logs-only setup. If nothing shows up, run `claude --debug-file <path>`. `[3P telemetry]` lines are your exporters. `[Anthropic telemetry]` lines are not your problem.

### Administrator configuration
- An OTLP endpoint set in the **Enterprise Admin Console** (Telemetry & updates) overrides local endpoint, protocol and gRPC certificate variables for terminal sessions. `/status` (v2.1.331+) shows a Telemetry row for those sessions.
- Otherwise, push the variables through the managed settings `env` block.
- The Cowork OTel form in the admin console applies to Cowork only.
- Repository `.claude/settings.json` and `settings.local.json` **can't** turn telemetry on or choose a destination. A repo can only switch a signal off by setting its exporter to `none`, unless a higher source sets it.
- `OTEL_*` variables are **not** passed to subprocesses (Bash tool, hooks, MCP servers, language servers).

### How managed settings lock the destination
When managed settings set an `OTEL_EXPORTER_OTLP_*` variable, Claude Code drops conflicting developer-set variables at startup:
- Generic endpoint → removes all developer per-signal endpoints
- Protocol → removes developer per-signal protocols
- Headers / client key / cert → removes developer per-signal versions **and** all developer endpoints
- Exporter selectors follow normal precedence, so lock them too if needed
- `BETA_TRACING_ENDPOINT` is removed whenever managed settings decide the logs or traces destination

This changes where data goes, not what is collected. Desktop and self-hosted runner launchers pin destinations the same way (v2.1.251+).

### Configuration variables
- Per-signal endpoint and protocol variables override the generic ones. Per-signal headers merge with generic headers.
- Content gates are all off by default: `OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_ASSISTANT_RESPONSES` (falls back to the prompt flag), `OTEL_LOG_TOOL_DETAILS`, `OTEL_LOG_TOOL_CONTENT`, `OTEL_LOG_RAW_API_BODIES` (`1` or `file:<dir>`), `OTEL_LOG_MANAGED_SETTINGS`.
- The content limit is `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` (default about 60 KB).
- Metrics temporality defaults to **delta**. Set it to `cumulative` if your backend needs that.
- The headers helper refreshes every 29 minutes by default.

### mTLS
- HTTP protocols: `CLAUDE_CODE_CLIENT_CERT` / `CLAUDE_CODE_CLIENT_KEY` (plus an optional passphrase), with the CA trusted through `NODE_EXTRA_CA_CERTS`.
- gRPC: `OTEL_EXPORTER_OTLP_CLIENT_KEY` / `_CLIENT_CERTIFICATE`, with the CA set through `OTEL_EXPORTER_OTLP_CERTIFICATE`.
- The admin-console collector always uses the HTTP-style variables.

### Cardinality control
`OTEL_METRICS_INCLUDE_*` toggles control which attributes are attached:
- On by default: session ID, account UUID, resource attributes.
- Off by default: version, entrypoint, repository.

Fewer attributes means cheaper storage but less detail.

### Machine identity
`OTEL_RESOURCE_INCLUDE_HOST=1` (v2.1.326+) adds `host.name` and `host.id` to the resource block. They are not added to datapoints. Project or local settings can't set it, and Claude Code reads it once at startup. Desktop doesn't pass it from the shell profile. Anthropic-hosted cloud sessions don't get it. A `console` exporter also blocks it.

### Traces (beta)
Turn on tracing with `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` plus `OTEL_TRACES_EXPORTER`. Span hierarchy:
- Root: `claude_code.interaction`
- Children: `llm_request`, `hook` (detailed beta only) and `tool`
- Under `tool`: `tool.blocked_on_user` and `tool.execution`

Subagent spans nest under the parent's tool span. Trace context is propagated through `TRACEPARENT` to Bash and PowerShell subprocesses, and through a `traceparent` header to the Anthropic API and HTTP MCP (only when `ANTHROPIC_BASE_URL` is unset or points at Anthropic, unless `CLAUDE_CODE_PROPAGATE_TRACEPARENT=1`). SDK and `-p` sessions accept an inbound `TRACEPARENT`. Interactive sessions ignore it. Detailed beta tracing (`ENABLE_BETA_TRACING_DETAILED` + `BETA_TRACING_ENDPOINT`) is high-volume and meant for debugging only.

### Dynamic headers
`otelHeadersHelper` points at a script that prints JSON headers. It works for HTTP protocols only. If the helper fails, nothing is exported, and you see the failure in a warning, `/status`, the debug log or stderr.

### Multi-team attributes
`OTEL_RESOURCE_ATTRIBUTES="department=…,team.id=…"` tags every datapoint and event. The format is strict: no spaces, comma-separated, and anything else must be percent-encoded (`=` becomes `%3D`). Quoting does not escape spaces. Built-in keys win over custom ones, except `client.platform` and `vcs.*`.

### Desktop SSH, cloud sessions and Claude Tag
- **Desktop SSH:** set variables on the remote machine in managed settings. Login-shell profiles aren't read.
- **Cloud and Claude Tag sessions:** configure through server-managed settings (these don't reach Claude Tag) or the environment's own variables (these do reach Claude Tag, but never put credentials there). Allowlist the collector domain and start a new session after changes. Filter on `ccr.session.id`. `app.entrypoint=claude-in-slack` marks Claude Tag.

### Metrics
`session.count`, `lines_of_code.count`, `pull_request.count`, `commit.count`, `cost.usage` (USD), `token.usage`, `code_edit_tool.decision`, `active_time.total` (s). All carry the `claude_code.` prefix. Cost and token metrics are attributed by model, query_source, speed, effort, agent, skill, plugin and MCP, and names are redacted unless `OTEL_LOG_TOOL_DETAILS=1`.

### Events
Main events: `user_prompt`, `assistant_response`, `tool_result`, `api_request`, `api_error`, `api_refusal`, `api_request_body` / `api_response_body`, `tool_decision`, `permission_mode_changed`, `auth`, `mcp_server_connection`, `internal_error`. Correlate them with `prompt.id`, `event.sequence` (counted per process), `message.uuid`, `request_id` and `client_request_id`. Joins to transcripts are version-specific.

> ⚠️ **Source flags:** (1) The `safety_event` section still documents attributes, but the page also says v2.1.312+ no longer sends it. Treat that section as historical. (2) Several sentences in the captured text are clipped or missing link targets (for example in the tool_decision source list). (3) Version numbers such as v2.1.3xx and model names like "claude-sonnet-5" are as captured and may change.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | OpenTelemetry | Open standard for metrics, logs, traces | A universal walkie-talkie language for apps |
| 2 | `CLAUDE_CODE_ENABLE_TELEMETRY` | Master switch, must be `1` | The main power button |
| 3 | Exporter | Where a signal goes: otlp, prometheus, console, none | Which mailbox you post to |
| 4 | OTLP endpoint | Collector URL | The post office address |
| 5 | Protocol | grpc, http/protobuf, http/json | Which kind of envelope |
| 6 | Per-signal override | Metrics/logs/traces-specific variables beat generic ones | A special address just for one letter type |
| 7 | Export interval | Metrics 60 s, logs 5 s by default | How often the mail truck comes |
| 8 | Admin Console endpoint | Console-set collector overrides local variables | Head office decides the address |
| 9 | Managed settings `env` | Admin-pushed environment variables | Rules taped up by the principal |
| 10 | Destination lock | Managed endpoint/creds remove developer overrides | Kids can't reroute the school bus |
| 11 | Repo settings ignored | Project files can't enable or redirect telemetry | Visitors can't change the house rules |
| 12 | No subprocess inheritance | `OTEL_*` not passed to Bash, hooks, MCP | Kids don't get the parent's mailbox key |
| 13 | Content gates | `OTEL_LOG_*` flags that reveal text | Lids on jars of private stuff |
| 14 | Raw API bodies | Full request/response JSON, inline or to files | Photocopying every letter |
| 15 | Content limit | About 60 KB max per content attribute | Only so much fits in the envelope |
| 16 | Temporality | delta (default) vs cumulative | "Since last time" vs "total so far" |
| 17 | mTLS | Client certs for the collector | Showing ID at the door |
| 18 | Cardinality | Number of distinct attribute combinations | How many labels on your jars |
| 19 | `OTEL_RESOURCE_INCLUDE_HOST` | Adds `host.name` / `host.id` | Writing the house name on the letter |
| 20 | Resource vs datapoint attributes | Block-level vs per-point labels | Envelope label vs a note inside |
| 21 | Traces (beta) | Spans linking prompt → API → tools | A breadcrumb trail of one request |
| 22 | `claude_code.interaction` | Root span per turn | The trunk of the tree |
| 23 | `TRACEPARENT` | W3C trace context passed to children | A family name tag passed down |
| 24 | Detailed beta tracing | High-volume debug spans with content | Recording everything, debug only |
| 25 | `otelHeadersHelper` | Script that emits auth headers, refreshed every 29 min | A machine that prints fresh passes |
| 26 | `OTEL_RESOURCE_ATTRIBUTES` | Custom key=value tags such as team or cost center | Name stickers for each team |
| 27 | Percent-encoding | Escaping disallowed characters, such as `%20` for a space | Secret code for tricky letters |
| 28 | `ccr.session.id` | Cloud session identifier | Ticket number for cloud runs |
| 29 | `app.entrypoint` | How a session was launched | Which door you came in |
| 30 | `claude_code.cost.usage` | Session cost metric in USD | The price tag counter |
| 31 | `claude_code.token.usage` | Tokens by type: input/output/cacheRead/cacheCreation | Counting words eaten |
| 32 | `active_time.total` | Active seconds, user vs cli | The stopwatch that pauses when idle |
| 33 | `prompt.id` | Links all events from one prompt | A thread tying the beads together |
| 34 | `event.sequence` | Per-process event counter | Numbering the pages |
| 35 | `tool_decision` event | Accept/reject plus source | Who said yes or no to a tool |
| 36 | `api_refusal` event | Logged on `stop_reason: refusal` | Noting when Claude said no |
| 37 | Name redaction | Custom/third-party names shown as placeholders | Blurring faces in a photo |

## Frameworks and mental models

**1. Signal pipeline**
```
Claude Code ──metrics──> OTEL_METRICS_EXPORTER ─┐
            ──events───> OTEL_LOGS_EXPORTER ────┼──> OTLP endpoint / Prometheus / console
            ──spans────> OTEL_TRACES_EXPORTER ──┘   (beta, needs ENHANCED_TELEMETRY_BETA)
```

**2. Who decides the destination (strongest first)**

| Source | Effect |
|---|---|
| Enterprise Admin Console endpoint | Overrides everything for terminal sessions |
| Managed settings OTLP vars | Remove conflicting developer vars |
| Launcher env (Desktop / runner) | Pins like managed settings |
| User settings / shell | Normal precedence |
| Repo settings | Ignored, except setting an exporter to `none` |

**3. Privacy dial (all off by default)**

| Flag | Reveals |
|---|---|
| `OTEL_LOG_USER_PROMPTS` | Prompt text |
| `OTEL_LOG_ASSISTANT_RESPONSES` | Response text |
| `OTEL_LOG_TOOL_DETAILS` | Commands, file paths, MCP/skill names |
| `OTEL_LOG_TOOL_CONTENT` | Tool outputs (in traces) |
| `OTEL_LOG_RAW_API_BODIES` | Entire API payloads (superset of the above) |

**4. Span tree**
```
claude_code.interaction
├─ llm_request
├─ hook (detailed beta)
└─ tool
   ├─ tool.blocked_on_user
   ├─ tool.execution
   └─ subagent spans
```

**5. mTLS by protocol**

| Protocol | Client cert | CA trust |
|---|---|---|
| http/* | `CLAUDE_CODE_CLIENT_CERT/KEY` | `NODE_EXTRA_CA_CERTS` |
| grpc | `OTEL_EXPORTER_OTLP_CLIENT_KEY/CERTIFICATE` | `OTEL_EXPORTER_OTLP_CERTIFICATE` |

**6. Troubleshooting "nothing arrives"**
1. Check `claude_code.session.count` or the `user_prompt` event
2. Run `claude --debug-file <path>` and look for `[3P telemetry]` errors
3. Run `/status` to see ignored variables and the Telemetry row
4. Make sure variables aren't only in project settings
5. For cloud sessions, check the collector domain is allowlisted, then start a new session

## Short quotes
1. "Claude Code doesn't pass OTEL_* environment variables to the subprocesses it spawns" — *Administrator configuration*
2. "This removal behavior changes where telemetry is delivered, not what Claude Code collects." — *How managed settings lock the OTLP destination*
3. "Wrapping values in quotes doesn't escape spaces." — *Multi-team organization support*
4. "Set ENABLE_BETA_TRACING_DETAILED only for debugging, not in production." — *claude_code.hook*
5. "Lower cardinality generally means better performance and lower storage costs but less granular data" — *Metrics cardinality control*

## Q&A
1. **What variable is required to enable telemetry?** `CLAUDE_CODE_ENABLE_TELEMETRY=1`.
2. **How do you check that a metrics setup works?** Look for `claude_code.session.count` in your backend.
3. **What are the default export intervals?** Metrics every 60 s, logs every 5 s.
4. **Can a repo's `.claude/settings.json` enable telemetry?** No. It can only turn a signal off.
5. **What happens to a developer's per-signal endpoint when managed settings set the generic endpoint?** It is removed at startup.
6. **Do hooks and MCP servers inherit `OTEL_*`?** No.
7. **Are prompts logged by default?** No. They are redacted unless `OTEL_LOG_USER_PROMPTS=1`.
8. **What does `OTEL_LOG_RAW_API_BODIES=file:<dir>` do?** It writes untruncated bodies to disk and puts a `body_ref` pointer in the event.
9. **What is the default metrics temporality?** Delta.
10. **How do you enable traces?** Set `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` (with telemetry on) plus `OTEL_TRACES_EXPORTER`.
11. **Why might interactive sessions ignore an inbound `TRACEPARENT`?** So they don't inherit stray values from CI or container environments.
12. **Which protocols support `otelHeadersHelper`?** HTTP (protobuf/json) only.
13. **How do you tag telemetry by team?** With `OTEL_RESOURCE_ATTRIBUTES` key=value pairs.
14. **How do you include a space in an attribute value?** Percent-encode it (`%20`) or use underscores or camelCase.
15. **Which attribute separates cloud sessions?** `ccr.session.id`.
16. **How do you configure telemetry for Claude Tag sessions?** Through the cloud environment's variables, without credentials. Server-managed settings don't reach Claude Tag.
17. **Why might `host.name` be missing?** Old version, set only in project settings, set after startup, Desktop launch, cloud session, or a console exporter.
18. **Which event fires on a model refusal?** `claude_code.api_refusal`.

## Flashcards

| Front | Back |
|---|---|
| Master switch | `CLAUDE_CODE_ENABLE_TELEMETRY=1` |
| Metrics exporters | otlp, prometheus, console, none |
| Logs exporters | otlp, console, none |
| Default metric interval | 60000 ms |
| Default logs interval | 5000 ms |
| Verify metrics | `claude_code.session.count` |
| Verify logs-only | `claude_code.user_prompt` event |
| Debug flag | `claude --debug-file <path>` |
| Your exporter errors | `[3P telemetry]` |
| Content limit default | ~60 KB (61440) |
| Temporality default | delta |
| Header refresh default | 29 minutes |
| Trace beta flag | `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` |
| Root span | `claude_code.interaction` |
| Proxy trace propagation | `CLAUDE_CODE_PROPAGATE_TRACEPARENT=1` |
| Machine name attrs | `OTEL_RESOURCE_INCLUDE_HOST=1` |
| Team tags | `OTEL_RESOURCE_ATTRIBUTES` |
| Repo attrs toggle | `OTEL_METRICS_INCLUDE_REPOSITORY=true` |
| Cost metric unit | USD |
| Active time types | user, cli |
| Event correlation key | `prompt.id` |
| Claude Tag entrypoint | `claude-in-slack` |
| HTTP mTLS CA | `NODE_EXTRA_CA_CERTS` |
| Real names on cost metrics | `OTEL_LOG_TOOL_DETAILS=1` |
| safety_event status | Not sent from v2.1.312 |
