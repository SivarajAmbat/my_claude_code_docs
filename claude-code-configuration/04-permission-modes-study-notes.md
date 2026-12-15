# Choose a Permission Mode — Study Notes

> **Source:** [Choose a permission mode – Claude Code Docs](https://code.claude.com/docs/en/permission-modes)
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

### What a permission mode is
A permission mode decides which actions Claude can take without asking you first. Manual mode (config value `default`) asks before most edits, shell commands and network access. In auto mode a second model, the **classifier**, reviews actions in your place. From v2.1.283, auto is the built-in starting mode for interactive terminal and VS Code sessions. You can switch modes at any time.

### Available modes
Six modes, from most to least oversight:
- `default` (Manual): only reads in your working directories and actions that need no approval run freely. `manual` is accepted as an alias.
- `acceptEdits`: adds file edits and common filesystem commands (`mkdir`, `touch`, `mv`, `cp`).
- `plan`: reads only, plus classifier-approved commands when auto mode is available.
- `auto`: everything, with background safety checks.
- `dontAsk`: anything that would prompt is denied. Made for CI.
- `bypassPermissions`: almost everything runs. Use only in isolated containers or VMs.

Permission rules sit on top of the modes. Deny rules block in every mode, even bypass. Allow rules do nothing in bypass mode.

### Actions no mode auto-approves
Some things always prompt or get denied: explicit `ask` rules, tools that need user interaction (such as `AskUserQuestion`), critical-path `rm`/`rmdir` removals, cross-session messaging safeguards, the first file transfer to most connectors, and reads or writes outside the working directories when `permissions.blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories` is on.

### Common setups
The page matches goals to flags. Manual for sensitive work. Manual plus the `/sandbox` auto-allow option for fewer prompts without a classifier. `plan` for exploring. `auto` for hands-off work. `-p ... --permission-mode dontAsk --allowedTools ...` for CI. `--dangerously-skip-permissions` only inside a container, run as a non-root user.

### Which mode a session starts in
The order is: the CLI flag first, then `permissions.defaultMode` in settings, then the built-in default. Project settings files can't start a session in `auto` or `bypassPermissions`. The built-in default is Manual when `disableAutoMode` is set, for `claude -p` and the Agent SDK, and in some HIPAA-eligible sessions. Otherwise it is auto. If auto isn't available (unsupported model, turned off by an admin or server-side), the session falls back to Manual.

### `-p` and Agent SDK runs
From v2.1.302, these start in Manual mode and deny any call that needs approval. To let calls through, add allow rules (`--allowedTools`) or pass `--permission-mode auto` (`permissionMode: "auto"` in TS, `permission_mode="auto"` in Python).

### Setting the starting mode
Use the flag for one session. Set `defaultMode` in `~/.claude/settings.json` for your machine, in the project's `.claude/settings.json` for one project, or in managed settings for an organization. Admins remove auto with `permissions.disableAutoMode: "disable"` and block bypass with `permissions.disableBypassPermissionsMode: "disable"`.

### Switching modes per interface
- **CLI:** `Shift+Tab` cycles default → acceptEdits → plan, then the optional modes (bypass, then auto). `dontAsk` never appears in the cycle. Since v2.1.247 a Bash prompt can also offer "Yes, and switch to auto mode".
- **VS Code:** a mode indicator. `claudeCode.initialPermissionMode` sets the starting mode, but it doesn't accept `auto`. The extension never reads project settings for the starting mode.
- **Desktop:** a mode selector, remembered per folder. Bypass needs a toggle.
- **Cloud:** only Accept edits, Plan and Auto are offered. No bypass.

### acceptEdits
Auto-approves file edits and common filesystem commands inside the working directory and `additionalDirectories`. Paths outside that scope, protected paths, critical removals and most other Bash commands still prompt. Good when you plan to review afterwards with `git diff`.

### Plan mode
Claude researches and writes a plan. Edits through its file tools are blocked, but shell commands it runs while exploring *can* change files. Enter with `Shift+Tab` or `/plan`. When approving, you can continue in auto (or accept-edits), approve edits by hand, or keep planning. `Ctrl+G` opens the plan in your editor. The `useAutoModeDuringPlan` setting (on by default) lets the classifier review commands during planning.

### Auto mode
A classifier blocks actions that go beyond your request, touch unknown infrastructure, or follow hostile content. It also nudges Claude to ask fewer clarifying questions. It is not a safety guarantee. Requirements: a supported model (Opus 4.6+ / Sonnet 4.6+ / Haiku 5.5 / Fable on Anthropic-direct; narrower on Bedrock, Agent Platform and Foundry), and the organization must not have turned it off. Review can happen on the server instead of through separate classifier requests (`CLAUDE_CODE_AUTO_MODE_SERVER=1`). The default classifier model is Sonnet 5. Override it with `CLAUDE_CODE_AUTO_MODE_MODEL`, and check which model ran with `--debug-file` by searching for `classifier_request_started`.

### What the classifier blocks or allows
It trusts your working directory and the git remotes present when the session started. It blocks risky actions by default: `curl | bash`, data exfiltration, production deploys, force pushes, destructive git commands (`reset --hard`, `clean -fd`), `terraform destroy`, IAM grants, printing secrets, disabling security tests, launching unsandboxed agent loops, and more. It allows local file work, installing declared dependencies, read-only HTTP, and pushing to the current repo (but not to deploy-style branches). Admins can widen what's trusted with `autoMode.environment` and `autoMode.allow`. `claude auto-mode defaults` prints the built-in rules as JSON.

### Conversation boundaries and approvals
Saying "don't push" acts as a block until you lift it. It isn't stored, so compaction can lose it; make it a rule to keep it. An approval counts only when it names the specific action (for example, which branch to force-push) and usually covers one action.

### Fallbacks
3 blocks in a row or 20 in total pause auto mode and bring back prompting. These limits can't be changed. After three in a row you get a 2-minute countdown. Blocked actions appear under `/permissions` → Recently blocked.

### dontAsk and bypassPermissions
`dontAsk` denies anything that would prompt. `bypassPermissions` skips almost all checks. It must be enabled at launch, shows a one-time warning (stored as `skipDangerousModePermissionPrompt`), refuses to run as root unless inside a recognized sandbox, and is ignored by cloud sessions and `--restricted`.

### Protected and critical paths
Protected paths (`.git`, `.claude`, `.vscode`, `.husky`, shell rc files, `.npmrc`, `.mcp.json` and others) get a rule per mode: prompt in default/acceptEdits, classifier in auto, denied in dontAsk, allowed in bypass. Allow rules can't pre-approve them. Critical paths (root, top-level dirs, home, working directory and its parents) are protected from `rm`/`rmdir`, including tricky forms like `"$DIR"/*`. Guard variables with `${DIR:?}`. Escape hatches exist: `CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT`, `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` and `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS`. They only work from the launch environment, not from a settings `env` block. PowerShell `Remove-Item` on system paths or bare wildcards is denied in every mode.

> **Inconsistency flagged:** the page says the built-in auto default needs v2.1.283+, but another passage says v2.1.228 (macOS/Linux/WSL) and v2.1.233 (Windows). The HIPAA passages also give overlapping version ranges. Check the version table before relying on either.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Permission mode | Baseline for which actions run without asking | House rules for what Claude may do alone |
| 2 | `default` / Manual | Asks before most edits, commands and network use | "Ask me first, every time" |
| 3 | `acceptEdits` | Auto-approves in-scope file edits and basic fs commands | Claude can tidy the room, but asks before going outside |
| 4 | `plan` | Research and propose; file-tool edits blocked | Draw the map before the trip |
| 5 | `auto` | A classifier reviews actions instead of you | A babysitter checks each move |
| 6 | Classifier | A second model that judges risk | The referee |
| 7 | `dontAsk` | Denies anything that would prompt | "If you'd have to ask, the answer is no" |
| 8 | `bypassPermissions` | Skips nearly all checks | No rules, so only use it in a sandbox |
| 9 | Permission rules | allow/ask/deny entries layered over modes | Specific dos and don'ts on top of house rules |
| 10 | Deny rule | Blocks in every mode | A locked door nobody can open |
| 11 | `permissions.defaultMode` | Settings key for the starting mode | The mode you wake up in |
| 12 | `--permission-mode` | CLI flag for a session's mode | Choosing the mode at the door |
| 13 | `Shift+Tab` | Cycles modes in the CLI | The mode switch button |
| 14 | `disableAutoMode` | Admin key that removes auto | Taking the babysitter away |
| 15 | `disableBypassPermissionsMode` | Admin key that blocks bypass | Removing the "no rules" option |
| 16 | `useAutoModeDuringPlan` | Classifier reviews commands while planning | The referee watches practice too |
| 17 | Server-side review | API server judges actions within model requests | The referee sits at headquarters |
| 18 | `CLAUDE_CODE_AUTO_MODE_MODEL` | Picks the classifier's model | Choosing which referee |
| 19 | `autoMode.environment` | Declares trusted infra for the classifier | Telling the referee who your friends are |
| 20 | Conversation boundary | A stated limit like "don't push" that blocks | Saying "not yet!" out loud |
| 21 | Repeated-block threshold | 3 in a row / 20 total → back to prompting | Three strikes and you ask a grown-up |
| 22 | Recently blocked tab | Where blocked actions can be approved in `/permissions` | The lost-and-found for blocked moves |
| 23 | Protected paths | Repo and config locations with special per-mode rules | Rooms with extra locks |
| 24 | Critical paths | Root, home and working dir guarded from `rm` | The house foundations |
| 25 | `${VAR:?}` guard | Shell expansion that fails if the var is empty | A check so you don't delete everything by mistake |
| 26 | `skipDangerousModePermissionPrompt` | Records that you accepted the bypass warning | Signing the permission slip once |
| 27 | `--allowedTools` | Pre-approves specific tools for a run | A guest list |
| 28 | `blockWritesOutsideWorkingDirectories` | File tools refuse writes outside the work dirs | Stay in your own yard |
| 29 | `claude auto-mode defaults` | Prints the classifier's built-in rules | Reading the referee's rulebook |
| 30 | Restricted mode (`--restricted`) | Refuses bypass; tighter classifier | Extra-strict school day |

## Frameworks and mental models

**1. Oversight ladder**
```
more oversight ──────────────────────────────────────> less
default → acceptEdits → plan* → auto → dontAsk** → bypassPermissions
 * plan = read-only intent      ** dontAsk = strict, but it denies instead of asking
```

**2. Pick a mode by goal**

| Goal | Mode / flag |
|---|---|
| Unfamiliar or sensitive code | `default` |
| Review afterwards with git diff | `acceptEdits` |
| Understand before changing | `plan` |
| Long hands-off task | `auto` |
| CI with a fixed tool list | `dontAsk` + `--allowedTools` |
| Throwaway container | `bypassPermissions` |

**3. Starting-mode resolution**
```
CLI flag? ─yes─> use it
   │no
defaultMode in settings? (project files can't pick auto/bypass) ─yes─> use it
   │no
built-in default (auto, or Manual for -p / SDK / disableAutoMode)
   └─ auto unavailable? → Manual
```

**4. Layers of control**

| Layer | Role |
|---|---|
| Mode | Baseline: ask, auto-review, deny or skip |
| Rules | allow / ask / deny for specific tools |
| Hooks | Custom logic (PreToolUse, PermissionRequest) |
| Sandbox | OS-level limits on what commands reach |

**5. Protected-path outcome by mode**

| Mode | Write to protected path |
|---|---|
| default / acceptEdits | Prompt |
| auto | Classifier decides |
| dontAsk | Denied |
| bypassPermissions | Allowed |

**6. Auto-mode fallback flow**
```
action → classifier ─allow─> run
              └─block─> notify + Recently blocked
                        3 in a row / 20 total → prompting resumes
```

## Short quotes
1. "Deny rules block in every mode, including bypassPermissions." — *Available modes*
2. "Auto mode reduces permission prompts but does not guarantee safety." — *Eliminate permission prompts with auto mode*
3. "Only use this mode in isolated environments like containers, VMs, or dev containers without internet access" — *Skip all checks with bypassPermissions mode*
4. "Boundaries are not stored as rules." — *Boundaries you state in conversation*
5. "The thresholds of 3 blocks in a row and 20 blocks total are not configurable." — *Repeated-block thresholds*

## Q&A
1. **What does a permission mode control?** Which actions Claude can take without asking first.
2. **What is Manual mode's config value?** `default` (`manual` also works as an alias).
3. **Which mode suits CI?** `dontAsk` with `--allowedTools`, or `auto` if a classifier is acceptable.
4. **Does a deny rule work in bypass mode?** Yes. Deny rules apply in every mode.
5. **Why can't a project `.claude/settings.json` start a session in auto?** Project files are ignored for `auto` and `bypassPermissions` starting modes, so a repo can't escalate itself.
6. **What do `claude -p` runs start in since v2.1.302?** Manual. Calls that need approval are denied.
7. **How do you leave plan mode at the approval prompt?** Press Esc first. `Shift+Tab` there approves the plan.
8. **Can plan mode change files?** Yes. Shell commands it runs while exploring can, even though file-tool edits are blocked.
9. **What does the classifier trust by default?** The working directory and the git remotes configured when the session started.
10. **Name three things auto blocks by default.** `curl | bash`, force push, `terraform destroy`.
11. **How do you approve a blocked action in conversation?** Name the action and its specifics, such as the branch. A bare verb may not be enough.
12. **What happens after 3 blocks in a row?** Auto pauses and prompting resumes. In the terminal a 2-minute countdown appears.
13. **How do admins remove auto mode?** `permissions.disableAutoMode: "disable"` in managed settings.
14. **Why does bypass refuse to start?** It's running as root (outside a recognized sandbox), the session is `--restricted`, or it's a background session with no recorded acceptance.
15. **How do you make `rm -rf "$DIR"/*` pass the critical-path check?** Use `"${DIR:?}"/*` or a literal path.
16. **Where must the dangerous-rm escape variables be set?** In the launch environment. Settings `env` blocks are ignored for them.
17. **Can allow rules pre-approve writes to `.claude/settings.json`?** No. The protected-path check runs before allow rules.
18. **Which modes do cloud sessions offer?** Accept edits, Plan and Auto.

## Flashcards

| Front | Back |
|---|---|
| Cycle modes in CLI | `Shift+Tab` |
| Mode for CI denial | `dontAsk` |
| Alias for `default` | `manual` |
| Built-in default (v2.1.283+, interactive) | `auto` |
| `-p` default mode | Manual |
| Enter plan for one prompt | `/plan` |
| Edit a plan in your editor | `Ctrl+G` |
| Same as `--dangerously-skip-permissions` | `--permission-mode bypassPermissions` |
| Remove auto org-wide | `permissions.disableAutoMode: "disable"` |
| Block bypass org-wide | `permissions.disableBypassPermissionsMode: "disable"` |
| Default classifier model | Claude Sonnet 5 |
| Pick the classifier model | `CLAUDE_CODE_AUTO_MODE_MODEL` |
| Turn on server review | `CLAUDE_CODE_AUTO_MODE_SERVER=1` |
| Print classifier rules | `claude auto-mode defaults` |
| Trusted infra key | `autoMode.environment` |
| Block thresholds | 3 consecutive / 20 total |
| Where blocked actions show | `/permissions` → Recently blocked |
| VS Code starting-mode key | `claudeCode.initialPermissionMode` (no `auto`) |
| Bypass warning accepted key | `skipDangerousModePermissionPrompt` |
| Protected path in dontAsk | Denied |
| Protected path in auto | Classifier decides |
| Critical-path guard | `${VAR:?}` |
| Countdown on critical rm (auto/bypass) | 2 minutes |
| Remove-Item on bare `*` | Denied in every mode |
| Classifier-in-plan setting | `useAutoModeDuringPlan` |
