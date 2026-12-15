# All settings (settings reference) — Study Notes

> **Source:** [All settings – Claude Code Docs](https://code.claude.com/docs/en/settings-reference)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail. This is a very long reference; keys are grouped by theme and only the most important are covered.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### How the reference is organized
The page opens with an index of every `settings.json` key, each tagged with a **topic** and a **scope**. Scope labels: *Any file*, *User or managed*, *User, local, or managed*, *Managed*, *User*, and *Global config* (lives only in `~/.claude.json`). Each key entry then gives scope, type, default, per-session overrides and an example.

Topics: Model and responses · Permission settings · Sandbox settings · Memory and context · Interface and terminal · Plugins and skills · MCP · Hooks and automation · Authentication and providers · Git and attribution · Agents, sessions, worktrees · Remote, desktop, notifications · Privacy and telemetry · Updates and versioning · Enterprise and managed · Global config.

### Model and responses (highlights)
- `model` — starting model (alias or full ID). `--model` > `ANTHROPIC_MODEL` > key.
- `availableModels` — allowlist for selection; `availableModelsMatch` (managed) switches `prefix` vs `exact`; `deniedModels` (managed) blocks specific models even if allowed; `enforceAvailableModels` keeps the *Default* choice inside the allowlist.
- `fallbackModel` — ordered backups if primary overloaded; max three distinct models; no merging.
- `effortLevel` (`low`/`medium`/`high`/`xhigh`), `maxEffortLevel` (cap; lowest cap across scopes wins; `max` = no cap), `modelSettings` (per-model effort, cap, auto-compact window).
- `alwaysThinkingEnabled: false` turns extended thinking off; `MAX_THINKING_TOKENS` overrides per session. `showThinkingSummaries` shows summaries instead of a stub.
- `advisorModel`, `fastMode` / `fastModePerSessionOptIn`, `language` (free text, unvalidated), `outputStyle`, `modelOverrides` (map to e.g. Bedrock ARNs), `modelPicker` (custom picker rows; user/managed only), `modelPricing` (managed contracted rates), `promptCacheTtl` / `subagentPromptCacheTtl` (`5m`/`1h`), `switchModelsOnFlag`, `ultracode`.

### Permission settings (highlights)
- `permissions` object: `allow`, `ask`, `deny`, `additionalDirectories`, `defaultMode`, and block/deny toggles.
- `permissions.defaultMode`: `default` (alias `manual`), `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`. `auto` and `bypassPermissions` ignored from project/local files.
- `permissions.deny` also hides matching files from discovery/search — good for `.env` and secrets.
- `blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories` — a `true` in any file applies.
- `denyInsteadOfPrompting` (user/managed) — unattended sessions deny instead of waiting; ends a turn after 20 consecutive refusals in auto mode.
- `disableBypassPermissionsMode: "disable"`, `disableAutoMode: "disable"`, `allowManagedPermissionRulesOnly` (managed), `autoMode` (classifier rules) and `autoMode.classifyAllShell`, `useAutoModeDuringPlan`, `skipDangerousModePermissionPrompt`.

### Sandbox settings (highlights)
- `sandbox.enabled` (default false) isolates Bash on macOS, Linux, WSL2. `failIfUnavailable` refuses to start instead of silently running unsandboxed.
- `autoAllowBashIfSandboxed` — default changed to **false** in v2.1.324 (was true).
- `excludedCommands` — run outside sandbox; certain shapes (redirects, `sudo`, subshells) still stay sandboxed.
- `allowUnsandboxedCommands` (default true) — whether Claude may retry outside the sandbox.
- `filesystem.allowWrite/denyWrite/denyRead/allowRead`; path prefixes `/`, `~/`, `./`. On Linux/WSL2 only a trailing `/**` works reliably in write lists, and non-existent paths have no effect.
- `filesystem.disabled` keeps only network isolation — risky.
- `network.allowedDomains/deniedDomains`, `strictAllowlist`, `allowManagedDomainsOnly` (managed), proxy ports, `tlsTerminate` (experimental), Unix sockets, `allowLocalBinding`, `allowMachLookup`.
- `credentials` — `preset` (`standard` hides `~/.ssh`, `~/.aws` etc.), `files` and `envVars` entries with `deny` or `mask` modes (with `extract`, `decode: "jwt"`, `injectHosts`), `awsPairs`, `sigv4`.

### Memory and context (highlights)
`autoCompactEnabled`, `autoCompactWindow` (≥100000 tokens), `autoMemoryEnabled`, `autoMemoryDirectory`, `bashOutputMaxChars` (default 30,000; clamped 4,000–128,000), `claudeMd` (managed org-wide CLAUDE.md text), `claudeMdExcludes`, `fileCheckpointingEnabled` (for `/rewind`), `plansDirectory`, and `env`.

### The `env` key
Sets variables for every session and subprocess; overwrites shell exports; `""` cancels a shell export. Project/local `env` waits for trust and **cannot** set sensitive variables (config dirs like `CLAUDE_CONFIG_DIR`/`HOME`/`TMPDIR`, Windows system vars, OAuth tokens, telemetry-on/exporter/endpoint vars) — only "off" telemetry values are honored there (since v2.1.282). Values are plain text, so use `apiKeyHelper` / `otelHeadersHelper` for secrets.

### Other themes (brief)
- **Interface:** `theme`, `editorMode` (vim), `tui`, `viewMode`, `verbose`, `statusLine`, `spinnerTipsEnabled`, `spinnerVerbs`, `prefersReducedMotion`, `timeFormat`, `voice`.
- **Plugins & skills:** `enabledPlugins`, `extraKnownMarketplaces`, `strictKnownMarketplaces`, `strictPluginOnlyCustomization`, `skillOverrides`, `disableSkillShellExecution`.
- **MCP:** `allowedMcpServers`, `deniedMcpServers`, `enableAllProjectMcpServers`, `enabledMcpjsonServers`, `disabledMcpjsonServers`, `managedMcpServers`.
- **Hooks:** `hooks`, `disableAllHooks`, `allowManagedHooksOnly`, `allowedHttpHookUrls`.
- **Auth:** `apiKeyHelper`, `forceLoginMethod`, `forceLoginOrgUUID`, `awsAuthRefresh`, `gcpAuthRefresh`, `allowedProviders`.
- **Git:** `attribution` (`commit`, `pr`), `includeGitInstructions`, `prUrlTemplate`; `includeCoAuthoredBy` is deprecated.
- **Worktrees/agents:** `worktree.baseRef`, `sparsePaths`, `symlinkDirectories`, `agent`, `teammateMode`.
- **Updates:** `autoUpdatesChannel`, `minimumVersion`, `requiredMinimumVersion`/`requiredMaximumVersion` (managed).
- **Privacy:** `cleanupPeriodDays`, `feedbackSurveyRate`.
- **Enterprise:** `policyHelper`, `forceRemoteSettingsRefresh`, `managedSourcesBehavior`, `disableSideloadFlags`.
- **Deprecated/removed:** `disableArtifact`, `keybindingFlavor`, `permissionExplainerEnabled` (v2.1.257), `taskOutputMaxChars` (v2.1.277), `teammateDefaultModel` (v2.1.234).

> ⚠️ **Source/capture notes:** the fetch was truncated at 100,000 characters, so later sections (much of interface, plugins, MCP, hooks, auth detail) were covered from the index only. Several entries on the fetched page had missing lead-in words or link text (e.g. the `model` and `effortLevel` entries began mid-sentence), so a few details are inferred from surrounding text. The page's version numbers (e.g. v2.1.3xx) and model names (Opus 5.5, Fable 5.2) are reported as shown.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Settings index | Table of every key with topic and scope | The table of contents for all switches |
| 2 | Scope "Any file" | Key works in user, project, local, managed | A rule you can write on any notebook |
| 3 | Scope "Managed" | Key only honored from org policy | Only the principal can set it |
| 4 | Scope "User or managed" | Repos can't set it for you | Only you or the boss can choose |
| 5 | Global config | Key lives only in `~/.claude.json` | A setting in Claude's private diary |
| 6 | Per-session override | Flag/env var beating the key for one run | Today-only exception |
| 7 | `model` | Starting model | Which brain Claude wakes up with |
| 8 | `availableModels` | Allowlist of selectable models | Menu of allowed flavors |
| 9 | `deniedModels` | Managed blocklist of models | Flavors taken off the menu |
| 10 | `availableModelsMatch` | `prefix` vs `exact` ID matching | "Any chocolate" vs "only this chocolate" |
| 11 | `fallbackModel` | Ordered backup models | Substitute players on the bench |
| 12 | `effortLevel` | Default reasoning depth | How hard Claude thinks |
| 13 | `maxEffortLevel` | Effort cap; lowest wins | A speed limit for thinking |
| 14 | `modelSettings` | Per-model effort/cap/window | Different rules for each brain |
| 15 | `alwaysThinkingEnabled` | `false` disables extended thinking | Telling Claude not to daydream first |
| 16 | `promptCacheTtl` | Cache lifetime 5m or 1h | How long Claude remembers the page it read |
| 17 | `permissions.defaultMode` | Starting permission mode | Default level of "ask me first" |
| 18 | `denyInsteadOfPrompting` | Refuse instead of waiting on prompts | Saying "no" when no grown-up is around |
| 19 | `disableBypassPermissionsMode` | Forbid bypass mode | Locking the "no rules" door |
| 20 | `blockWritesOutsideWorkingDirectories` | File tools can't write outside workspace | Only draw inside your own paper |
| 21 | `sandbox.enabled` | OS-level isolation for Bash | A playpen for commands |
| 22 | `autoAllowBashIfSandboxed` | Skip prompts for sandboxed commands | Free play inside the playpen |
| 23 | `sandbox.network.allowedDomains` | Hosts sandboxed commands may reach | Friends' houses you may visit |
| 24 | `sandbox.credentials` mask | Replace secrets with fakes, inject real on egress | Showing a toy key, using the real one at the door |
| 25 | `env` | Variables for sessions/subprocesses | Notes stuck to every helper's back |
| 26 | Ignored env vars | Sensitive vars project files can't set | Rules a stranger's note can't change |
| 27 | `apiKeyHelper` | Command that generates the API credential | A machine that prints today's password |
| 28 | `bashOutputMaxChars` | Inline output limit before spilling to file | How much of a story Claude reads aloud |
| 29 | `claudeMd` (managed) | Org-wide CLAUDE.md injected | A school-wide rule poster |
| 30 | Deprecated keys | Kept for compatibility, replaced elsewhere | Old switches that don't do much now |

## Frameworks and mental models

**1. Read a key entry in five lines**
```
Scope → Type → Default → Per-session overrides → Example
```

**2. Scope labels decode**

| Label | Can a repo set it? |
|---|---|
| Any file | Yes |
| User, local, or managed | Not the shared file |
| User or managed | No |
| Managed | No (admins only) |
| Global config | Only `~/.claude.json` |

**3. Model control stack**
```
availableModels (allow) ─┐
deniedModels (block) ────┼─► what you can pick
enforceAvailableModels ──┘   └─ Default stays in list
model → starting pick; fallbackModel → if overloaded
effortLevel / maxEffortLevel / modelSettings → how hard it thinks
```

**4. Override order examples**

| Behavior | Strongest → weakest |
|---|---|
| Model | `--model` > `ANTHROPIC_MODEL` > `model` key |
| Effort | `CLAUDE_CODE_EFFORT_LEVEL` > `--effort` > `effortLevel` |
| Cache TTL | `FORCE_PROMPT_CACHING_5M` > `CLAUDE_CODE_PROMPT_CACHE_TTL` > key > `ENABLE_PROMPT_CACHING_1H` |

**5. Sandbox layers**

| Layer | Keys |
|---|---|
| On/off | `enabled`, `failIfUnavailable` |
| Prompting | `autoAllowBashIfSandboxed`, `allowUnsandboxedCommands` |
| Files | `filesystem.*` |
| Network | `network.*` |
| Secrets | `credentials.*` |

**6. Where secrets should go**
```
Plain env block?  ✗ (plain text, reaches all subprocesses)
apiKeyHelper / otelHeadersHelper  ✓
sandbox.credentials mask/deny  ✓ for sandboxed commands
permissions.deny Read(./.env)  ✓ for Claude's file tools
```

## Short quotes
1. A model ID entry "also permits later versions that extend it" — *availableModels*
2. "Claude Code doesn't check the value" — *language*
3. "When several scopes set a cap, the lowest applies" — *maxEffortLevel*
4. "Values here are plain text in the settings file" — *How env values interact with your shell*
5. "Use this key only for workloads you trust." — *sandbox.filesystem.disabled*

## Q&A
1. **What does each index row tell you?** Key, short description, topic, scope.
2. **What does scope "Global config" mean?** The key applies only from `~/.claude.json`.
3. **How do you block one model version while allowing its family?** Add it to `deniedModels` (managed) or use `availableModelsMatch: "exact"`.
4. **Why add `enforceAvailableModels`?** Without it, the Default option can still resolve to a model outside `availableModels`.
5. **How many fallback models are kept?** At most three distinct allowed models.
6. **Which effort cap wins across scopes?** The lowest.
7. **How do you turn extended thinking off?** `alwaysThinkingEnabled: false` (or `MAX_THINKING_TOKENS=0` for one session).
8. **Which `defaultMode` values are ignored in project files?** `auto` and `bypassPermissions`.
9. **What does `permissions.deny` do beyond blocking reads?** Excludes matching files from discovery and search.
10. **What changed about `autoAllowBashIfSandboxed`?** Default became false in v2.1.324.
11. **What does `sandbox.failIfUnavailable` prevent?** Silently running unsandboxed when the sandbox can't start.
12. **Why is `filesystem.disabled` risky?** Sandboxed commands can then write anywhere, including settings and startup files, and widen their own access.
13. **What does credential `mask` mode do?** Gives sandboxed commands a fake value; the proxy swaps in the real one for allowed hosts.
14. **Can a project `env` block enable telemetry?** No — only "off" values are honored from project/local settings.
15. **How do you cancel a shell-exported variable via settings?** Set it to `""` in `env`.
16. **Default inline Bash output limit?** 30,000 characters; tunable via `bashOutputMaxChars`.
17. **What replaced `includeCoAuthoredBy`?** `attribution`.

## Flashcards

| Front | Back |
|---|---|
| Starting model key | `model` |
| Model allowlist | `availableModels` |
| Managed model blocklist | `deniedModels` |
| Exact vs prefix matching | `availableModelsMatch` |
| Backup models | `fallbackModel` |
| Effort values | low / medium / high / xhigh |
| Effort cap key | `maxEffortLevel` |
| Per-model effort | `modelSettings` |
| Disable thinking | `alwaysThinkingEnabled: false` |
| Cache lifetime options | `5m`, `1h` |
| Response language | `language` (unvalidated) |
| Permission modes | default/manual, acceptEdits, plan, auto, dontAsk, bypassPermissions |
| Lock bypass mode | `permissions.disableBypassPermissionsMode: "disable"` |
| Only managed permission rules | `allowManagedPermissionRulesOnly` |
| Turn on sandbox | `sandbox.enabled: true` |
| Refuse to run unsandboxed | `sandbox.failIfUnavailable` |
| Pre-allow hosts | `sandbox.network.allowedDomains` |
| Hide `~/.ssh`, `~/.aws` | `sandbox.credentials.preset: "standard"` |
| Org-wide CLAUDE.md | `claudeMd` (managed) |
| Skip some CLAUDE.md files | `claudeMdExcludes` |
| Compaction threshold | `autoCompactWindow` (≥100000) |
| Generate API key | `apiKeyHelper` |
| Commit/PR trailer | `attribution` |
| Turn off all hooks | `disableAllHooks` |
| Minimum required version | `requiredMinimumVersion` (managed) |
| Transcript retention | `cleanupPeriodDays` |
