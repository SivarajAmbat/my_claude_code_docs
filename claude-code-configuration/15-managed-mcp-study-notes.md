# Control MCP Server Access for Your Organization (Managed MCP) — Study Notes

> **Source:** [Control MCP server access for your organization – Claude Code Docs](https://code.claude.com/docs/en/managed-mcp)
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

### Why it matters
By default anyone can connect any MCP server. Anthropic reviews directory connectors but doesn't audit or manage MCP servers. Admins can restrict servers (up to disabling MCP) or push servers to all users. Controls cover what Claude Code itself loads, including claude.ai connectors it fetches.

### Choose a pattern
Eight levels, from strict to open: **Disable MCP** (empty `managed-mcp.json`) · **Fixed deployment** (`managed-mcp.json` with servers) · **Provided servers** (`managedMcpServers`) · **Approved catalog** (`allowedMcpServers` + `allowManagedMcpServersOnly: true`) · **Plugin servers only** (`strictPluginOnlyCustomization` incl. `mcp`) · **Soft allowlist** (allowlist without the lock) · **Denylist only** · **No restrictions**. There's no built-in browsable registry — publish approved `claude mcp add` commands on a wiki or ship servers as plugins via a managed marketplace.

### Exclusive control with managed-mcp.json
Once deployed, only these can load: the file's servers, `managedMcpServers`, in-process servers from the host app (VS Code, desktop), the mod-tools server, Claude in Chrome if allowed, and `claude-code-remote` on self-hosted runners (v2.1.301+). Users' `.mcp.json` / `~/.claude.json` servers stop loading and `claude mcp add` is blocked. claude.ai connectors are suppressed unless re-allowed.

### Deploy the file
Standalone file — **not** deliverable via server-managed settings. Push with MDM/GPO/Intune/fleet tools to:
- macOS: `/Library/Application Support/ClaudeCode/managed-mcp.json`
- Linux/WSL: `/etc/claude-code/managed-mcp.json`
- Windows: `C:\Program Files\ClaudeCode\managed-mcp.json`

Same `mcpServers` format as a project `.mcp.json`. It's world-readable, so no secrets in `env`: use `${VAR}` expansion, OAuth/per-user headers, or `headersHelper`.

### --mcp-config / --strict-mcp-config
With the file present: on a workstation, `--mcp-config` makes Claude Code exit at startup; in cloud sessions, host-delivered servers are skipped silently (warning only on stderr). `--strict-mcp-config` exits everywhere.

### Lists vs the managed set
To block a file server, add a `deniedMcpServers` entry. File servers need an allowlist entry only if they use `${VAR}` expansion (outside `env`). Upgrade caution from v2.1.304 or earlier: servers your allowlist used to block may now load silently — deny them or split the file per user group.

### Validate
`claude mcp list` should show only managed servers; `claude mcp add --transport http test https://example.com/mcp` should fail with the exclusive-control error (no real server contacted).

### Disable MCP entirely
Deploy `{"mcpServers": {}}`. Previously configured servers stop next session. Desktop-added servers still load in local Code tab sessions unless you set an empty allowlist with `allowManagedMcpServersOnly: true` where Claude Desktop reads it.

> ⚠️ **Source ambiguity:** the page says provided servers and other allowed-alongside items still load "under an empty map", so leave those keys unset — wording is clipped in the capture; meaning appears to be that `managedMcpServers` etc. would still load even with an empty map.

### claude.ai connectors and Chrome alongside the file
- `"allowAllClaudeAiMcps": true` restores claude.ai connectors (denylist still applies; plugin servers stay suppressed). Read only from admin policy tiers. A file on a cloud host still suppresses that session's connectors.
- `"allowClaudeInChromeWithManagedMcp": true` (v2.1.282+) — device-only managed sources (MDM plist, HKLM, system `managed-settings.json`). Otherwise `claude --chrome` exits with an error naming this key.

### Provide servers through managed settings (`managedMcpServers`, v2.1.259+)
Adds remote servers for everyone without exclusive control. Entry rules: `type` http/sse (`streamable-http` alias); `https://` only; no `command`/`args`/`env`/`headersHelper`; no `${VAR}` (literal values); safe names. Failing entries are dropped with a `/status` notice. Headers are readable by users — use audience-wide credentials or OAuth. Desktop's same-named setting uses an incompatible array shape.

Loading rules: provided servers beat same-named local/project/user servers and same-URL plugin/connector servers; the file wins name clashes; they survive `strictPluginOnlyCustomization`; they skip the allowlist but can be denied. Without the file, a same-named `--mcp-config` server replaces them for a run; `--strict-mcp-config` drops them. Users can't remove or edit them but can toggle them off in `/mcp` (under "Managed MCPs"); URLs show as host only and headers as names only. Read only from managed sources (never HKCU or user/project files). Server-managed delivery: cached copies wait for confirmation; live sessions add/reconnect/disconnect on change (`-p` runs keep removed servers until done).

### Allowlists and denylists
Entries match by `serverUrl` (wildcards), `serverCommand` (exact argv array), or `serverName` (exact label). Unset allowlist = nothing blocked; empty array = nothing allowed (except bypassers). Without `allowManagedMcpServersOnly`, users can widen your allowlist. `allowManagedPermissionRulesOnly` does **not** lock MCP. Lists also filter `--mcp-config` servers.

- **serverName** isn't a security control — users pick labels. Denylist accepts any string (e.g. `"claude.ai Slack"`); allowlist only letters/digits/`-`/`_`.
- **serverCommand** must match every argument in order; `env` isn't compared.
- **serverUrl:** case-insensitive host, case-sensitive path; full hostname without port = default port only; a `*` in host = any port; no path = any path.
- **Env vars** in entries expand before matching; policy entries use a pinned environment (v2.1.219+). Prefer literals.

### Evaluation order
1) merge lists (only managed if locked) → 2) denylist (always wins) → 3) allowlist: remote needs `serverUrl` match, stdio needs `serverCommand` match; `serverName` counts only if no stricter entry type exists. Skip the allowlist: sdk in-process, `managedMcpServers`, un-expanded file entries, `ide`, Chrome in terminal, Claude Tag Slack tools, `claude-code-remote`.

