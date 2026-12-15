# Deploy managed settings — Study Notes

> **Source:** [Deploy managed settings – Claude Code Docs](https://code.claude.com/docs/en/managed-settings)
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

### What managed settings are
Managed settings are the organization-wide policy pushed to every developer machine. They sit at the top of the settings hierarchy: user, project, local and `--settings` values can't override them. A few keys are exceptions, where a stricter value from a lower level still counts (e.g. effort caps, opt-outs). The page is written for admins who deploy policy or debug why a policy isn't applying.

### Quickest path: a managed settings file
1. Write `managed-settings.json` in the same JSON shape as `settings.json`. The example on the page denies reads of `.env` and `secrets/**`, disables bypass mode (`disableBypassPermissionsMode`) and sets `allowManagedPermissionRulesOnly`.
2. Place it in the OS system directory:
   - macOS: `/Library/Application Support/ClaudeCode/managed-settings.json`
   - Linux/WSL: `/etc/claude-code/managed-settings.json`
   - Windows: `C:\Program Files\ClaudeCode\managed-settings.json`
3. Verify with `/status` → the *Setting sources* line should say *Enterprise managed settings (file)*. Then roll out fleet-wide.

### Choosing a delivery mechanism
Four mechanisms, all carrying the same keys:
- **Server-managed** (claude.ai admin console or self-hosted gateway) — fetched at startup, polled hourly.
- **MDM / OS policy** (macOS profile, Windows HKLM registry via Jamf, Intune, Group Policy) — read at startup, rechecked every 30 minutes.
- **File-based** (`managed-settings.json`) — read at startup, reloaded on file change.
- **HKCU registry** (Windows/WSL) — user-writable fallback, used only when nothing administrative sits above it.

MDM + file = "endpoint-managed" (stored on the device). A few keys are tied to specific sources: delivery controls (`policyHelper`, `wslInheritsWindowsSettings`, `managedSourcesBehavior`), gateway login keys, and sign-in keys (`enforceAnthropicSignIn`, `allowedAdminConsoleOrgUUIDs`). One file/profile = one policy; for different groups, deploy different files, or use per-group server policy (Enterprise) or a gateway with IdP groups.

### Where and when policy applies
- Local surfaces (terminal, VS Code, JetBrains, Desktop Code tab, Agent SDK) read all sources — the SDK even when `settingSources` excludes user/project/local.
- Anthropic-hosted cloud sessions can't see device files, so they need server-managed settings. Self-hosted runners also read the image's file.
- Claude Tag sessions don't get server-managed settings.
- Cowork sessions never fetch server-managed settings; locally they read device MDM/file; full-VM sandbox and remote Cowork have no device policy.
- Most changes reach running sessions without restart; `forceRemoteSettingsRefresh`, `requiredMinimumVersion` and `policyHelper` changes wait for next start. Changes like hooks or env may need developer approval. `requiredMinimumVersion` blocks old binaries from starting but doesn't kill running sessions.

### Storage locations
- macOS profile: domain `com.anthropic.claudecode`.
- Windows HKLM: value `Settings` (REG_SZ / REG_EXPAND_SZ) under `HKLM\SOFTWARE\Policies\ClaudeCode`; HKCU uses the same path under HKCU.
- Files: `managed-settings.json`, optional `managed-settings.d/`, and `managed-mcp.json`. The legacy `C:\ProgramData\ClaudeCode\` path is **not** read. Symlinks work; a link pointing outside the system dir triggers a warning in `/status` and `claude doctor`.

### Splitting a policy across teams
Use `managed-settings.d/*.json` drop-ins, merged after the main file in alphabetical order (use numeric prefixes like `10-`, `20-`). Hidden and non-`.json` files ignored. Scalars: later wins. Lists: union, de-duplicated. Nested blocks: merged per key. Some keys (`fallbackModel`, `modelPicker`, same-named `extraKnownMarketplaces`/`managedMcpServers` entries) are replaced whole.

### Combining multiple managed sources
`managedSourcesBehavior`:
- `"first-wins"` (default): use the highest-ranked source that has at least one policy key; skip the rest silently (visible in `/status`).
- `"merge"` (v2.1.242+): apply all admin sources; lists union, locks take strictest, other values from highest rank.

Ranking: 1) remote/server-managed, 2) MDM (plist/HKLM), 3) files (+ drop-ins), 4) HKCU. A "policy key" is anything except the two control keys; a file with only control keys doesn't count. HKCU is never used under a present admin document (one that sets any non-null key, or exists but can't be read).

**Cross-source keys** read from every admin source even under first-wins include: sandbox lock keys (`allowManagedDomainsOnly`, `allowManagedReadPathsOnly`), `allowManagedMcpServersOnly`, `deniedMcpServers`, `disableClaudeAiConnectors`, `disableDirectMcpSkills`, sandbox binary paths, `enableArtifact`, `maxEffortLevel` (lowest cap wins), `forceRemoteSettingsRefresh`, and `env` (merged per variable, v2.1.223+).

**Login keys** (`forceLoginOrgUUID`, `forceLoginMethod`, gateway keys, `allowedAdminConsoleOrgUUIDs`) come from MDM or file ahead of remote settings; set them in MDM/file, not only the console.

Turning on `"merge"`: set it in the highest-ranked source; lower sources can't opt themselves in. Caution — it lets lower sources add allow rules and hooks, so only enable when every source is admin-controlled.

### Policy helper and embedding hosts
- `policyHelper`: an executable that computes managed settings at startup; its emitted `managedSettings` becomes the session's only managed settings.
- Parent settings: hosts (Desktop, IDE, SDK apps) can pass `managedSettings`. Ignored when any admin source exists, unless `parentSettingsBehavior` is `"merge"`; even then only restrictive values are kept, though host allow rules/allowlists still pass unless `allowManaged*Only` locks are set.

### Cowork folder access
With `allowManagedPermissionRulesOnly`, Cowork's own folder allow rules are dropped, so writes look blocked. Fix: add allow rules such as `Edit(~/CoworkProjects/**)` to the managed source actually in use (on MDM fleets, the MDM policy).

### What developers can still change
Defaults like `model`, `fallbackModel`, `permissions.defaultMode`, `effortLevel`, `autoCompactWindow` can be changed by flags/commands/env. Limit with `deniedModels`/`availableModels`(+`enforceAvailableModels`), `disableBypassPermissionsMode`, `maxEffortLevel`, or a managed `env` value. Limits: local admins can edit the policy itself; the server cache can be tampered with; other tools calling the API aren't bound; developers can add to allow lists unless locks are set.

### Verifying and debugging
- `/status` shows the selected source: `(remote)`, `(plist)`/`(HKLM)`, `(file)`/`(drop-ins)`, `(…, merged)`, `(HKCU)`, `(parent process)`, `(helper)`, plus skipped/partly applied sources.
- `claude doctor` lists dropped entries. Invalid entries are repaired or dropped with warnings; unparseable admin JSON makes Claude Code **refuse to start**. Absent sources, empty files (`{}`), and bad HKCU values don't block launch. Permission-denied reads skip the source; other I/O errors exit.

### Fail-closed keys
Invalid values for single-restrictive-value keys read as their restrictive value (v2.1.282+). Allowlists like `allowedMcpServers`, `allowedProviders`, `availableModels`, `strictKnownMarketplaces` become empty lists; `crossSessionInbound` → refuse. Exceptions: `null` removes a key; invalid `disableAllHooks` is dropped; quoted booleans are accepted with a notice; denylists that are wholly invalid are dropped (blocking everything would overreach); `requiredMinimumVersion`/`requiredMaximumVersion` fail **open**. Unreadable deny lists withhold their matching allow lists. Inside `sandbox`, fields are validated individually (v2.1.283+), defaulting to the strictest state, except `failIfUnavailable`, which is dropped.

### Managed-only keys
Examples: `allowManagedHooksOnly`, `allowManagedPermissionRulesOnly`, `allowManagedMcpServersOnly`, `blockedMarketplaces`, `strictKnownMarketplaces`, `channelsEnabled`, `disableSideloadFlags`, `forceRemoteSettingsRefresh`, `managedMcpServers`, `policyHelper`, `strictPluginOnlyCustomization`, `wslInheritsWindowsSettings`. Org-wide Remote Control/cloud sessions are toggled by an Owner in admin settings; `disableRemoteControl` works per device.

### Telemetry
Set `"env": {"DISABLE_TELEMETRY": "1"}` in managed settings to turn operational telemetry off org-wide. Side effect: it also stops data feeding org usage analytics.

### Source inconsistencies flagged
- The fetched text had several broken cross-reference fragments (e.g. missing link labels, run-together key names like `permissionsattribution`), so some sentences were hard to parse.
- The page says the default is to use only one source, yet a long list of keys is read across all sources — "first-wins" is not as absolute as the name suggests.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Managed settings | Org policy at the highest settings precedence | The school rules that beat house rules |
| 2 | `managed-settings.json` | File-based policy in a system directory | A rule sheet pinned to every desk |
| 3 | Server-managed settings | Policy fetched from claude.ai console or gateway | Rules sent by the head office |
| 4 | MDM / OS policy | Policy via macOS profile or HKLM registry | The janitor installs the rules on each computer |
| 5 | HKCU fallback | User-writable registry source, lowest rank | A sticky note that only counts if nothing else exists |
| 6 | Endpoint-managed | MDM + file policies stored on device | Rules kept inside your own backpack |
| 7 | `/status` Setting sources | Shows which managed source is active | Asking "whose rules am I following?" |
| 8 | `claude doctor` | Lists dropped/invalid entries and sources | A checkup that finds broken rules |
| 9 | `managed-settings.d/` | Drop-in folder merged alphabetically | Many teams each adding a page to the rulebook |
| 10 | Merge rules | Scalars replace, lists union, blocks merge per key | Newer word wins, lists get combined |
| 11 | `managedSourcesBehavior` | Chooses first-wins or merge across sources | Pick one teacher, or listen to all teachers |
| 12 | First-wins | Use top-ranked source with a policy key | Only the top boss's list counts |
| 13 | Merge | Combine all admin sources by key kind | All bosses' lists stitched together |
| 14 | Policy key | Any key except the two control keys | A real rule, not a rule about rules |
| 15 | Admin source | Remote, MDM, or file — not HKCU | Rules from grown-ups only |
| 16 | Present admin document | Sets a non-null key or exists unreadably | A rulebook on the desk, even if smudged |
| 17 | Cross-source keys | Keys read from every admin source anyway | Safety rules everyone must hear |
| 18 | Locks | Keys that make only managed values count | A padlock on the rule list |
| 19 | `allowManagedPermissionRulesOnly` | Only managed permission rules apply | Only the principal's yes/no list counts |
| 20 | Login keys | `forceLoginOrgUUID`, `forceLoginMethod`, gateway keys | Which door you're allowed to sign in through |
| 21 | `policyHelper` | Executable computing policy at startup | A robot that writes today's rules |
| 22 | Parent settings | Policy passed by an embedding host app | Rules from the app that opened Claude |
| 23 | `parentSettingsBehavior` | Whether host settings merge under policy | Letting the babysitter add rules |
| 24 | Fail closed | Invalid value read as most restrictive | When in doubt, say no |
| 25 | Fail open | Invalid value dropped (version keys) | When in doubt, ignore the broken rule |
| 26 | Refuse to start | Unparseable admin JSON blocks launch | A torn rulebook stops class |
| 27 | `requiredMinimumVersion` | Blocks outdated binaries from starting | You must be this tall to ride |
| 28 | `forceRemoteSettingsRefresh` | Startup waits for a fresh remote fetch | Don't start until you've got today's memo |
| 29 | `maxEffortLevel` | Caps effort; lowest cap anywhere wins | A speed limit nobody can raise |
| 30 | `managedMcpServers` | Provides MCP servers to every user | Free toys handed to everyone |
| 31 | `strictKnownMarketplaces` | Allowlist of plugin marketplace sources | Only shop at approved stores |
| 32 | `wslInheritsWindowsSettings` | WSL reads the Windows policy chain | Linux room follows the Windows house rules |
| 33 | `DISABLE_TELEMETRY` | Env var that stops operational telemetry | Turning off the reporting walkie-talkie |
| 34 | Cowork | Desktop app mode running on Claude Code | A shared workspace helper inside Desktop |

## Frameworks and mental models

**1. Delivery mechanism chooser**

| Situation | Mechanism |
|---|---|
| One central console, claude.ai org, cloud sessions | Server-managed |
| Fleet already under Jamf/Intune/GPO | MDM / OS policy |
| No MDM, Linux, custom images | File-based |
| Can't write HKLM | HKCU (weakest) |

**2. Source ranking (highest first)**
```
1. Remote (claude.ai / gateway)
2. MDM (plist / HKLM)
3. Files (managed-settings.json + .d/)
4. HKCU  ── only if no admin document above
```

**3. How keys combine under "merge"**

| Key kind | Result |
|---|---|
| Lists | Union |
| Locks | Strictest wins |
| Restriction allowlists | Whole list from top source |
| Top-source-only keys | Lower ignored |
| Scalars | Top source that sets it |

**4. Drop-in merge rules**
```
managed-settings.json → 10-*.json → 20-*.json …
scalar: last wins | list: union | object: deep merge | some keys: replaced whole
```

**5. Debug flow**
```
Policy not applying?
 ├─ /status → is "Enterprise managed settings (…)" shown?
 │    ├─ no → check path & that file has a policy key; run claude doctor
 │    └─ yes, wrong source → check ranking / first-wins vs merge
 └─ claude doctor → invalid / dropped entries
```

**6. Invalid-value outcomes**

| Case | Outcome |
|---|---|
| Unparseable admin file | Refuse to start |
| Single restrictive key invalid | Read as restrictive |
| Allowlist invalid | Empty allowlist |
| Denylist wholly invalid | Dropped with warning |
| Version keys invalid | Dropped (fail open) |
| `null` | Key removed |

## Short quotes
1. "no user, project, local, or --settings value overrides them" — *Intro*
2. "Claude Code by default uses one and ignores the others." — *Choose a delivery mechanism*
3. "managed settings bind Claude Code only." — *What a developer can change*
4. "The HKCU registry is user-writable and isn't one." — *How Claude Code combines managed sources*
5. "fail open by design: an invalid value is dropped rather than enforced." — *Keys that fail closed*

## Q&A
1. **Where does the managed file go on Linux?** `/etc/claude-code/managed-settings.json`.
2. **How do you confirm it applied?** `/status` → Setting sources shows *Enterprise managed settings (file)*.
3. **What are the four delivery mechanisms?** Server-managed, MDM/OS, file-based, HKCU.
4. **How often is server-managed policy polled?** Hourly, after a startup fetch.
5. **What's the default for multiple sources?** `"first-wins"` — highest-ranked source with a policy key.
6. **Why be careful with `"merge"`?** Lower sources can add allow rules and hooks; only use if all are admin-controlled.
7. **Can a lower source opt into merge?** No; the key is read only from the highest-ranked source.
8. **Do cloud sessions read device files?** Anthropic-hosted ones don't; use server-managed settings.
9. **Which Windows path is not read?** The legacy `C:\ProgramData\ClaudeCode\`.
10. **How are drop-in files ordered?** Alphabetically after `managed-settings.json`.
11. **Where should login keys be set?** In MDM or the managed file — they win over remote.
12. **What happens if admin JSON is unparseable?** Claude Code refuses to start.
13. **What does fail closed mean for `allowedMcpServers`?** Treated as an empty allowlist; user-added servers blocked.
14. **Why does Cowork lose folder writes?** `allowManagedPermissionRulesOnly` drops its host-supplied allow rules.
15. **How do you fix it?** Add `Edit(...)` allow rules for those folders in the active managed source.
16. **How do you turn telemetry off org-wide?** `env.DISABLE_TELEMETRY = "1"` in managed settings.
17. **Can a developer lower `maxEffortLevel`?** Yes, lower only; nobody can raise it.
18. **Does `requiredMinimumVersion` kill running sessions?** No, it only blocks startup.

## Flashcards

| Front | Back |
|---|---|
| macOS managed file path | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Windows managed file path | `C:\Program Files\ClaudeCode\managed-settings.json` |
| HKLM key | `HKLM\SOFTWARE\Policies\ClaudeCode`, value `Settings` |
| macOS preference domain | `com.anthropic.claudecode` |
| Verify command | `/status` |
| Find dropped entries | `claude doctor` |
| Drop-in folder | `managed-settings.d/` |
| Default source behavior | `first-wins` |
| Merge opt-in key | `managedSourcesBehavior: "merge"` |
| Top-ranked source | Remote / server-managed |
| MDM recheck interval | 30 minutes |
| Is HKCU an admin source? | No |
| Lists under merge | Union |
| Locks under merge | Strictest value |
| Lock for permission rules | `allowManagedPermissionRulesOnly` |
| Lock for MCP allowlist | `allowManagedMcpServersOnly` |
| Startup-computed policy | `policyHelper` |
| Host-supplied policy | Parent settings |
| Invalid allowlist becomes | Empty allowlist |
| Version keys on invalid | Fail open (dropped) |
| `null` value effect | Removes the key |
| Telemetry off | `DISABLE_TELEMETRY=1` in `env` |
| Block sideloading flags | `disableSideloadFlags` |
| Force fresh remote fetch | `forceRemoteSettingsRefresh` |
| WSL uses Windows policy | `wslInheritsWindowsSettings` |
