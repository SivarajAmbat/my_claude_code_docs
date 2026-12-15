# Configure server-managed settings — Study Notes

> **Source:** [Configure server-managed settings – Claude Code Docs](https://code.claude.com/docs/en/server-managed-settings)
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

### What it is
Owners write Claude Code policy as JSON in the claude.ai console; clients download it automatically when they sign in with an eligible credential. Teams and Enterprise only. Orgs that set their provider/gateway under Desktop 3P follow the Enterprise Admin Console guide instead.

### Requirements
Teams/Enterprise plan; Owner or Primary Owner role; network access to `api.anthropic.com`.

### Server-managed vs endpoint-managed
- **Server-managed**: no MDM needed; fetched at startup, refreshed hourly. Good for unmanaged devices.
- **Endpoint-managed**: MDM profiles, registry, `managed-settings.json`. Stronger because the OS protects the file.
- Endpoint settings don't reach Anthropic-hosted cloud sessions, so cloud-session users should also get server-managed settings.

### Configure
Go to **Organization settings > Claude Code > Managed settings**, paste JSON. Almost all settings work (except OS-only ones). Example ideas: deny `Bash(curl *)` and reading `.env`/`secrets/**`, disable bypass mode, `allowManagedPermissionRulesOnly: true`. Note: `Bash(curl *)` matches the literal text, not `/usr/bin/curl` or `sh -c` — use sandbox with `allowManagedDomainsOnly` for real network control. Hooks use the normal format (e.g. a `PostToolUse` audit hook on `Edit|Write`). `autoMode` blocks can tune the auto-mode classifier. Save → clients pick it up at next startup or hourly poll. The editor validates against the JSON schema but only warns ("Update/Add with errors"); the schema can lag releases.

### Verify delivery
`/permissions` shows effective rules; `/status` shows "Enterprise managed settings (remote)"; `claude doctor` (v2.1.248+) "Managed settings (remote)" line reports loaded / none configured / failed / skipped.

### Group configurations (Enterprise)
Groups come from SCIM or custom groups. Each member gets exactly one config: the highest-ranked among their groups, else the **catch-all** ("Everyone else"). Configs don't merge — each must be complete. Steps: add configs (use IdP-synced groups when loosening), set catch-all (skip → no server settings for them), rank, check effective settings, switch to group-based mode (~1 hour to apply; reversible, groups kept). Cloud sessions use the catch-all's `availableModels` (or org-wide if no catch-all). Cowork ignores server-managed `availableModels`. Version history lets you restore (as a new version); deleted configs can't be restored. A beta API can script updates (Primary Owner creates the key; it replaces whole settings).

### Access control
Primary Owner and Owner only.

### Managed-only settings
A few keys are only honoured from managed sources.

### Current limitations
- Team plan: one config for everyone.
- No `managed-mcp.json` delivery — use `allowedMcpServers`/`deniedMcpServers`, or `managedMcpServers` (v2.1.259+, http/sse only, not exclusive).
- OS-only keys like `policyHelper`, `wslInheritsWindowsSettings` ignored.
- Replacing the SCIM directory loses group configs.

### Precedence
Server-managed and endpoint-managed share the top tier. By default the first managed source delivering any policy key wins (server first). Exceptions per key:
- Cross-source lock keys honoured from any admin source (not HKCU).
- `env` merges per variable across admin sources (v2.1.223+), except the OTEL telemetry unit and credential-paired routing vars, which move as a unit.
- `allowedProviders` combines per its scope note.
- First-party sign-in keys: set in both MDM and server until all clients ≥ v2.1.299.
- Gateway keys (`forceLoginGatewayUrl`, `gatewayInternalNetworks`, `"gateway"`) never read from server-managed.
- A local `policyHelper` isn't run while server-managed delivers; it runs immediately if server settings disappear. Cached server settings linger until the next good fetch.
- v2.1.314+: if server-managed is selected and a machine's `apiKeyHelper` is thus ignored, Claude Code refuses sessions in certain cloud-provider/custom-URL combos.

### Fetch and caching
- Gateway clients fetch from the gateway and wait.
- Saved Team/Enterprise claude.ai logins usually *require* settings before starting (fails if expired sign-in or no recent cache).
- **First launch**: waits up to 5 s; may start before policy loads; on failure runs without server policy (warns), unless `forceRemoteSettingsRefresh` → exit.
- **Later launches**: cache applies immediately, except `modelPricing`, `managedMcpServers` (waits up to 30 s), plugin-guard changes, and some plugin ownership — these wait for confirmation. Cache expires 24 h after last good fetch.
- **Withheld env vars** from cache until confirmed: proxy/TLS (`HTTPS_PROXY`, `NODE_EXTRA_CA_CERTS`, client certs), routing/provider (`ANTHROPIC_BASE_URL`, `CLAUDE_CODE_USE_*`), credentials, `CLAUDE_CONFIG_DIR`, federation/profile and OS dir vars. Keep profile/federation vars in the shell, not managed `env`. Proxy for the fetch: endpoint `env` (v2.1.223+), shell, or user settings.
- Most updates apply live; OTEL exporter, `model`, and env removals need relaunch.

### Invalid entries (v2.1.169+)
Valid parts apply; invalid ones dropped or fail closed. Cache at `~/.claude/remote-settings.json` remembers that. If everything fails and nothing falls back, nothing applies and the cache is untouched. Debug with `claude --debug-file <path>` (search "Remote settings").

### Fail-closed startup
`forceRemoteSettingsRefresh: true` → block until fresh fetch, exit on failure. Honoured from any admin source; set it in endpoint-managed too. Sends `Cache-Control: no-cache`. `claude auth` subcommands exempt. Gateway clients always wait; a 401 shows a "session expired" notice.

### Security approval dialogs
v2.1.315+: skipped for fetches with a saved Team/Enterprise claude.ai login when the local `forceLoginOrgUUID` is unset or matches. Otherwise users approve risky settings (reject → exit): shell-command settings (`apiKeyHelper`, `statusLine`, `otelHeadersHelper`), sandbox binaries, sandbox network/weakening settings, some env vars, hooks. Managed `claudeMd` needs no approval (since v2.1.260).

### Approval memory
Stored in `~/.claude` (or `CLAUDE_CONFIG_DIR`): per org for claude.ai/keyless logins; per gateway for gateway sign-ins (re-asked on change/new cert; never saved for loopback HTTP); per settings payload for other credentials (cleared by logout). When a dialog can't be shown: last-approved settings are kept; non-interactive runs (`-p`, SDK, VS Code panel, Desktop Code tab) apply without recording.

### Env vars and approval
No approval: feature toggles, model settings (`ANTHROPIC_MODEL`, `CLAUDE_CODE_EFFORT_LEVEL`), compaction, UI, numeric limits. Approval: proxy/base-URL, `OTEL_EXPORTER_OTLP_ENDPOINT`, `CLAUDE_CODE_DISABLE_1M_CONTEXT`. Privacy toggles (`DISABLE_TELEMETRY`, `DO_NOT_TRACK`, etc.) skip approval only for truthy values. `ANTHROPIC_CUSTOM_HEADERS`: tagging headers fine; auth/routing/API-behaviour headers need approval (v2.1.251+).

### Platform availability
Needs `api.anthropic.com` plus: Team/Enterprise OAuth, `CLAUDE_CODE_OAUTH_TOKEN`, a direct API key, or a `user_oauth` profile (v2.1.257+). Not `apiKeyHelper` keys or federation. Settings follow the credential's org — a Console API key belongs to a *different* org, so CI with it gets nothing; use an org-authorized `setup-token` or endpoint settings. Agent identities and Cowork in Desktop don't fetch. A shell-exported `CLAUDE_CODE_USE_*` or custom `ANTHROPIC_BASE_URL` skips the fetch (can't be fixed from managed `env`). Cloud-provider orgs use a Claude apps gateway (fail-closed at startup).

*Flag:* the page says a "directly configured API key" qualifies, then explains Console API keys belong to a separate org and won't get claude.ai settings — not contradictory, but easy to misread.

### Audit logging
Via compliance API / audit export (contact account team): action, actor, device, old/new values.

### Security considerations
Client-side control, **not a security boundary**. Users can edit/delete the cache, run modified or old binaries, use another org or third-party provider, or intercept traffic. Use ConfigChange-style hooks to log local edits (they don't fire for policy changes). Prefer endpoint-managed on MDM devices. Rotate secrets you remove (they persist in version history).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Server-managed settings | Policy fetched from claude.ai | Rules mailed from HQ |
| 2 | Endpoint-managed settings | Policy deployed to the device | Rules glued inside the house |
| 3 | Owner / Primary Owner | Roles that edit settings | The head grown-ups |
| 4 | Hourly polling | Refresh during sessions | Checking the mailbox each hour |
| 5 | Schema warning | Editor flags but still saves | A yellow light, not red |
| 6 | `/permissions` | Shows effective rules | Reading the rule list |
| 7 | Managed settings (remote) line | `claude doctor` fetch outcome | The mail delivery receipt |
| 8 | Group configuration | Per-group policy (Enterprise) | Different rules per class |
| 9 | Catch-all | Config for unmatched members | Rules for everyone else |
| 10 | Group ranking | Highest-ranked group wins | Top card wins |
| 11 | No merging | Each config must be complete | Every class gets a full rulebook |
| 12 | Version restore | Re-save an old version | Undo button |
| 13 | `managedMcpServers` | Server-delivered remote MCP servers | Shared toy box |
| 14 | Managed tier | Top precedence level | The principal's office |
| 15 | First-source rule | First managed source with a key wins | First letter opened counts |
| 16 | Cross-source lock keys | Honoured from any admin source | A rule nobody can skip |
| 17 | Env per-key merge | Variables filled across sources | Each blank filled by someone |
| 18 | Telemetry unit | OTEL vars move together | Socks come in pairs |
| 19 | `policyHelper` | OS-only script supplying policy | A helper only home can hire |
| 20 | Settings cache | `~/.claude/remote-settings.json` | A photocopy of the rules |
| 21 | 24-hour expiry | Cache lifetime | Milk that goes bad in a day |
| 22 | Withheld env vars | Sensitive vars wait for confirmation | Don't open the door till you know who's there |
| 23 | Fail-closed | `forceRemoteSettingsRefresh: true` | No rules, no play |
| 24 | Security approval dialog | User approves risky settings | "Are you sure?" |
| 25 | Approval memory | Remembered approvals | A stamp on your hand |
| 26 | Value-based approval | Privacy toggles judged by value | Turning off is fine, other changes ask |
| 27 | Credential's org | Settings follow the authenticating org | Rules from whichever school your badge says |
| 28 | Fetch skip | Shell provider/base URL exports | Mail can't reach a different address |
| 29 | Claude apps gateway | Gateway delivers settings for cloud providers | A local post office |
| 30 | Client-side control | Not a security boundary | A sign, not a wall |

## Frameworks and mental models

**1. Server vs endpoint**

| | Server | Endpoint |
|---|---|---|
| Needs MDM | No | Yes |
| Tamper resistance | Lower | Higher |
| Reaches cloud sessions | Yes | No |

**2. Group resolution**
```
Member in ≥1 configured group? ─ yes → highest-ranked group's config
                               └ no  → catch-all (or nothing)
```

**3. Startup decision**
```
Cache valid? ─ yes → apply now (except withheld items) → background fetch
             └ no  → wait ≤5s → success: enforce | fail: run without (or exit if forceRemoteSettingsRefresh)
```

**4. Needs approval?**

| Setting type | Approval |
|---|---|
| Hooks, shell-command settings | Yes |
| Sandbox binaries / weakening | Yes |
| Proxy/base-URL env | Yes |
| Model/UI/limits env | No |
| Privacy toggle = truthy | No |
| Managed CLAUDE.md | No |

**5. What skips delivery**
Console API key org · `apiKeyHelper` · federation · agent identity · Cowork · exported `CLAUDE_CODE_USE_*` / `ANTHROPIC_BASE_URL`.

**6. Threat reality check**
```
Unmanaged device + determined user → can bypass. Need guarantees → MDM endpoint-managed.
```

## Short quotes
1. "they operate as a client-side control, not a security boundary" — *Security considerations*
2. "Configurations don't merge with each other or with the organization-wide configuration" — *Give groups different settings*
3. "Plan for cached settings to expire 24 hours after the last successful fetch" — *Fetch and caching behavior*
4. "the secret stays in that configuration's earlier versions. Rotate it as well." — *Security considerations*

## Q&A
1. **Who can edit server-managed settings?** Owner and Primary Owner.
2. **Where in the console?** Organization settings > Claude Code > Managed settings.
3. **When do clients get changes?** Next startup or hourly poll.
4. **Does a schema warning block saving?** No.
5. **Why isn't `Bash(curl *)` enough?** It matches command text only; use the sandbox.
6. **How do you confirm delivery?** `/status`, `/permissions`, `claude doctor`.
7. **How many group configs can one member get?** One — the highest-ranked.
8. **What happens without a catch-all?** Unmatched members get no server settings.
9. **Can you deliver `managed-mcp.json`?** No; use MCP allow/deny keys or `managedMcpServers`.
10. **First-launch wait time?** Up to five seconds.
11. **How long does the cache last?** 24 hours after last success.
12. **Why are proxy/credential env vars withheld?** So a tampered cache can't hijack the confirming fetch.
13. **How do you make startup fail-closed?** `forceRemoteSettingsRefresh: true`, also set via endpoint source.
14. **Which commands are exempt from fail-closed?** `claude auth` subcommands.
15. **When is the approval dialog skipped (v2.1.315+)?** Saved Team/Enterprise claude.ai login with matching/unset `forceLoginOrgUUID`.
16. **Why doesn't CI with a Console API key get settings?** That key belongs to a separate Console org.
17. **What skips the fetch on a user's shell?** Exported `CLAUDE_CODE_USE_*` or custom `ANTHROPIC_BASE_URL`.
18. **Is this a security boundary?** No; use MDM for stronger guarantees.

## Flashcards

| Front | Back |
|---|---|
| Plans | Teams, Enterprise |
| Required endpoint | `api.anthropic.com` |
| Refresh interval | Hourly |
| Console path | Organization settings > Claude Code > Managed settings |
| Lock permission rules | `allowManagedPermissionRulesOnly` |
| Disable bypass mode | `permissions.disableBypassPermissionsMode` |
| Fail-closed key | `forceRemoteSettingsRefresh` |
| Cache file | `~/.claude/remote-settings.json` |
| Cache expiry | 24 hours |
| First-launch wait | ≤5 seconds |
| MCP fetch wait | ≤30 seconds |
| Remote MCP key | `managedMcpServers` (http/sse) |
| Group configs plan | Enterprise |
| Unmatched members | Catch-all ("Everyone else") |
| Debug log | `claude --debug-file <path>` |
| Doctor line | Managed settings (remote) |
| `/status` label | Enterprise managed settings (remote) |
| Ignored OS-only keys | `policyHelper`, `wslInheritsWindowsSettings` |
| Never read from server | `forceLoginGatewayUrl`, `gatewayInternalNetworks` |
| Approval-free text policy | Managed `claudeMd` |
| Fetch header | `Cache-Control: no-cache` |
| Invalid-entry salvage version | v2.1.169+ |
| Env per-key merge version | v2.1.223+ |
| Auto-approve version | v2.1.315+ |
| Removed secret action | Rotate it |