### Claude Desktop
In local Code tab sessions, Desktop checks `claude_desktop_config.json` servers and extensions against managed lists (v5.1231.0+); tune with `desktopMcpServersListScope`. Not read from a policyHelper or gateway policy.

### How restrictions appear / monitoring
Distinct error messages per case (exclusive control, explicitly blocked, not allowed, plugin-only, provided-by-org). Silently removed servers just vanish from `/mcp` — tell users. Monitor with OpenTelemetry and `OTEL_LOG_TOOL_DETAILS=1`.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | MCP server | External tool connection via Model Context Protocol | A toy box Claude can open |
| 2 | `managed-mcp.json` | System-path file giving admins exclusive control | The school's only approved toy list |
| 3 | Exclusive control | User-configured servers stop loading | Only school toys at school |
| 4 | Empty server map | `{"mcpServers": {}}` disables MCP | An empty toy box |
| 5 | `managedMcpServers` | Managed setting providing remote servers to all | Free toys added to yours |
| 6 | `allowedMcpServers` | Allowlist of permitted servers | The "yes" list |
| 7 | `deniedMcpServers` | Denylist; always wins | The "never" list |
| 8 | `allowManagedMcpServersOnly` | Only managed allowlists count | Only the teacher's yes-list counts |
| 9 | Soft allowlist | Allowlist users can broaden | A yes-list kids can add to |
| 10 | `strictPluginOnlyCustomization` | With `mcp`, only plugin servers | Only toys from the official shop |
| 11 | `serverUrl` | URL match with wildcards | Match by address |
| 12 | `serverCommand` | Exact argv match for stdio | Match by exact recipe |
| 13 | `serverName` | Exact label match; not secure | Match by nametag anyone can write |
| 14 | Port rule | Full host = default port; `*` host = any port | Front door only vs every door |
| 15 | Pinned environment | Policy entries expand from fixed env | Rules written in permanent ink |
| 16 | Evaluation order | Merge → deny → allow | Check "never" before "yes" |
| 17 | Allowlist bypassers | Managed, sdk, ide, Chrome etc. skip allow check | Staff don't need visitor badges |
| 18 | `allowAllClaudeAiMcps` | Restores claude.ai connectors with the file | Let cloud toys back in |
| 19 | `allowClaudeInChromeWithManagedMcp` | Lets Chrome server run with the file | Let the browser helper in |
| 20 | Device-only sources | MDM plist, HKLM, system managed-settings.json | Rules taped to the computer itself |
| 21 | Server-managed settings | Admin-console delivered settings | Rules sent from the office |
| 22 | `--mcp-config` | Pass servers at launch | Bringing toys from home |
| 23 | `--strict-mcp-config` | Replace all configured servers for a run | Only toys from home today |
| 24 | `${VAR}` expansion | Read per-user secrets from env | Each kid uses their own key |
| 25 | `headersHelper` | Generates credentials at connect time | A key machine at the door |
| 26 | `/status` notices | Show dropped/withheld entries | The note explaining missing toys |
| 27 | "Managed MCPs" in `/mcp` | Where users see/toggle provided servers | The school shelf |
| 28 | `desktopMcpServersListScope` | Where lists apply to Desktop servers | Which rooms the rules cover |
| 29 | `claude-code-remote` | Self-hosted runner repo-tools server | The runner's own helper |
| 30 | `OTEL_LOG_TOOL_DETAILS=1` | Logs MCP server/tool names | A diary of which toys were used |

## Frameworks and mental models

**1. Control dial**
```
Disable → Fixed → Provided → Catalog → Plugin-only → Soft allow → Denylist → Open
(strict)                                                              (open)
```

**2. Mechanism picker**

