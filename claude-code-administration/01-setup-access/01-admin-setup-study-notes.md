# Set up Claude Code for your organization — Study Notes

> **Source:** [Set up Claude Code for your organization – Claude Code Docs](https://code.claude.com/docs/en/admin-setup)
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

### The big idea
Admins control Claude Code through **managed settings**, which outrank anything a developer sets locally. Policy can arrive from the Claude admin console, an MDM tool, or a file on disk. The page is a decision map with five steps: provider, delivery, enforcement, visibility, data handling. SSO, SCIM and seats live at the Claude account level, not here.

### Choose your API provider
Options: Claude for Teams/Enterprise (default recommendation — one per-seat subscription, no infrastructure), Claude Console (API-first, pay-as-you-go), Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry (inherit that cloud's billing and compliance). Some features need a claude.ai account, so cloud-provider deployments may still need Teams/Enterprise seats. Proxy/firewall rules apply to every provider.

### Decide how settings reach devices
Four managed sources, highest to lowest priority:
1. **Server-managed** — claude.ai admin console (or a self-hosted Claude apps gateway). Fetched at startup, refreshed hourly. Console delivery needs Teams/Enterprise.
2. **plist / HKLM registry** — `com.anthropic.claudecode` (macOS), `HKLM\SOFTWARE\Policies\ClaudeCode` (Windows). Admin-only write, so tamper-resistant.
3. **File-based** — `managed-settings.json` at `/Library/Application Support/ClaudeCode/` (macOS), `/etc/claude-code/` (Linux/WSL), `C:\Program Files\ClaudeCode\` (Windows).
4. **HKCU registry** — `HKCU\SOFTWARE\Policies\ClaudeCode`. Writable without elevation → a convenience default, not enforcement.

Managed values beat user/project settings (with a few security-sensitive exceptions). Arrays like `permissions.allow`/`permissions.deny` **merge** (devs can add, not remove). `fallbackModel` and `availableModels` **replace** lower layers. WSL reads only the Linux path unless `wslInheritsWindowsSettings: true` is set in an admin-only Windows source.

### WSL sessions in Claude Code Desktop
Desktop can run Code sessions inside WSL 2, but turns this off on organization-managed devices (e.g. when the Windows managed-settings file exists). To enable: set `disableWslSessions` to `false`/`0` under `HKLM\SOFTWARE\Policies\Claude` (note: the Desktop key, not `ClaudeCode`; HKCU doesn't count; needs Desktop v1.19367.0+). Read on each session start, no restart needed. Debug via the Desktop logs: search `main.log` for `[wslPolicyGate]`. Then deploy `wslInheritsWindowsSettings: true` and check `/status`. Windows-side EDR can't see inside the WSL VM; use a Linux sensor.

### Decide what to enforce
Control surfaces and their keys (paraphrased): permission rules; permission lockdown (`allowManagedPermissionRulesOnly`, `permissions.disableBypassPermissionsMode`); starting mode (`permissions.defaultMode`, `permissions.disableAutoMode`); sandboxing (`sandbox.enabled`, `sandbox.network.allowedDomains`); managed CLAUDE.md (guidance, not enforcement); MCP control; plugin marketplace control; customization lockdown (`strictPluginOnlyCustomization`); claude.ai sync (`syncClaudeAiSkills`, `syncClaudeAiPlugins`); hooks (`allowManagedHooksOnly`, `allowedHttpHookUrls`); login method/org (`forceLoginMethod`, `forceLoginOrgUUID`) — these also block `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN`/`apiKeyHelper` sessions; `allowedProviders` (v2.1.285+); `disableAgentView`; `processWrapper`; models (`availableModels`, `enforceAvailableModels`); `maxEffortLevel`; `minimumVersion` vs `requiredMinimumVersion`/`requiredMaximumVersion`; telemetry off via `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.

Enterprise orgs on claude.ai/Anthropic API can also set server-side model restrictions, a default model, and effort limits per role — but these don't reach Bedrock/Vertex-style/Foundry sessions. Cloud sessions have their own admin pages (environments, default environment, Git providers, Projects).

Key caveat: permission rules and sandboxing are different layers — denying WebFetch doesn't stop `wget` through an allowed Bash.

### Connected GitHub accounts
Team/Enterprise: Git providers page lists GitHub orgs/accounts linked via the Claude GitHub App (shared by Claude Code, Code Review, Claude Security). Only Owners can open it (not Admins). Links happen by Owner connection or member connection. Unlinking leaves the app installed, and it may relink later — uninstall the app or use the allowlist to prevent that. Enterprise audit events: `github_app_installation_linked` / `_unlinked`.

### Limit which GitHub accounts can be linked
Allow orgs (including already-linked ones) or accounts by name, then turn on **Only allowed accounts can be linked** (off by default). Existing links survive until unlinked. Unlinking stops Code Review and agent-identity scheduled tasks on those repos; members' own cloud tasks continue. Members' own cloud sessions use their own GitHub access, so this isn't a repo-access limiter.

### Set up usage visibility
OpenTelemetry monitoring (all providers); analytics dashboard (claude.ai/analytics or platform.claude.com/claude-code); programmatic APIs (Enterprise Analytics API / Claude Code Analytics API); spend controls (org settings, workspace limits, cloud budgets or a gateway). Cloud spend shows in AWS Cost Explorer, GCP Billing, Azure Cost Management.

### Review data handling
No training on code/prompts for Team, Enterprise, API and cloud plans. ZDR for qualified Enterprise accounts; HIPAA configuration disables some features. For request-level audit logs, put a gateway in front — but gateway sessions aren't HIPAA-eligible.

### Verify and onboard
Run `/status` → Setting sources should show "Enterprise managed settings (winning source)". Common login fixes: `/logout` + `/login`, `claude update`, restart terminal.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Managed settings | Org policy that overrides local config | House rules from the grown-ups |
| 2 | API provider | Service Claude Code authenticates and bills through | Which shop you buy from |
| 3 | Claude for Teams/Enterprise | Per-seat plan; recommended default | A membership card |
| 4 | Claude Console | API-first, pay-as-you-go | Paying per ride |
| 5 | Server-managed settings | Policy fetched from the admin console, hourly refresh | Rules sent by post every hour |
| 6 | plist / HKLM policy | OS-level admin-only policy stores | A locked rulebook |
| 7 | File-based managed settings | `managed-settings.json` at a system path | Rules taped to the wall |
| 8 | HKCU registry | User-writable, lowest priority | A sticky note anyone can move |
| 9 | Array merge | Allow/deny lists combine across layers | Everyone adds to the list, nobody erases |
| 10 | Replace semantics | `availableModels`/`fallbackModel` override entirely | The boss's list wins outright |
| 11 | `wslInheritsWindowsSettings` | Extends Windows policy into WSL | Same rules in the backyard |
| 12 | `disableWslSessions` | Desktop HKLM value controlling WSL sessions | A gate to the backyard |
| 13 | Permission rules | Allow/ask/deny tools and commands | Yes, maybe, no cards |
| 14 | Bypass mode lockdown | `permissions.disableBypassPermissionsMode` stops skipping prompts | No sneaking past the guard |
| 15 | Sandboxing | OS-level file and network isolation | A playpen |
| 16 | Managed CLAUDE.md | Org guidance file; advisory | A polite note, not a lock |
| 17 | MCP server control | Allow/deny/managed MCP servers | Which toy boxes can open |
| 18 | `strictPluginOnlyCustomization` | Blocks user/project skills, agents, hooks, MCP | Only approved toys allowed |
| 19 | `allowManagedHooksOnly` | Only admin hooks run | Only teacher's alarms ring |
| 20 | `forceLoginMethod` / `forceLoginOrgUUID` | Restrict login type / org | Only your school's badge works |
| 21 | `allowedProviders` | Refuse unlisted providers (v2.1.285+) | Only shop at these stores |
| 22 | `processWrapper` | Corporate launcher for background processes | A chaperone for helpers |
| 23 | `maxEffortLevel` | Caps effort per model | Don't run too hard |
| 24 | `requiredMinimumVersion` | Refuse to start outside range | Too old or too new can't play |
| 25 | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Turns off non-essential telemetry | Stop phoning home |
| 26 | Claude GitHub App | Links GitHub accounts to the Claude org | A bridge to your code house |
| 27 | Only allowed accounts can be linked | Allowlist toggle for GitHub links | A guest list |
| 28 | OpenTelemetry | Standard usage export | A fitness tracker for usage |
| 29 | ZDR | Nothing kept after request | Erase the board right away |
| 30 | `/status` Setting sources | Shows which managed source won | Checking whose rules are in charge |

## Frameworks and mental models

**1. The five decisions**
```
Provider → Delivery → Enforcement → Visibility → Data handling → Verify (/status)
```

**2. Delivery priority ladder**

| Rank | Source | Tamper-resistant? |
|---|---|---|
| 1 | Server-managed | Yes (remote) |
| 2 | plist / HKLM | Yes (admin write) |
| 3 | managed-settings.json | Yes (system path) |
| 4 | HKCU | No |

**3. Merge vs replace**

| Behaviour | Example keys |
|---|---|
| Merge (devs can add) | `permissions.allow`, `permissions.deny` |
| Replace | `availableModels`, `fallbackModel` |

**4. Layers of defence**
```
Permission rules (which tools)  ≠  Sandbox (what the OS lets processes reach)
Deny WebFetch + allow Bash  →  wget still works unless sandboxed
```

**5. Version controls**

| Key | Effect |
|---|---|
| `minimumVersion` | Blocks auto-update downgrades below floor |
| `requiredMinimum/MaximumVersion` | Won't start outside range |

**6. Where model governance lives**

| Provider | Tool |
|---|---|
| claude.ai / Anthropic API (Enterprise) | Admin settings (server-side) |
| Bedrock / Agent Platform / Foundry | Managed settings (`availableModels`, `model`, effort cap) |

## Short quotes
1. "managed values take precedence over user and project settings" — *Decide how settings reach devices*
2. "treat it as a convenience default rather than an enforcement channel" — *Decide how settings reach devices* (on HKCU)
3. "Denying WebFetch blocks Claude's fetch tool, but if Bash is allowed, wget can still reach any URL." — *Decide what to enforce*
4. "Anthropic doesn't train models on your code or prompts." — *Review data handling*

## Q&A
1. **What is the recommended default provider?** Claude for Teams or Enterprise.
2. **Why might Bedrock users still need claude.ai seats?** Some features require a claude.ai account.
3. **Highest-priority managed source?** Server-managed settings.
4. **How often are server-managed settings refreshed?** At startup, then hourly.
5. **Why is HKCU not enforcement?** Users can write it without admin rights.
6. **Linux managed file path?** `/etc/claude-code/managed-settings.json`.
7. **Can devs remove a managed deny rule?** No; arrays merge, so they can only add.
8. **How do you extend Windows policy to WSL?** Set `wslInheritsWindowsSettings: true` in HKLM or the Program Files file.
9. **Which key enables Desktop WSL sessions on managed devices?** `disableWslSessions` = false under `HKLM\SOFTWARE\Policies\Claude`.
10. **How do you disable `--dangerously-skip-permissions`?** `permissions.disableBypassPermissionsMode`.
11. **What do login-enforcement keys block at startup?** Sessions using `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper`.
12. **Difference between `minimumVersion` and `requiredMinimumVersion`?** The first only blocks downgrades; the second refuses to start.
13. **Do claude.ai org model restrictions affect Bedrock sessions?** No; use managed settings.
14. **Who can open the Git providers page?** Owners only (not Admins).
15. **Does unlinking a GitHub account uninstall the app?** No; it may relink unless restricted or uninstalled.
16. **Where are Teams per-user spend numbers?** The analytics settings' usage/spend source, not the dashboard.
17. **Are gateway sessions HIPAA-eligible?** No.
18. **How do you verify policy is applied?** `/status` → Setting sources line.

## Flashcards

| Front | Back |
|---|---|
| macOS plist domain | `com.anthropic.claudecode` |
| Windows admin policy key | `HKLM\SOFTWARE\Policies\ClaudeCode` |
| Windows managed file | `C:\Program Files\ClaudeCode\managed-settings.json` |
| macOS managed file | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Lowest-priority source | HKCU registry |
| Server-managed refresh | Hourly |
| Desktop WSL key location | `HKLM\SOFTWARE\Policies\Claude` |
| WSL log search term | `[wslPolicyGate]` |
| Restrict permission rules to managed only | `allowManagedPermissionRulesOnly` |
| Sandbox on | `sandbox.enabled` |
| Network allowlist | `sandbox.network.allowedDomains` |
| Block user/project customizations | `strictPluginOnlyCustomization` |
| Admin hooks only | `allowManagedHooksOnly` |
| Pin login org | `forceLoginOrgUUID` |
| Limit providers | `allowedProviders` (v2.1.285+) |
| Turn off agent view | `disableAgentView` |
| Model picker filter | `availableModels` (+ `enforceAvailableModels`) |
| Effort cap | `maxEffortLevel` |
| Telemetry off | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` |
| GitHub allowlist toggle | Only allowed accounts can be linked |
| GitHub audit events | `github_app_installation_linked/unlinked` |
| Teams analytics URL | claude.ai/analytics |
| Console analytics URL | platform.claude.com/claude-code |
| Verify policy command | `/status` |
| Missing enterprise auth option fix | `claude update` |

> **Source inconsistencies flagged:** the fetched page had several broken/blank link fragments (e.g. "Some Claude Code features require a claude.ai account. aren't available…", "set … in either of those admin-only Windows sources" with the key elided in one place). Meaning was reconstructed from surrounding text.
