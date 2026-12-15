# Automate actions with hooks — Study Notes

> **Source:** [Automate actions with hooks – Claude Code Docs](https://code.claude.com/docs/en/hooks-guide)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source caveat:** A few phrases were missing from the captured text (e.g. the order of the "most restrictive decision" list is shown only as "deny…allow", the setting that raises the Stop-hook cap isn't named, and part of the "Check what a hook did" list is cut). Treat those spots as unverified. The page also notes that a "mod" can approve a call your hook blocked in some unmanaged setups, which seems to contradict the statement that a hook's deny holds in every mode — read both sections in the source.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What hooks are
Hooks are your own commands (or HTTP calls, MCP tool calls, prompts, agents) that Claude Code runs at fixed points in its lifecycle. They give **deterministic** control: things always happen, instead of hoping the model remembers. Use them to enforce rules, automate chores, and plug into existing tools. The full schemas live in the Hooks reference; this page is the practical guide.

### First hook
Add a `hooks` block to `~/.claude/settings.json`. Example: a `Notification` hook with an empty matcher that pops a desktop notification (`osascript` on macOS, `notify-send` on Linux, a PowerShell message box on Windows). Each event is a key inside one `hooks` object — add siblings, don't overwrite. Check with `/hooks`; test by switching to manual mode (`Shift+Tab`) and triggering a permission prompt. You can also ask Claude to write the hook.

### Common recipes
- **Notifications:** matchers like `permission_prompt`, `idle_prompt`, `auth_success`, elicitation types, `agent_needs_input`, `agent_completed`, `quota_auto_resume_*`.
- **Auto-format:** `PostToolUse` with matcher `Edit|Write`, pull the path with `jq` and run Prettier. Silent on success.
- **Protect files:** `PreToolUse` script that checks the path against patterns (`.env`, `package-lock.json`, `.git/`) and exits `2` with a reason on stderr. Needs `chmod +x`. Shell commands can still touch files, so add permission deny rules or sandboxing too.
- **Re-inject context after compaction:** `SessionStart` with matcher `compact`; anything echoed to stdout goes into Claude's context.
- **Audit config:** `ConfigChange` hook appending JSON lines to a log; matcher by source (`user_settings`, `project_settings`, `local_settings`, `policy_settings`, `skills`).
- **Reload env:** `SessionStart` + `CwdChanged` running `direnv export bash > "$CLAUDE_ENV_FILE"`; or `FileChanged` with literal filenames like `.envrc|.env`.
- **Auto-approve prompts:** `PermissionRequest` with a narrow matcher (e.g. `ExitPlanMode`) printing JSON with `behavior: "allow"` (plus `updatedInput` for that tool). Can also set a mode via `updatedPermissions` / `setMode`. Never use an empty or `.*` matcher here.

### How hooks work
Events fire at lifecycle points and all matching hooks run **in parallel**. Major events: `SessionStart`, `Setup`, `UserPromptSubmit`, `UserPromptExpansion`, `PreSkillShellCommand`, `PreToolUse`, `PermissionRequest`, `PermissionDenied`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `Notification`, `MessageDisplay`, `SubagentStart/Stop`, `TaskCreated/Completed`, `Stop`, `StopFailure`, `Interrupt`, `TeammateIdle`, `InstructionsLoaded`, `ConfigChange`, `CwdChanged`, `DirectoryAdded`, `FileChanged`, `WorktreeCreate/Remove`, `PreCompact/PostCompact`, `PreModelSwitch/PostModelSwitch`, `Elicitation`, `ElicitationResult`, `SessionEnd`. Hook types: `command`, `http`, `mcp_tool`, `prompt`, `agent` (experimental).

### Combining hooks
When several `PreToolUse` hooks decide, the most restrictive wins (deny beats allow). Side effects of other hooks (like logging) still happen.

### Input and output
Input arrives as JSON on stdin: shared fields (`session_id`, `cwd`, `hook_event_name`) plus event data (`tool_name`, `tool_input`, prompt text, source…). Output options:
- **Exit 0** = no objection (for `PreToolUse` it does *not* approve; normal permissions apply). For some events, plain stdout is added to context.
- **Exit 2** = block; stderr becomes feedback (or is shown to the user, depending on event). Some events can't be blocked.
- **Other codes** = usually non-blocking error, unless `onFailure: "block"`.
- **Exit 0 + JSON** = structured control, e.g. `hookSpecificOutput.permissionDecision` of `deny`, `ask`, `allow` (and `defer` in some SDK modes). `UserPromptSubmit` uses `hookSpecificOutput.additionalContext`. Pick either exit-2 or JSON per hook.

### Matchers and `if`
Without a matcher, a hook fires on every occurrence. Each event matches a specific field (tool name, session source, notification type, agent type, error type…). `|` or `,` separate alternatives; regex works, e.g. `mcp__github__.*`. Some events (`Stop`, `UserPromptSubmit`, `CwdChanged`…) ignore matchers. The `if` field adds permission-rule-style filters like `Bash(git *)` on tool events; it checks subcommands, but it's best-effort, so use permissions for real enforcement. Remember Claude can change files via Bash too — use a `Stop` scan or match `Bash|PowerShell` for full coverage.

### Where hooks live
User `~/.claude/settings.json`, project `.claude/settings.json` (shareable), `.claude/settings.local.json` (private), managed policy, plugin `hooks/hooks.json`, skill or subagent frontmatter. `"disableAllHooks": true` turns them off (managed hooks still run unless disabled there). Edits are usually picked up live.

### Prompt, agent and HTTP hooks
- **Prompt hooks:** one model call returning `{"ok": true/false, "reason"}`. On `Stop`, `false` makes Claude keep working (unless `impossible: true`). On tool events, the turn ends unless `continueOnBlock: true`. Default timeout 30 s.
- **Agent hooks (experimental):** spawn a subagent with tools (up to 50 turns) to verify real state, e.g. run tests before stopping; `$ARGUMENTS` inserts the hook input.
- **HTTP hooks:** POST the same JSON to a URL; response body uses the same format. Non-2xx = non-blocking error unless `onFailure: "block"`. Header env vars only resolve if listed in `allowedEnvVars`.

### Limits and permissions
Command hooks can't run slash commands or tools. Timeouts: 10 min for command/http/mcp_tool (shorter for some events), 30 s prompt, 60 s agent, a 1.5 s shared budget for `SessionEnd`. `PostToolUse` can't undo. `Stop` doesn't fire on user interrupts (use `Interrupt`) or API errors (`StopFailure`). Don't let several hooks rewrite the same tool's input. A hook's `allow` can't override deny rules or certain mandatory prompts; a hook's `deny` holds even in `bypassPermissions`.

### Troubleshooting
- Not firing: check `/hooks`, exact case-sensitive matcher, right event; skill hooks only show after the skill runs.
- Errors: pipe sample JSON into the script and check `$?`; use absolute paths or `${CLAUDE_PROJECT_DIR}`; install `jq`; `chmod +x`; build JSON with an encoder.
- Not listed: invalid JSON (no trailing commas/comments), wrong file, or `allowManagedHooksOnly`.
- Stop loop: Claude Code overrides a Stop hook after 8 straight blocks; check `stop_hook_active` and exit early.
- JSON ignored: shell profile echoes before `{` (guard with `$-` interactive check) or fields at the wrong level. Use `claude --debug`, `Ctrl+O`, or `/debug`.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Hook | User-defined action run at a lifecycle event | A rule that always happens, like washing hands before dinner |
| 2 | Deterministic control | Guaranteed to run, not model-dependent | An alarm, not a reminder you might forget |
| 3 | Hook event | Named lifecycle point (e.g. `PreToolUse`) | The moment the bell rings |
| 4 | Matcher | Filter on an event's field | Only ring for the front door |
| 5 | `hooks` block | Settings key holding events → handlers | The rule book page |
| 6 | `/hooks` | Browser of configured hooks | Looking at the rule book |
| 7 | `Notification` | Fires when Claude needs your attention | Claude tapping your shoulder |
| 8 | `PreToolUse` | Before a tool runs; can block | A guard at the door |
| 9 | `PostToolUse` | After a tool succeeds; can't undo | Tidying up after playing |
| 10 | `PermissionRequest` | When a permission prompt would show | Answering "may I?" for you |
| 11 | `SessionStart` | Session begins/resumes; matcher like `compact` | Morning briefing |
| 12 | `Stop` | Claude finishes responding | "Are you really done?" check |
| 13 | `ConfigChange` | Config files change mid-session | A camera on the settings drawer |
| 14 | `CwdChanged` / `FileChanged` | Directory or watched file changes | Noticing you moved rooms |
| 15 | `CLAUDE_ENV_FILE` | Script preamble run before each Bash command | A note read before every chore |
| 16 | stdin JSON input | Event data passed to the hook | The letter telling the guard what's happening |
| 17 | Exit 0 | No objection; normal flow continues | Thumbs up (but not a permission slip) |
| 18 | Exit 2 | Block; stderr is the reason | A firm "no, because…" |
| 19 | `hookSpecificOutput` | Wrapper for structured JSON decisions | The official answer form |
| 20 | `permissionDecision` | `deny`, `ask`, `allow` (`defer`) | Stop, ask mum, go, wait |
| 21 | `additionalContext` | Extra text injected into Claude's context | Whispering a hint |
| 22 | Most restrictive wins | Deny beats allow across hooks | If any guard says no, it's no |
| 23 | `if` field | Permission-rule filter like `Bash(git *)` | Only check bags with toys inside |
| 24 | MCP tool names | `mcp__<server>__<tool>` | A tool's full address |
| 25 | `$CLAUDE_PROJECT_DIR` | Project root path for scripts | "Home base" |
| 26 | `disableAllHooks` | Setting to turn hooks off | Switching off all alarms |
| 27 | Prompt hook | Single model call returns `ok`/`reason` | Asking a wise friend yes or no |
| 28 | Agent hook | Subagent with tools verifies (experimental) | A friend who goes and checks |
| 29 | HTTP hook | POST event JSON to a URL | Phoning the head office |
| 30 | `allowedEnvVars` | Env vars allowed in HTTP headers | Which secrets you may whisper |
| 31 | `onFailure: "block"` | Treat hook failure as a block | If the guard faints, the door stays shut |
| 32 | `continueOnBlock` | Return block reason to Claude and keep going | "No, try another way" |
| 33 | Hook timeouts | Per-type default limits; `timeout` overrides | A timer on each guard |
| 34 | Stop block cap | Override after 8 consecutive blocks | You can't say "not done" forever |
| 35 | `stop_hook_active` | Flag showing a hook already forced continuation | "I already asked once" |
| 36 | Shell profile pollution | Profile echo before JSON breaks parsing | Someone talking over your answer |
| 37 | Deny holds in every mode | Hook deny beats bypassPermissions | The guard ignores "but I'm allowed" |

## Frameworks and mental models

**1. Hook vs other extensions**

| Need | Use |
|---|---|
| Must always happen | Hook |
| Needs judgment | Prompt/agent hook or skill |
| Extra instructions/commands | Skills |
| Isolated work | Subagents |
| Share a bundle | Plugins |

**2. Lifecycle sketch**
```
SessionStart → UserPromptSubmit → PreToolUse → [PermissionRequest] → tool
      → PostToolUse / PostToolUseFailure → PostToolBatch → … → Stop / StopFailure
      (PreCompact/PostCompact, Notification, ConfigChange, CwdChanged… along the way)
                                                   → SessionEnd
```

**3. Output decision tree**
```
Want to block?
 ├─ simple ───────> exit 2 + reason on stderr
 ├─ structured ──> exit 0 + JSON in hookSpecificOutput
 └─ no ──────────> exit 0 (PreToolUse: normal permissions still apply)
```

**4. Recipe matcher table**

| Goal | Event | Matcher |
|---|---|---|
| Desktop ping | `Notification` | `""` or a type |
| Format edits | `PostToolUse` | `Edit\|Write` |
| Protect files | `PreToolUse` | `Edit\|Write` |
| Restore context | `SessionStart` | `compact` |
| Audit settings | `ConfigChange` | `""` |
| Reload env | `SessionStart` + `CwdChanged` | none |
| Skip plan prompt | `PermissionRequest` | `ExitPlanMode` |

**5. Hook type chooser**

| Decision depends on… | Type |
|---|---|
| Fixed rule / script | `command` |
| Shared remote service | `http` |
| Judgment over input only | `prompt` |
| Real repo state (run tests) | `agent` |
| An MCP server's tool | `mcp_tool` |

**6. Where to put a hook**

| Scope | File |
|---|---|
| All my projects | `~/.claude/settings.json` |
| Team, this repo | `.claude/settings.json` |
| Just me, this repo | `.claude/settings.local.json` |
| Org-wide | managed policy |
| Bundled | plugin `hooks/hooks.json`, skill/subagent frontmatter |

**7. "JSON ignored" debug path**
```
claude --debug → trigger hook → search log
  "does not start with {"  → guard profile echoes with [[ $- == *i* ]]
  "unrecognized keys"      → move fields inside hookSpecificOutput
```

## Short quotes
1. "certain actions always happen rather than relying on the LLM to choose to run them" — *intro*
2. "exit 0 doesn't approve it" — *Hook output*
3. "Keep the matcher as narrow as possible." — *Auto-approve specific permission prompts*
4. "PostToolUse hooks can't undo actions since the tool has already executed." — *Limitations*
5. "Agent hooks are experimental." — *Agent-based hooks*

## Q&A
1. **Why use hooks instead of instructions?** They run every time, deterministically, rather than depending on the model.
2. **How do you add a second event to existing hooks?** Add it as a sibling key inside the same `hooks` object.
3. **How do you check a hook is configured?** Run `/hooks`.
4. **What does an empty matcher mean?** The hook fires on every occurrence of the event.
5. **How do you auto-format edited files?** `PostToolUse` + `Edit|Write`, read `tool_input.file_path` with `jq`, run the formatter.
6. **How does a hook block an action simply?** Exit 2 and write the reason to stderr.
7. **Does exit 0 from PreToolUse approve the tool?** No; the normal permission flow still applies.
8. **Two PreToolUse hooks: one allows, one denies?** Deny wins; the other hook's side effects still happen.
9. **How do you restore key context after compaction?** `SessionStart` hook with matcher `compact` that echoes the reminders.
10. **How do you keep direnv variables in Claude's Bash?** Write `direnv export bash` into `$CLAUDE_ENV_FILE` from `SessionStart` and `CwdChanged`.
11. **Why must `PermissionRequest` matchers be narrow?** A broad one would auto-approve every prompt, including writes and shell commands.
12. **Where must `additionalContext` go?** Inside `hookSpecificOutput`; top level is silently ignored.
13. **Prompt hook vs agent hook?** Prompt: one model call on input data. Agent: subagent with tools that checks real state.
14. **What happens if an HTTP hook returns 500?** Non-blocking error, action continues, unless `onFailure: "block"`.
15. **Can a hook deny work in bypassPermissions mode?** Yes, a hook deny still blocks.
16. **Why does my Stop hook end with a "blocked too many times" warning?** It blocked 8 times in a row; check `stop_hook_active` and exit early.
17. **Valid JSON but no effect — why?** Profile output before the JSON, or fields at the wrong level.
18. **Does Stop fire when you press Esc?** No; use `Interrupt`. API errors fire `StopFailure`.

## Flashcards

| Front | Back |
|---|---|
| Browse hooks | `/hooks` |
| Block exit code | `2` |
| No-objection exit code | `0` |
| Event before a tool runs | `PreToolUse` |
| Event after a tool succeeds | `PostToolUse` |
| Event when Claude finishes | `Stop` |
| Event for API-error end | `StopFailure` |
| Matcher for file edits | `Edit\|Write` |
| Matcher after compaction | `SessionStart` + `compact` |
| Matcher for all GitHub MCP tools | `mcp__github__.*` |
| Env preamble file var | `CLAUDE_ENV_FILE` |
| Project root var | `$CLAUDE_PROJECT_DIR` |
| JSON wrapper key | `hookSpecificOutput` |
| PreToolUse decisions | `deny`, `ask`, `allow` (`defer`) |
| Inject text on prompt | `additionalContext` |
| Turn all hooks off | `"disableAllHooks": true` |
| Org-only hooks setting | `allowManagedHooksOnly` |
| Hook types | `command`, `http`, `mcp_tool`, `prompt`, `agent` |
| Command hook default timeout | 10 minutes |
| Prompt hook default timeout | 30 seconds |
| SessionEnd budget | 1.5 seconds shared |
| Stop block cap | 8 consecutive blocks |
| Loop guard field | `stop_hook_active` |
| Fail-closed option | `onFailure: "block"` |
| HTTP header env allowlist | `allowedEnvVars` |
| Argument filter field | `if`, e.g. `Bash(git *)` |
| View transcript | `Ctrl+O` |
| Debug log to file | `claude --debug-file /tmp/claude.log` |
