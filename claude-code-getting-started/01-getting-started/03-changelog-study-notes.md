# Changelog — Study Notes

> **Source:** [Claude Code changelog – Claude Code Docs](https://code.claude.com/docs/en/changelog)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail. The changelog is very long, so these notes cover only the newest portion (the first ~25,000 characters) and group it by theme.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

> ⚠️ **Source note:** the captured text lost the version headings, so individual entries can't be pinned to exact version numbers. Version references inside entries (v2.1.283, 2.1.334, 2.1.337, 2.1.339, 2.1.340, 2.1.341) suggest the newest releases are around **v2.1.34x**. I grouped the most recent roughly 5–6 releases by theme instead of listing ~15 versions. Run `/changelog` (formerly `/release-notes`) in Claude Code for version-by-version detail.

### Themes across recent releases

**1. Auto mode and permissions tightening.** Auto mode now checks edits to scripts that your hooks run. It ignores approvals from hooks that belong to skills, commands or agents. It treats sandboxed Bash like any other command (`sandbox.autoAllowBashIfSandboxed` no longer auto-approves). It blocks flagged MCP browser actions even when a rule allows them, and stops only programs Claude started. It asks more often when its safety check can't run. Warnings say its built-in safety check is ending in some setups, with a server-side check taking over. Accept-edits mode now asks before every `mv`. Headless runs need an allow rule like `Bash(mv *)`. `claude -p` exits with an error when auto mode couldn't check an action (opt out with `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`).

**2. Sandbox hardening.** Claude Code's own program is read-only inside the sandbox. Sandboxed commands can't read SSH or cloud logins by default (`sandbox.filesystem.allowRead`, `sandbox.credentials.preset`). On Linux, the system `bwrap`/`socat` are used (breaking). There's a macOS `sandbox.allowNewRepositories`, an admin-only exclusion setting, and invalid managed sandbox values now take effect instead of being ignored (breaking).

**3. Account and sign-in safety.** Prompts appear before a conversation continues under a different account or org (`--allow-account-switch`, `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`). `claude login/logout` now point to `claude auth login/logout`. Expired Team/Enterprise logins usually stop the session. New SSO options: Workforce Identity (Vertex), Entra ID (Foundry), Google sign-in.

**4. Enterprise admin controls.** `lockedEffortLevel`, `permissions.webFetchAllowRulesSkipAsk`, `customHeadersHelper` for gateway tokens, gateway audit events and `managed.require_loaded_settings`, and warnings about Desktop settings that go away on Dec 17, 2026.

**5. Self-hosted runners (many breaking changes).** New metrics and logs (queue wait, secret expiry, startup timing). Breaking changes to the git wrapper, `--base-dir`, `--hooks-dir`, system-prompt flags, Kubernetes-mounted config and `--trust-workspace false`. Wrapper scripts must pass on more variables.

**6. Observability (OpenTelemetry).** `OTEL_LOG_SYSTEM_PROMPTS`, `error.type`, `canonical_model`, per-request cost and context size, and failed-turn status. `OTEL_LOG_TOOL_DETAILS` now covers offered tools.

**7. Plugins, skills and MCP.** `/plugin install <git address>`. `/plugin install name@market` installs straight to user scope. Open sessions load new plugins on their own. Frontmatter over 64 KB doesn't load. "Run in background" for skills. `claude mcp get` redacts secrets. Background MCP results over 50,000 characters spill to a file.

**8. Workflows, plan mode and UX.** Resume failed workflows with `p` in `/workflows`. Plan mode decides for itself whether to use Explore/Plan agents. Planned actions are dropped after Claude asks you a question. `/release-notes` → `/changelog`. Shift-click selection. Notices are marked with ∷. Lower-case key hints. Ctrl+S to stash an unsent message.

**9. Surfaces.** VS Code "new look" (now the default, with Find, suggested tasks, terminal-output tools). Web/Remote Control: subagent message box, Compare against branch, folder picker, live output, Fast mode switch. Claude Tag is now GA on Team and Enterprise.

**10. Platform and models.** Ahead-of-time compiled binaries with new Linux start requirements. Windows Bash backslash handling now matches Git Bash. Haiku 5.5 on Bedrock/Vertex/Foundry. Automatic model fallback for cryptanalysis-flagged messages (e.g. Fable 5.2 → 5.1, Opus 5.5 → 5).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Changelog | Record of changes per release | A diary of what changed |
| 2 | `/changelog` | In-app viewer (was `/release-notes`), searchable | Reading the diary inside the app |
| 3 | Breaking change | Change that may break existing setups | A new rule that might break your game |
| 4 | Auto mode | Classifier-gated permission mode | A robot guard choosing what's safe |
| 5 | Server-side safety check | Replacement for auto mode's built-in check | The guard moves to headquarters |
| 6 | Accept edits `mv` rule | `mv` now requires approval | Ask before moving furniture |
| 7 | `Bash(mv *)` | Allow rule for headless runs | A permission slip for moving |
| 8 | Sandbox | Restricted environment for commands | A playpen |
| 9 | Credential hiding | Sandbox can't read saved logins by default | Keys locked away from the playpen |
| 10 | `sandbox.credentials.preset` | Controls credential access | Which keys the playpen can see |
| 11 | `sandbox.allowNewRepositories` | macOS: allow git clone/init in the sandbox | Letting kids start new toy sets |
| 12 | bwrap / socat | Linux sandbox helper programs | The playpen walls |
| 13 | Account switch dialog | Warns when continuing under another account | "Is this really your notebook?" |
| 14 | `claude auth login` | New home for login commands | The new front desk |
| 15 | Workforce Identity / Entra ID | Enterprise SSO for Vertex/Foundry | Company badge sign-in |
| 16 | `lockedEffortLevel` | Admin-locked effort | Boss sets how hard to try |
| 17 | `customHeadersHelper` | Command that adds request headers | A stamp on every letter |
| 18 | LLM gateway | Org proxy for model requests | A mailroom for messages to Claude |
| 19 | Self-hosted runner | Org-run machines executing cloud sessions | Your own factory floor |
| 20 | OpenTelemetry (OTEL) | Tracing/metrics export | Fitness tracker for Claude |
| 21 | `canonical_model` | Provider-neutral model name in telemetry | One nickname everywhere |
| 22 | Plugin git install | `/plugin install <git url>` | Getting a toy straight from the maker |
| 23 | 64 KB frontmatter cap | Oversized headers block loading | A label too big for the jar |
| 24 | MCP result spill | >50,000-char background results saved to file | Big parcels go to the garage |
| 25 | Workflow resume | `p` in `/workflows` restarts failed runs | Pick up the game where you lost |
| 26 | VS Code new look | Redesigned panel, now default | The room got repainted |
| 27 | Remote Control | Drive local sessions from claude.ai/code | A TV remote for your computer |
| 28 | Claude Tag GA | Slack integration out of beta | The Slack helper graduated |
| 29 | AOT binaries | Ahead-of-time compiled builds | Pre-baked bread, ready faster |
| 30 | Model fallback | Auto switch on flagged content | A substitute teacher steps in |

## Frameworks and mental models

**1. Read a changelog entry**
```
[Surface tag] Verb (Added/Changed/Removed/Reverted) + (breaking?) + what + how to opt out
```

**2. Theme radar**

| Theme | Direction |
|---|---|
| Safety (auto mode, sandbox) | Stricter defaults |
| Accounts | More confirmation |
| Enterprise | More admin levers |
| Runners | Many breaking changes, so read before updating |
| Observability | Richer telemetry |
| UX | Small polish |

**3. Before-you-update checklist (runner/admin)**: search for "breaking" → check git wrappers and env passthrough → verify sandbox/managed values (`claude doctor`) → update alerts that match changed log lines.

**4. Opt-out knobs seen**

| Change | Knob |
|---|---|
| Account dialog | `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` |
| Unchecked-action error | `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` |
| Attribution in user_id | `CLAUDE_CODE_ATTRIBUTION_HEADER=0` |
| VS Code new look | `claudeCode.newLook` off |
| Fine-grained streaming (GovCloud) | `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING=0` |

## Short quotes
1. "Changed /release-notes to /changelog, which shows what's new since your last update" — *recent release*
2. "Changed Claude Tag in Slack from beta to generally available on Team and Enterprise plans" — *recent release*
3. "Changed accept edits mode to ask before every mv" — *recent release*

## Q&A
1. **What's the new name for `/release-notes`?** `/changelog`. The old name still works.
2. **What's the overall direction of recent releases?** Stricter safety defaults and more admin control.
3. **What changed for sandboxed Bash in auto mode?** It's checked like any command; `autoAllowBashIfSandboxed` no longer approves it.
4. **Can sandboxed commands read SSH or cloud logins?** Not by default. Allow them with `sandbox.filesystem.allowRead` or the credentials preset.
5. **Why might a headless accept-edits run fail now?** `mv` needs approval. Add `Bash(mv *)`.
6. **What happens if you continue another account's session?** A prompt asks you to exit, switch, or continue in a copy.
7. **Where did `claude login` move?** `claude auth login`.
8. **How do admins lock effort?** `lockedEffortLevel` in managed settings.
9. **What does `customHeadersHelper` do?** It runs a command that adds headers, e.g. short-lived gateway tokens.
10. **How do you resume a failed workflow?** Press `p` in `/workflows`. Agents that finished don't rerun.
11. **What happens to large background MCP results?** Results over 50,000 characters are saved to a file.
12. **What's the status of Claude Tag?** GA on Team and Enterprise.
13. **Which model came to Bedrock/Vertex/Foundry?** Haiku 5.5.
14. **Who should read the "breaking" entries most closely?** Self-hosted runner and enterprise admins.
15. **Why can't these notes give exact versions?** The capture dropped the version headings.

## Flashcards

| Front | Back |
|---|---|
| In-app changelog | `/changelog` |
| New login command | `claude auth login` |
| Headless mv allow rule | `Bash(mv *)` |
| Sandbox credential control | `sandbox.credentials.preset` |
| macOS sandbox git clone | `sandbox.allowNewRepositories` |
| Disable account dialog | `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` |
| Lock effort | `lockedEffortLevel` |
| Gateway token headers | `customHeadersHelper` |
| OTEL system prompts | `OTEL_LOG_SYSTEM_PROMPTS` |
| Provider-neutral model name | `canonical_model` |
| Install plugin from git | `/plugin install <git address>` |
| Frontmatter size cap | 64 KB |
| MCP spill threshold | 50,000 characters |
| Resume workflow key | `p` in `/workflows` |
| Stash unsent message | Ctrl+S |
| Notice marker | ∷ |
| VS Code new-look setting | `claudeCode.newLook` |
| Claude Tag status | GA (Team/Enterprise) |
| Desktop settings cutoff | Dec 17, 2026 |
| Approx. latest version | ~v2.1.34x (inferred) |
