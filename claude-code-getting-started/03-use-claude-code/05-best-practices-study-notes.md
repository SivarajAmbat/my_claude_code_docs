# Best Practices for Claude Code — Study Notes

> **Source:** [Best practices for Claude Code – Claude Code Docs](https://code.claude.com/docs/en/best-practices)
> **Captured:** 2026-12-13
> **Note:** These are my own study notes, paraphrased. They do not copy the original page. Check the source for the authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Starting premise
Claude Code's defaults already handle most tasks well. Terminal and VS Code sessions start in auto mode, Claude delegates to subagents, and the conversation compacts automatically. Setup matters when your project has knowledge, rules or limits that Claude can't see in the code. When a session goes wrong, there are four usual causes, each with its own fix:
1. Claude is missing information → **tell it what it can't see**.
2. It said "done" but wasn't → **give it a check to run**.
3. It broke a hard rule → **enforce the rule**.
4. It cost too much → **change a default**.

### Deterministic vs non-deterministic instructions
- **Non-deterministic:** prompts, CLAUDE.md and skills. The model decides whether to follow them.
- **Deterministic:** hooks, deny rules and managed settings. The harness applies them every time.

Most controls come in both forms. They cover what to do, what Claude may touch, when it's done, how much it spends, and who gets the final say. Default to letting Claude decide. Make something deterministic only when it must always or never happen. If you keep adding emphasis to a CLAUDE.md line, it probably belongs in a hook. A hook that only expresses a preference should go back to CLAUDE.md.

### Tell Claude what it can't see
- Only write down what can't be found in the repo, or what would take time to rediscover each session. Test: could Claude find it by reading the code, and would it actually look? If both answers are yes, leave it out.
- **Specific prompts:** name the file, describe the symptom, and say what "fixed" means. State your preference when there are several reasonable approaches. Hand over the artifact: `@file`, a screenshot, or `cat log | claude -p`.
- "Think step by step" is just ordinary text. **Effort** is the real control. Saying "be ambitious" does help, because it tells Claude the scope you want.
- **Brainstorm first:** ask Claude to interview you and write `SPEC.md`, then build in a fresh session.
- **Keep CLAUDE.md short:** include verification commands, misleading spots in the code, decisions made outside the repo, and anything you've corrected twice. Use `/init`, `/doctor` and `/doctor prompt-audit` to maintain it. Personal preferences go in `CLAUDE.local.md`.
- **Path-scoped rules** go in `.claude/rules/` with `paths:`.
- **Skills** (`.claude/skills/<name>/SKILL.md`) hold team procedures and load only when needed. Add `disable-model-invocation: true` for workflows with side effects, such as `/release`.
- **Tools:** prefer a CLI (for example `gh`, or point Claude at `--help`). Otherwise use MCP (`claude mcp add …`), keeping in mind that idle servers still cost context. Code intelligence plugins help with typed languages.

### Give Claude a check to run
Without a pass/fail check, Claude stops when the work merely *looks* done, which turns you into the test suite. Possible checks: tests, build exit codes, linters, fixture diffs, screenshots. Levels of strictness, from weakest to strongest:
- An instruction in the prompt.
- `/goal`, where a separate model checks the condition after every turn.
- A **Stop hook**, where exit code 2 blocks the stop and the stderr output goes back to Claude.
- An independent review with `/code-review`.

Always ask for evidence (the command and its output). `/verify` builds and runs the app. When reviewing against a spec, say "skip style". Otherwise a reviewer always finds something, and over-fixing piles up abstractions.

### Enforce the rules that can't have exceptions
- **Hooks** run at lifecycle points. They can be a command, an HTTP call, an MCP tool, or a prompt/agent (the last is not deterministic). Use fail-closed behavior for security checks. Examples: PostToolUse running Prettier after `Edit|Write`, and PreToolUse blocking `migrations/`.
- **Permissions:** deny rules hold in every mode, including bypass. They match tool calls, not intent. `Read(./.env)` also blocks `cat .env`, but not a script that opens the file. A WebFetch deny doesn't stop `curl` unless the sandbox is on.
- **`/sandbox`** gives OS-level isolation.
- **Auto mode** is a classifier, so put "never" rules in deny rules or hooks.
- **Scope:** local and user settings are personal. `.claude/settings.json` applies to the repo. Allow rules there wait for the trust dialog, but deny rules apply right away. Managed settings belong to the org and can't be overridden. Keep the enforced set small. Forty hooks means most of them are preferences.

### Change a default
Check `/usage` first. The defaults are auto mode, Opus 5.5 at medium effort, automatic subagents and automatic compaction.
- **Permissions:** Manual mode leads to approval fatigue. Bypass is only for disposable containers. Auto mode's classifier targets risky actions: `curl | bash`, production deploys, force pushes, data leaving the system, and prompt-injection-like behavior. Tune it with `autoMode.allow` / `environment` and always keep `"$defaults"`. These go in `~/.claude/settings.json` only. `/fewer-permission-prompts` builds an allowlist for you.
- **Effort:** use high or xhigh for subtle bugs, flaky tests and schema changes. Use low for quick iteration. Save max for hard autonomous problems, because it overthinks ordinary ones. Use `ultrathink` for a single turn.
- **Model:** Opus by default. Sonnet is cheaper for routine work. Haiku suits simple subagents.
- **Subagents:** they help with parallel work, isolating noisy output, fresh-eyes review and restricting tools. They cost tokens and sometimes time, and they don't produce smarter answers. Save money with `model: haiku`, short summaries, `/usage`, and `tools: Read, Grep, Glob` for read-only reviewers.
- **Cost and context:** windows are 1M tokens. Use `/clear` between tasks (`/clear <name>` names the old session) and `/compact <focus>`. Background `/loop`s and goals keep spending. The cache lasts about 1 hour on a subscription, 5 minutes otherwise. Idle sessions over about 200K tokens are compacted just before the cache expires.

### Steer the session
Watch the first minute. Press `Esc` to stop Claude while keeping its work. `/rewind` (or `Esc Esc`) rolls back code, conversation or both. Checkpoints only cover edits Claude made with its file tools, not Bash. After two failed corrections, `/clear` and write a better prompt. `/btw` asks a quick side question. `/rename` names a session so you can resume it later.

### Let Claude run without you
Five questions before an unattended run: Does it know what done looks like? Can it check its own work? What can it touch? What stops it? Who approves the result?
- **Scripts:** `claude -p` with `--bare` (skips local config and needs API credentials), `--allowedTools`, `--permission-mode dontAsk`, `--max-turns` and `--output-format json`. Test the loop on three files first.
- **Scheduling:** `/loop 15m …` runs inside a session. Cloud scheduled tasks need a claude.ai login. Protect `main` with branch rules.
- **Parallel:** `claude -w <name>` for worktrees. List the gitignored files to copy into each worktree in `.worktreeinclude`, keeping them small. Clean up `-p --worktree` runs yourself with `git worktree remove`. `/batch` splits a large change into 5–30 units, each with its own worktree and PR. A second session can act as an independent reviewer.

### What you can stop doing
- Obsessing over context size.
- Writing IMPORTANT or ALL CAPS.
- Using subagents just to protect context, or to get "better" answers.
- Writing "think harder" (use effort instead, or ultrathink).
- Writing "don't be lazy, keep going".
- Describing your architecture in CLAUDE.md.

> ⚠️ **Source inconsistencies flagged:** (1) The intro says terminal sessions start in **auto mode**. Elsewhere, Manual is described as one of the modes you can cycle to, and the sessions page restores "Manual" as a mode. That is consistent but worth noting, since older docs used "default" mode. (2) The page names "Claude Fable 5.2" in the effort section, while the prompt-caching page refers to "Fable 5.1 and later". These are probably just different versions, but they are easy to confuse. (3) Several rendered sentences are missing words, for example the hook block-limit setting name and the auto-mode deny thresholds ("…(or twenty in total)").

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Sensible defaults | Auto mode, subagents and auto-compaction are on out of the box | The toy works right out of the box |
| 2 | Four failure modes | Missing info, no check, unenforced rule, too costly | Four reasons a game goes wrong |
| 3 | Non-deterministic instruction | Model-read guidance (prompt, CLAUDE.md, skill) | Asking nicely |
| 4 | Deterministic instruction | Harness-enforced config (hook, deny rule, managed setting) | A locked gate |
| 5 | Harness | Claude Code itself, which runs the rules | The referee |
| 6 | Can't-see information | Knowledge that isn't in the repo | Secrets only grown-ups know |
| 7 | Two-question test | Could Claude find it? Would it look? | "Can you see it? Will you look?" |
| 8 | Specific prompt | File, symptom and definition of fixed | Pointing exactly at the boo-boo |
| 9 | "Be ambitious" | Signals a fuller scope | "Make it the deluxe version" |
| 10 | Effort level | The main control for how deeply Claude thinks | How hard the brain works |
| 11 | `ultrathink` | Deeper reasoning for a single turn | One extra-big think |
| 12 | Interview → SPEC.md | Claude asks questions, then writes a spec | Planning a party by answering questions |
| 13 | Short CLAUDE.md | Only commands, gotchas and outside decisions | A tiny, useful fridge note |
| 14 | Skill | A saved team procedure loaded on demand | A how-to card in a drawer |
| 15 | `disable-model-invocation` | Skill runs only when the user types it | A button only you may press |
| 16 | CLI over MCP | Prefer existing CLIs like `gh` | Use the tool already in the shed |
| 17 | Pass/fail check | Something Claude can run and read | A test with a clear score |
| 18 | `/goal` | A condition checked by a separate model after each turn | A coach who says "not yet" |
| 19 | Stop hook | Script blocks Claude from finishing (exit code 2) | A door that stays shut until the job's done |
| 20 | `/code-review` | Diff reviewed by a fresh subagent | A new teacher grading the work |
| 21 | Evidence request | Ask for the commands and outputs | "Show me your work" |
| 22 | `/verify` | Builds and runs the app to check the result | Actually playing the game you built |
| 23 | "Skip style" | Keeps reviews focused on correctness | "Don't nitpick the handwriting" |
| 24 | PostToolUse hook | Runs after a tool call, for example a formatter | Auto-tidying after each step |
| 25 | Fail-closed hook | Blocks the action if the hook itself fails | If the guard is asleep, the door stays locked |
| 26 | Deny rule | Blocks tool calls in all modes | A permanent "no" |
| 27 | Rules match calls, not intent | A script can bypass a Read rule | The guard checks the door, not the window |
| 28 | `/sandbox` | OS-level filesystem and network limits | A playpen |
| 29 | Auto mode classifier | Model that screens risky actions | A lifeguard watching |
| 30 | `"$defaults"` | Keeps the built-in autoMode rules when you extend them | Don't throw away the original rules |
| 31 | Settings scopes | Local/user, repo, managed | Me, my class, my school |
| 32 | `/fewer-permission-prompts` | Builds an allowlist from your history | Learning which questions you always say yes to |
| 33 | Subagent cost | Extra tokens; parallelism, not smarter answers | More helpers, not a smarter helper |
| 34 | Read-only reviewer | Subagent with `tools: Read, Grep, Glob` | A reviewer with no pencil |
| 35 | `/clear` between tasks | Stops paying for old history | Clean desk for a new job |
| 36 | Two-correction rule | After two failed fixes, clear and re-prompt | If two tries fail, start fresh |
| 37 | Checkpoints / `/rewind` | Roll back Claude's file edits and conversation | Undo button |
| 38 | `--bare` | Script mode with no local config | A clean robot with no habits |
| 39 | `.worktreeinclude` | Gitignored files copied into new worktrees | Packing the secret notes for each desk |
| 40 | `/batch` | Splits a big change into parallel worktree units | Many hands, one big chore |

## Frameworks and mental models

**1. Diagnose the failure**

| Symptom | Cause | Fix |
|---|---|---|
| Built the wrong thing / relearns facts | Missing info | CLAUDE.md, spec, specific prompt |
| "Done" but not done | No check | Tests, `/goal`, Stop hook |
| Broke a must/never rule | Unenforced rule | Hook, deny rule, managed setting |
| Too slow or costly | Default mismatch | Mode, effort, model, subagents, `/clear` |

**2. Guidance vs enforcement ladder**
```
Prompt → CLAUDE.md / skill → /goal → Stop hook / deny rule → managed setting → branch protection + human
 (Claude decides) ───────────────────────────────────────────> (harness / people enforce)
```

**3. Effort dial**

| Situation | Effort |
|---|---|
| Brainstorm, quick renames | low |
| Everyday scoped features | medium (default) |
| Subtle bugs, flaky tests, schema changes | high / xhigh |
| Hard autonomous hunts (security) | max |
| One tricky turn | `ultrathink` |

**4. Unattended run checklist**
```
1 Done defined? (goal / spec / failing test)
2 Self-check?   (tests / Stop hook / review)
3 Boundaries?   (permissions, dontAsk, sandbox, worktree, branch)
4 Brakes?       (--max-turns, --max-budget-usd)
5 Sign-off?     (PR + human approval)
```

**5. Steering controls**

| Moment | Control |
|---|---|
| Drifting now | `Esc` |
| Wrong path | `/rewind` (or `Esc Esc`) |
| Two failed corrections | `/clear` + a better prompt |
| Quick side question | `/btw` |
| Multi-day work | `/rename`, then resume |

**6. Rule placement by audience**

| File | Applies to |
|---|---|
| `.claude/settings.local.json`, `~/.claude/settings.json` | Just me |
| `.claude/settings.json` (committed) | Everyone in the repo |
| Managed settings | Whole org, can't be overridden |

**7. Old habit → modern replacement**

| Drop | Use instead |
|---|---|
| ALL CAPS / IMPORTANT | Plain wording; hooks for hard rules |
| "think harder" | Effort / `ultrathink` |
| "don't stop, keep going" | A check, `/goal` or a Stop hook |
| Architecture tour in CLAUDE.md | Let Claude read the repo |

## Short quotes
1. "Give Claude something it can run that comes back pass or fail." — *Give Claude a check to run*
2. "CLAUDE.md is for guidelines, and Claude is allowed to decide a guideline doesn't apply." — *Enforce the rules that can't have exceptions*
3. "A reviewer that's asked to find problems will always find something." — *Review against your spec*
4. "Watch the first minute, press Esc the moment Claude drifts" — *Steer the session*
5. "Only write down what isn't in there." — *What you can stop doing*

## Q&A
1. **What are the four usual reasons a session goes wrong?** Missing information, no way to check the work, an unenforced hard rule, or a default that costs too much.
2. **What's the difference between deterministic and non-deterministic instructions?** Non-deterministic ones are read by the model, which decides. Deterministic ones are applied by the harness every time.
3. **What signals that a CLAUDE.md line belongs in a hook?** You keep adding emphasis and Claude still misses it.
4. **What test decides whether to write something down for Claude?** Could Claude find it in the code, and would it actually look? If both answers are yes, skip it.
5. **Does "think step by step" raise reasoning?** No. Effort is the control. The phrase only nudges Claude within the current effort setting.
6. **What does "be ambitious" do?** It tells Claude you want a fuller scope, with edge cases and follow-ons included.
7. **How do you go from a vague idea to a build?** Have Claude interview you and write `SPEC.md`, then build it in a fresh session.
8. **What belongs in CLAUDE.md?** Verification commands, misleading areas of the code, decisions made outside the repo, and repeated corrections.
9. **Why put team procedures in skills instead of CLAUDE.md?** Skills load only when needed, so they cost less context.
10. **How does a Stop hook block completion?** It exits with code 2. Its stderr output goes back to Claude as the reason.
11. **Why say "skip style" in a review prompt?** It stops over-fixing that adds needless abstractions.
12. **Does a `Read(./.env)` deny rule stop a script from reading .env?** No. Rules match tool calls. It does block `cat .env`.
13. **Why keep `"$defaults"` in autoMode lists?** Without it, your entries can replace the built-in rules.
14. **Where must the autoMode block live?** In `~/.claude/settings.json`. It is ignored in project settings.
15. **When is max effort worth it?** For hard problems Claude works on alone. On ordinary tasks it overthinks.
16. **Do subagents give smarter answers?** No. They give parallelism or fresh eyes, at extra token cost.
17. **What should you do after two failed corrections?** `/clear` and write a better prompt that includes what you learned.
18. **What does `--bare` skip, and what does it need?** It skips local hooks, skills, MCP servers and CLAUDE.md. It needs API-key or cloud credentials.
19. **What is `.worktreeinclude` for?** Copying small gitignored files, such as `.env`, into new worktrees.
20. **Name three old habits you can drop.** ALL CAPS emphasis, "think harder" prompts, and architecture tours in CLAUDE.md.

## Flashcards

| Front | Back |
|---|---|
| Default permission mode (terminal/VS Code) | Auto mode |
| Default model and effort | Opus 5.5 at medium |
| Deterministic tools | Hooks, deny rules, managed settings |
| Real control for thinking depth | Effort (`/effort`) |
| One-turn deeper reasoning | `ultrathink` |
| Scope booster phrase | "be ambitious" |
| User-only skill flag | `disable-model-invocation: true` |
| Add an MCP server | `claude mcp add --transport http <name> <url>` |
| Goal checker command | `/goal <condition>` |
| Stop hook block code | Exit code 2 |
| Fresh-eyes review | `/code-review` |
| Build and run the app to check | `/verify` |
| Formatter hook event | PostToolUse with matcher `Edit|Write` |
| OS-level isolation | `/sandbox` |
| Allowlist builder | `/fewer-permission-prompts` |
| Keep built-in auto rules | `"$defaults"` |
| Read-only subagent tools | `Read, Grep, Glob` |
| Cheap subagent model | `model: haiku` |
| Usage breakdown | `/usage` |
| Roll back edits or conversation | `/rewind` or `Esc Esc` |
| Side question with no history | `/btw` |
| Script mode with no local config | `--bare` |
| Refuse unapproved calls in scripts | `--permission-mode dontAsk` |
| Cap a run | `--max-turns` / `--max-budget-usd` |
| Repeat a prompt on an interval | `/loop 15m …` |
| Start a worktree session | `claude -w <name>` |
| Copy gitignored files into worktrees | `.worktreeinclude` |
| Big parallel migration | `/batch …` (5–30 units) |
