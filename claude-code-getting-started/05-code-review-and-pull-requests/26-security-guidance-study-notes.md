# Catch security issues as Claude writes code — Study Notes

> **Source:** [Catch security issues as Claude writes code – Claude Code Docs](https://code.claude.com/docs/en/security-guidance)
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
The `security-guidance` plugin makes Claude check its own changes for common vulnerabilities (injection, unsafe deserialization, unsafe DOM APIs) and fix them in the same session. It runs automatically and complements PR-time Code Review: the plugin shrinks what reaches the PR; Code Review catches what still does.

### Prerequisites
Python 3.7+ on PATH (3.10+ for the agentic commit review, and for all model-backed reviews on third-party providers). It prefers `python3.13`…`python3.10`, then `python3`, `python`, `py -3`. A git repo is needed for end-of-turn and commit reviews; the per-edit check works anywhere. First run builds a venv in `~/.claude/security/` with the Agent SDK (needs pip + network). If that fails, first-party commit review falls back to a single-shot review; on third-party providers the model reviews skip.

### Install
`/plugin install security-guidance@claude-plugins-official` in the terminal; Desktop and VS Code have their own install UIs. For Desktop SSH sessions, install on the remote host. Cloud sessions don't load user-setting plugins. Pick user scope. If the marketplace is missing, `/plugin marketplace add anthropics/claude-plugins-official`; if the plugin isn't found, `/plugin marketplace update claude-plugins-official`. Run `/reload-plugins` if told to.

### Team enablement
Add `enabledPlugins` with `security-guidance@claude-plugins-official: true` to project settings; each teammate installs once per clone with `--scope project`. Admins can enable org-wide.

### Three review layers
1. **Per edit** — fast pattern match, no model, no cost (e.g. `eval(`, `new Function`, `os.system`, `child_process.exec`, `pickle`, `dangerouslySetInnerHTML`, `.innerHTML =`, `document.write`, edits under `.github/workflows/`). Warnings go into Claude's context, once per pattern per file per session.
2. **End of turn** — background model review of the turn's whole git diff (edits, Bash, subagents). Catches logic issues such as auth bypass, IDOR, injection, SSRF, weak crypto. Up to 30 files per turn, at most three re-prompts in a row.
3. **Commit/push** — deeper agentic review when Claude runs `git commit`/`git push` via Bash, reading callers and sanitizers to cut false positives. Not for your own shell commits. Capped at 20 per rolling hour; silent if duplicate of end-of-turn findings.

### Independence and limits
The reviewers are separate: a deterministic matcher, and a fresh-context security-focused Claude call. Nothing blocks writes or commits; findings are instructions and can miss things. Treat it as one defense-in-depth layer.

### Custom rules
- `.claude/claude-security-guidance.md` — plain-language threat model/checklist for model reviews (guidance, not guardrails; additive only — cannot suppress classes).
- `.claude/security-patterns.yaml` (or `.yml`, `.json`) — extra per-edit rules with `rule_name`, `reminder` (≤1 KB), `regex` or `substrings`, optional `paths`/`exclude_paths` (prefix with `**/`). YAML needs PyYAML (not installed for you). Up to 50 rules; risky backtracking regexes skipped.
- Lookup: user `~/.claude/`, project `.claude/`, project-local `.local.md` (gitignore it). All concatenated; guidance cap 8 KB combined. For hard enforcement use a hook or CI.

### Cost
Per-edit is free. End-of-turn and commit reviews use normal model usage (commit review may take several turns), default on a Claude Opus model; override with `SECURITY_REVIEW_MODEL` and `SG_AGENTIC_MODEL`. All plans.

### Disable/uninstall
`ENABLE_PATTERN_RULES=0`, `ENABLE_STOP_REVIEW=0`, `ENABLE_COMMIT_REVIEW=0`, `ENABLE_CODE_SECURITY_REVIEW=0`, `SECURITY_GUIDANCE_DISABLE=1`; or `/plugin disable|uninstall security-guidance@claude-plugins-official`. Uninstalling a project-enabled plugin writes a personal override to `.claude/settings.local.json`.

### Hooks under the hood
SessionStart (bootstrap Python), UserPromptSubmit (baseline), PostToolUse on Edit/Write/NotebookEdit (patterns), Stop (turn review), PostToolUse on Bash filtered to commit/push (commit review).

### Security stack
In-session plugin → `/security-review` (one-off branch pass) → Claude Security plugin (deep multi-agent scan) → Code Review on PRs (Team/Enterprise) → your CI scanners. For existing code, ask Claude to review a path or use Claude Security. Reviews read source, not running services.

### Troubleshooting
Check `~/.claude/security/log.txt`. Common skips: not a git repo, no auth/provider, YAML without PyYAML (use JSON).

**Source inconsistency flagged:** the sentence about managed-settings enablement is cut off ("If it was enabled through /plugin refuses Disable plugin and Uninstall") and the org-wide enablement sentence ends mid-thought. The Python minimum (3.7 vs 3.10) differs by layer, which is easy to misread.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | security-guidance plugin | In-session self-review for vulnerabilities | A safety buddy watching Claude write |
| 2 | Defense in depth | Multiple layered protections | Many locks on the door |
| 3 | Per-edit check | Pattern match on each write | A spellchecker for dangerous words |
| 4 | End-of-turn review | Background model review of a turn's diff | Checking the whole page after writing |
| 5 | Commit/push review | Agentic review reading context | A detective before mailing the letter |
| 6 | Turn | One user message + Claude's work and reply | One round of a game |
| 7 | Injection | Untrusted input run as code/query | Someone sneaking words into your recipe |
| 8 | Unsafe deserialization | Loading untrusted serialized objects (`pickle`) | Opening a mystery box that builds itself |
| 9 | DOM injection | Unsafe HTML insertion APIs | Letting strangers draw on your wall |
| 10 | Workflow file risk | `.github/workflows/` can grant repo power | Keys to the whole house |
| 11 | Authorization bypass | Skipping permission checks | Walking past the guard |
| 12 | IDOR | Accessing others' objects by ID | Opening someone else's locker by number |
| 13 | SSRF | Server fetches attacker-chosen URLs | Tricking the mailman into delivering to the wrong place |
| 14 | Weak cryptography | Insecure crypto choices | A lock you can open with a hairpin |
| 15 | Once-per-pattern warning | No repeat spam per file/session | Saying it once, not nagging |
| 16 | Re-prompt cap | Max three in a row | Only three reminders |
| 17 | 30-file cap | End-of-turn review scope | Only 30 pages per check |
| 18 | 20/hour cap | Commit review rate limit | Only 20 detective visits an hour |
| 19 | Fresh-context reviewer | Separate Claude call | A new teacher who didn't write it |
| 20 | Non-blocking | Never stops writes/commits | A warning sign, not a gate |
| 21 | `claude-security-guidance.md` | Plain-language rules for reviewers | Your house safety notes |
| 22 | `security-patterns.yaml` | Custom regex/substring rules | Your own list of dangerous words |
| 23 | `rule_name` / `reminder` | Rule id and warning text (≤1 KB) | Name tag and message |
| 24 | `paths` / `exclude_paths` | Glob scoping; prefix `**/` | Which rooms the rule covers |
| 25 | PyYAML requirement | Needed for YAML forms | A reader for one file type |
| 26 | 50-rule limit | Max custom rules | Only 50 stickers |
| 27 | 8 KB guidance cap | Combined guidance size | Notes must fit one page |
| 28 | Scope locations | User / project / project-local | Your room, family room, your diary |
| 29 | `SECURITY_REVIEW_MODEL` | Model for end-of-turn review | Picking the teacher |
| 30 | `SG_AGENTIC_MODEL` | Model for commit review | Picking the detective |
| 31 | `SECURITY_GUIDANCE_DISABLE=1` | Turn plugin off without uninstall | Pause button |
| 32 | Hook events | SessionStart, UserPromptSubmit, PostToolUse, Stop | Moments the buddy wakes up |
| 33 | `/security-review` | One-off security pass on branch | A single safety inspection |
| 34 | Claude Security plugin | Deep multi-agent repo scan | Full home inspection |
| 35 | `~/.claude/security/log.txt` | Diagnostics log | The buddy's diary |

## Frameworks and mental models

**1. Three layers by depth and cost**

| Layer | Trigger | Model? | Cost |
|---|---|---|---|
| Per edit | Each write | No | Free |
| End of turn | Turn ends | Yes | Usage |
| Commit/push | Claude's git commit/push | Yes, agentic | More usage |

**2. Security stack timeline**
```
Editor -> on-demand -> deep scan -> PR -> CI
plugin    /security-review  Claude Security  Code Review  scanners
```

**3. Hook map**

| Hook | Job |
|---|---|
| SessionStart | Bootstrap venv |
| UserPromptSubmit | Baseline snapshot |
| PostToolUse (Edit/Write/NotebookEdit) | Patterns |
| Stop | Turn review |
| PostToolUse (Bash commit/push) | Commit review |

**4. Guidance vs enforcement**
```
claude-security-guidance.md -> advice (may miss, non-blocking)
security-patterns.yaml      -> deterministic match, still non-blocking
Hook / CI check             -> real enforcement
```

**5. Kill switches**

| Variable | Turns off |
|---|---|
| `ENABLE_PATTERN_RULES=0` | Per edit |
| `ENABLE_STOP_REVIEW=0` | End of turn |
| `ENABLE_COMMIT_REVIEW=0` | Commit |
| `ENABLE_CODE_SECURITY_REVIEW=0` | All model reviews |
| `SECURITY_GUIDANCE_DISABLE=1` | Everything |

**6. Why a review skipped**

| Symptom | Cause |
|---|---|
| Only per-edit runs | No auth/provider |
| No turn/commit reviews | Not a git repo |
| Custom YAML ignored | PyYAML missing |

## Short quotes
1. "This plugin reduces what reaches the PR. Code Review catches what does." — *Intro*
2. "None of the layers block writes or commits." — *Review independence and limits*
3. "These rules are guidance for the reviewer, not deterministic guardrails." — *Add guidance for the model-backed reviews*
4. "Treat the plugin as one layer of defense in depth, not a complete security solution." — *Review independence and limits*

## Q&A
1. **What does the plugin do?** Has Claude review and fix its own code for vulnerabilities in-session.
2. **Install command?** `/plugin install security-guidance@claude-plugins-official`.
3. **Which layer is free?** The per-edit pattern check.
4. **What does the end-of-turn review cover?** The turn's full git diff, including Bash and subagent changes.
5. **Are your own shell commits reviewed?** No, only commits/pushes Claude makes via Bash.
6. **Commit review rate cap?** 20 per rolling hour.
7. **Does the plugin block unsafe code?** No, findings are instructions to Claude.
8. **Is the writer grading itself?** No, a separate fresh-context review is used.
9. **How to add project threat-model guidance?** `.claude/claude-security-guidance.md`.
10. **Can guidance suppress a vulnerability class?** No, it's additive only.
11. **Why might your YAML patterns be ignored?** PyYAML isn't installed; use JSON.
12. **Max custom rules?** 50.
13. **Default review model?** A Claude Opus model.
14. **How do teammates get it?** `enabledPlugins` in project settings + `--scope project` install.
15. **Does it work in cloud sessions from user settings?** No.
16. **Where are diagnostics?** `~/.claude/security/log.txt`.
17. **How to scan existing code?** Ask Claude to review a path, or use the Claude Security plugin.

## Flashcards

| Front | Back |
|---|---|
| Plugin id | `security-guidance@claude-plugins-official` |
| Min Python | 3.7 (3.10 for agentic) |
| Venv location | `~/.claude/security/` |
| Layer 1 | Per-edit pattern match |
| Layer 2 | End-of-turn diff review |
| Layer 3 | Commit/push agentic review |
| Turn file cap | 30 |
| Re-prompt cap | 3 in a row |
| Commit cap | 20/hour |
| Guidance file | `.claude/claude-security-guidance.md` |
| Patterns file | `.claude/security-patterns.yaml` |
| Reminder size cap | 1 KB |
| Guidance cap | 8 KB combined |
| Custom rule limit | 50 |
| Turn review model var | `SECURITY_REVIEW_MODEL` |
| Commit review model var | `SG_AGENTIC_MODEL` |
| Disable all | `SECURITY_GUIDANCE_DISABLE=1` |
| Add marketplace | `/plugin marketplace add anthropics/claude-plugins-official` |
| Log file | `~/.claude/security/log.txt` |
| One-off scan | `/security-review` |