| Goal | Use |
|---|---|
| Lock to my set | `managed-mcp.json` |
| Add mine, keep theirs | `managedMcpServers` |
| Approve a catalog | allowlist + `allowManagedMcpServersOnly` |
| Block bad ones | `deniedMcpServers` |

**3. Evaluation flow**
```
skip-checks server? ──yes──> load
   │no
denylist match? ──yes──> BLOCK
   │no
allowlist set? ──no──> load
   │yes
remote→serverUrl / stdio→serverCommand match? ──yes──> load, else BLOCK
```

**4. URL pattern cheat table**

| Pattern | Ports |
|---|---|
| `https://host/*` | 443 only |
| `https://host:*/*` | any |
| `https://*.host/*` | any |
| `*://host/*` | each scheme's default |

**5. Where each key may live**

| Key | Source |
|---|---|
| `managed-mcp.json` | System path via MDM/GPO (not server-managed) |
| `allowClaudeInChromeWithManagedMcp` | Device managed only |
| `managedMcpServers`, `allowAllClaudeAiMcps`, lock key | Managed sources only |
| allow/deny lists | Any scope (managed for enforcement) |

**6. Secrets rule:** file is world-readable → `${VAR}`, OAuth or `headersHelper`; `managedMcpServers` headers are visible → audience-wide credential or OAuth.

## Short quotes
1. "doesn't security-audit or manage any MCP server" — *intro*
2. "A serverName entry, in either list, is not a security control." — *How serverName entries match*
3. "Any user on the machine can read this file" — *Authenticate with per-user credentials*
4. "When a server silently disappears, the user gets no signal that policy is the reason" — *How restrictions appear to users*

## Q&A
1. **How do you disable MCP entirely?** Deploy `managed-mcp.json` with an empty `mcpServers` map.
2. **Can `managed-mcp.json` go through server-managed settings?** No; it's a system-path file deployed by MDM/GPO etc.
3. **Linux path?** `/etc/claude-code/managed-mcp.json`.
4. **Where should credentials come from?** `${VAR}`, OAuth/per-user headers, or `headersHelper` — never plain `env` values.
5. **What happens to `--mcp-config` on a workstation with the file?** Claude Code exits at startup.
6. **How do you validate deployment?** `claude mcp list` shows only managed servers; a test `claude mcp add` fails.
7. **How do you keep claude.ai connectors with the file?** `allowAllClaudeAiMcps: true` in an admin tier.
8. **How do you allow Claude in Chrome?** `allowClaudeInChromeWithManagedMcp: true` in device managed settings (v2.1.282+).
9. **What can't a `managedMcpServers` entry contain?** stdio fields, `env`, `headersHelper`, `${VAR}`, or plain `http://`.
10. **Can users remove provided servers?** No, but they can toggle them off in `/mcp`.
11. **Why is `serverName` weak?** Users choose the label freely.
12. **Unset vs empty allowlist?** Unset blocks nothing; empty allows nothing (except bypassers).
13. **Does the denylist beat the allowlist?** Yes, always.
14. **How do you make the allowlist authoritative?** `allowManagedMcpServersOnly: true` in managed settings.
15. **Does `allowManagedPermissionRulesOnly` lock MCP?** No.
16. **Does `serverCommand` compare env?** No — only command + args, exactly.
17. **Does `https://mcp.example.com/*` match port 8443?** No; only 443.
18. **How do you monitor usage?** OpenTelemetry with `OTEL_LOG_TOOL_DETAILS=1`.

## Flashcards

| Front | Back |
|---|---|
| macOS file path | `/Library/Application Support/ClaudeCode/managed-mcp.json` |
| Windows file path | `C:\Program Files\ClaudeCode\managed-mcp.json` |
| Linux/WSL path | `/etc/claude-code/managed-mcp.json` |
| Disable MCP | `{"mcpServers": {}}` |
| Provide servers, keep users' | `managedMcpServers` |
| `managedMcpServers` min version | v2.1.259 |
| Allowed transports for provided | http, sse (`streamable-http` alias) |
| Lock allowlist | `allowManagedMcpServersOnly: true` |
| Plugin-only MCP | `strictPluginOnlyCustomization` with `mcp` |
| Restore claude.ai connectors | `allowAllClaudeAiMcps` |
| Chrome with file | `allowClaudeInChromeWithManagedMcp` |
| Match remote | `serverUrl` |
| Match stdio | `serverCommand` |
| Match label | `serverName` (not secure) |
| Deny vs allow | Deny wins |
| Empty allowlist | Nothing allowed |
| Full host, no port | Default port only |
| `*` in host | Any port |
| Host case | Insensitive; path sensitive |
| Policy env expansion | Pinned env (v2.1.219+) |
| Desktop list scope key | `desktopMcpServersListScope` |
| Where dropped entries appear | `/status` |
| Provided servers in `/mcp` | "Managed MCPs" |
| Monitoring var | `OTEL_LOG_TOOL_DETAILS=1` |
| Test add command | `claude mcp add --transport http test https://example.com/mcp` |
