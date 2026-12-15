# Orchestrate subagents at scale with dynamic workflows — Study Notes

> **Source:** [Orchestrate subagents at scale with dynamic workflows – Claude Code Docs](https://code.claude.com/docs/en/workflows)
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

### What a dynamic workflow is
A workflow is a JavaScript script, written by Claude for your task, that a background runtime runs to coordinate many subagents. Your session stays usable while it runs. Workflows are available on paid plans, the Anthropic API, Bedrock, Google Cloud's Agent Platform and Foundry. On Pro you switch them on in `/config` (Dynamic workflows row).

### When to use one
Use a workflow when a task needs more agents than one conversation can manage, or when you want the orchestration saved as a script you can rerun. Examples: repo-wide bug sweeps, a 500-file migration, research with cross-checked sources, or a plan drafted from several angles. The key difference from subagents, skills and agent teams is that **the script holds the plan** and the intermediate results, so Claude's context only gets the final answer. Because the plan is in code, a workflow can also build in quality patterns such as agents adversarially reviewing each other.

### Bundled workflow: `/deep-research`
`/deep-research <question>` fans out web searches, fetches and cross-checks sources, votes on claims and returns a cited report with weak claims filtered out. Claims that couldn't be checked are marked unverified, not refuted. It needs the WebSearch tool. You approve the run, then watch it with `/workflows` or in the task panel below the input box.

### Watching a run
`/workflows` lists runs, or opens the run directly if there is only one. The progress view shows phases with agent counts. Keys: arrows to navigate, Enter/→ to drill in, Esc/← to go back, `j`/`k` to scroll, `f` to filter, `p` to pause or resume, `x` to stop, `r` to restart an agent, `s` to save as a command. The agent detail shows the agent's prompt, recent tool calls, result and its own task list.

### Getting Claude to write one
- Put the keyword **`ultracode`** in a prompt, or simply ask for "a workflow", for a one-off run.
- `/effort ultracode` makes Claude plan workflows for every substantive task in the session. `claude --effort ultracode` also sets effort to xhigh.
- To skip the keyword: wrap it in backticks, press Backspace or Alt+W after it, or turn off the "Ultracode keyword trigger" in `/config`.
- The keyword only works in input you typed yourself. It does nothing in `-p` prompts, unstamped SDK input, scheduled tasks, webhooks or PR comments.
- With ultracode on, expect more tokens. The Large-workflow warning, the concurrent-subagent limit and the first-launch auto-mode approval are all skipped. Turn it off with `/effort ultracode off`. Before v2.1.284 the behavior was different (it set xhigh, and `off` errored).

### Approval
In the CLI you choose: Yes, run it / Yes and don't ask again (only for named workflows) / View raw script / No. Ctrl+G opens the script in your editor. By mode: auto prompts on the first launch only; manual and accept-edits prompt every run; bypass never prompts. In `-p`/SDK runs the Workflow tool call is approved like any tool: an allow rule (`Workflow` or `Workflow(<name>)`), auto mode, bypass, a PreToolUse hook (not enough on its own in plan mode) or host approval. The Desktop app shows a card with Once / Always / Deny.

### Saving and sharing
Press `s` in `/workflows` to save. Save to `.claude/workflows/` (project, shared) or `~/.claude/workflows/` (personal, follows `CLAUDE_CONFIG_DIR`). Symlink checks are stricter for the project location. In a monorepo, the closest existing `.claude/workflows/` wins, and a project workflow beats a personal one with the same name. Plugins ship workflows in `workflows/` (or via the manifest field), namespaced like `/acme-tools:release-audit`. Input arrives in the `args` global as structured data, and is undefined if omitted.

### Example shapes
Audit many files and verify the findings; fix until a check passes; parallel migration in isolated copies; per-file review merged into one ranked summary; multi-source research; search in rounds until no new results appear.

### Script anatomy
`export const meta = { name, description }` must come first, as a plain literal. The body uses top-level await with `agent()`, `pipeline()`, `parallel()`, `phase()`, `log()` and `args`. `agent()` returns `null` if stopped or on an unrecoverable error, which is why results are often run through `.filter(Boolean)`. A `schema` option forces JSON output. Self-contradictory schemas fail before the agent starts, and validation is retried 5 times. `Date.now()`, `Math.random()` and no-argument `new Date()` throw, so relaunches stay deterministic. Load `/workflow-authoring` (v2.1.248+) before editing.

### Runtime
The script runs isolated from your conversation. Unless started from a file path, the script is saved under `~/.claude/projects/` for that session. Only readable scripts can run (use the add-directory command for outside paths). Prompt caching is shared between matching sibling agents. The first agent leads and the others are held up to 5000 ms by default. The cache lasts 5 min by default, with a 1-hour option at a higher cost.

### Limits
No user input mid-run. No direct file or shell access from the script itself. No `import()`. 16 concurrent agents by default (`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` 1–256, v2.1.269+). Up to 4,096 items per `parallel`/`pipeline` call. 1,000 `agent()` calls per run.

### Resume and replay
Pause and resume with `p`. A stopped run can be relaunched once its old agents have exited. Replay follows start order: completed agents return cached results until the first changed prompt, after which everything reruns. Failed agents rerun along with everything after them. Stopping one agent counts as a failure. Usage-limit failures (v2.1.318+) rerun more selectively. Leaving the session doesn't keep the run going: relaunch in the background session, or `claude --resume` and relaunch. If no saved results exist you get a "nothing to resume" error.

### Usage limits and stalls
On claude.ai subscriptions in interactive or Code-tab local sessions with `autoContinueAtUsageLimit` on, a run pauses at the limit and auto-continues if the reset is within 24 h, at most twice. Stalled agents restart automatically, up to 5 restarts. Tune with `stallMs` per agent or `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS`. "Lost its reply" errors come from `CLAUDE_STREAM_IDLE_TIMEOUT_MS` instead.

### Cost and size
Runs can use many tokens, so trial on a small slice first. A Large workflow warning appears above 25 agents or 1.5M projected tokens; it is advisory only. `workflowSizeGuideline`: unrestricted / small (<5) / medium (<10) / large (<50). The default is medium, or small on Pro (v2.1.271+). Agent models follow the normal precedence, and you can ask for smaller models on easy stages.

### Turning off
Use `/config`, `"disableWorkflows": true` or `CLAUDE_CODE_DISABLE_WORKFLOWS=1`. Managed settings work for organizations, but the admin toggle alone may not stop runs going through an `ANTHROPIC_BASE_URL` gateway. Runs already in progress keep going.

> ⚠️ **Inconsistency flags:** some link text is missing in the fetched page (e.g. the name of the 1-hour cache setting, the hold-time env var and the add-directory command). The source also says no managed setting can rule out ultracode alone, yet turning workflows off removes the toggle, so "off" is all-or-nothing. Several version gates (v2.1.284, v2.1.305, v2.1.318) are noted inline and may change.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Dynamic workflow | JS script orchestrating many subagents in the background | A recipe card the kitchen robots follow |
| 2 | Workflow runtime | Isolated executor for the script | The kitchen where the recipe runs |
| 3 | Subagent | Worker Claude spawns for a task | One helper robot |
| 4 | Agent team | Lead agent supervising peer sessions | A team captain with players |
| 5 | Script-held plan | Loop/branch/results live in code, not context | The plan is written down, not remembered |
| 6 | `/deep-research` | Bundled cited-research workflow | A homework team that checks each other |
| 7 | `/workflows` | List and progress view of runs | The scoreboard |
| 8 | Task panel | One-line run progress under the input | A little status ticker |
| 9 | `ultracode` keyword | One-prompt opt-in to a workflow | Magic word for "use the team" |
| 10 | `/effort ultracode` | Session-wide automatic workflows | Team mode always on |
| 11 | Keyword dismissal | Backticks, Backspace, Alt+W, /config | Saying the word without casting the spell |
| 12 | Human-stamped input | Only typed prompts trigger the keyword | Only you can say the magic word |
| 13 | Approval prompt | Yes / don't ask again / view script / No | "Can the team start?" |
| 14 | `Workflow` allow rule | Pre-approves workflows in -p/SDK | A standing permission slip |
| 15 | Save location | `.claude/workflows/` vs `~/.claude/workflows/` | Shared shelf vs your own shelf |
| 16 | Plugin namespace | `/plugin:name` command | Last name on the recipe |
| 17 | `args` global | Structured input to a saved workflow | Ingredients you bring today |
| 18 | `meta` block | First-statement literal with name/description | The recipe's title card |
| 19 | `agent()` | Spawns one subagent | Call one helper |
| 20 | `pipeline()` | One agent per item | One helper per toy |
| 21 | `parallel()` | Run tasks concurrently, wait for all | Everyone works at once |
| 22 | `phase()` / `log()` | Group agents under a title; show messages | Chapter headings and notes |
| 23 | `schema` option | Force JSON-shaped output, 5 validation tries | Fill in the form exactly |
| 24 | `null` result | Stopped/errored agent output | An empty lunchbox |
| 25 | Determinism ban | `Date.now`, `Math.random` throw | Same recipe gives same steps |
| 26 | `/workflow-authoring` | Skill with the script-writing reference | The recipe-writing manual |
| 27 | Shared prompt cache | Matching siblings reuse a prefix | Sharing a photocopy instead of rewriting |
| 28 | Concurrency limit | 16 agents by default, tunable to 256 | Only so many seats at the table |
| 29 | 1,000-call cap | Max `agent()` calls per run | Stops endless loops |
| 30 | Replay order | Cache until first changed prompt, then rerun | Redo from the first changed step |
| 31 | Usage-limit pause | Waits for reset and auto-continues | Napping until recess is over |
| 32 | Stall restart | Silent agent restarted, max 5 times | Poke a sleepy helper |
| 33 | `stallMs` | Per-agent stall window | How long before poking |
| 34 | Large workflow warning | >25 agents or >1.5M tokens | "Wow, that's a big team!" |
| 35 | `workflowSizeGuideline` | Advisory agent-count target | Suggested team size |
| 36 | `disableWorkflows` | Setting to turn workflows off | Closing the kitchen |

## Frameworks and mental models

**1. Who holds the plan?**

| Primitive | Orchestrator | Results live in | Scale |
|---|---|---|---|
| Subagents | Claude | Context | Few per turn |
| Skills | Claude via prompt | Context | Few |
| Agent teams | Lead agent | Shared task list | Handful |
| Workflows | Script | Variables | Dozens–hundreds |

**2. Run lifecycle**
```
Prompt (ultracode / ask) → Claude writes script → approval → background run
  → /workflows monitor (p, x, r) → report in session → s to save as /name
```

**3. Approval by mode**

| Mode | Prompted? |
|---|---|
| Auto | First launch only |
| Manual / accept edits | Every run (unless "don't ask again") |
| Bypass | Never |
| -p / SDK | Via normal permission rules |

**4. Relaunch replay rule**
```
A ✓cached → B ✗failed → C, D rerun (even if done)
Edit reorders to A, C, B, D → A cached; C, B, D rerun
```

**5. Common workflow shapes**: fan-out + verify · fix-until-green · isolated migration · map-reduce review · multi-source research · search until no new results.

**6. Size guideline ladder**

| Value | Target agents |
|---|---|
| small | <5 |
| medium (default) | <10 |
| large | <50 |
| unrestricted | task-sized |

## Short quotes
1. "A workflow moves the plan into code." — *When to use a workflow*
2. "Claude's context holds only the final answer." — *When to use a workflow*
3. "The script coordinates the agents" — *Behavior and limits*
4. "The warning is advisory: it doesn't pause or limit the run." — *Cost*
5. "A run that was already in progress keeps going." — *Turn workflows off*

## Q&A
1. **What is a dynamic workflow?** A Claude-written JS script that a background runtime runs to orchestrate many subagents.
2. **How does it differ from agent teams?** The script, not a lead agent, decides what runs next, and the results live in variables.
3. **What does `/deep-research` need?** The WebSearch tool.
4. **Two ways to get a workflow?** Use the `ultracode` keyword or ask in a prompt, or set `/effort ultracode` for the session.
5. **Does the keyword work in `claude -p`?** No. Only typed, human-stamped input counts.
6. **What does ultracode skip?** The Large workflow warning, the concurrent-subagent limit and the first auto-mode approval.
7. **How do you approve workflows in `-p` runs?** Allow `Workflow` or `Workflow(<name>)`, or use auto/bypass mode, a hook or host approval.
8. **Where do saved workflows go?** `.claude/workflows/` (project) or `~/.claude/workflows/` (personal).
9. **Which wins on a name clash?** The project workflow, and the closest directory within a monorepo.
10. **How is input passed?** Through the `args` global, as structured data.
11. **Why do `Date.now()`/`Math.random()` throw?** So relaunches repeat the same `agent()` calls.
12. **Why use `.filter(Boolean)`?** To drop `null` results from stopped or failed agents.
13. **Default concurrent agents?** 16, adjustable from 1 to 256 via an env var.
14. **What happens on relaunch after a failed agent?** It and every agent started after it rerun.
15. **When does a run pause at a usage limit?** Subscription, interactive/Code-tab session, auto-continue on, reset within 24 h, fewer than 3 waits.
16. **How many stall restarts?** Up to 5, so 6 attempts in total.
17. **When does the Large workflow warning appear?** Above 25 agents or 1.5M projected tokens.
18. **How do you disable workflows?** `/config` toggle, `disableWorkflows: true` or `CLAUDE_CODE_DISABLE_WORKFLOWS=1`.

## Flashcards

| Front | Back |
|---|---|
| Opt-in keyword | `ultracode` |
| Session-wide toggle | `/effort ultracode` |
| Bundled workflow | `/deep-research` |
| Monitor runs | `/workflows` |
| Save run as command key | `s` |
| Pause/resume key | `p` |
| Stop key | `x` |
| Open script in editor | Ctrl+G |
| Project save dir | `.claude/workflows/` |
| Personal save dir | `~/.claude/workflows/` |
| Input global | `args` |
| First statement of script | `export const meta` |
| One agent per item | `pipeline()` |
| Concurrent set | `parallel()` |
| Schema validation attempts | 5 |
| Max items per call | 4,096 |
| Max agent() calls | 1,000 |
| Default concurrency | 16 |
| Concurrency env var | `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` |
| Cache hold default | 5000 ms |
| Max stall restarts | 5 |
| Per-agent stall option | `stallMs` |
| Large warning thresholds | 25 agents / 1.5M tokens |
| Size setting key | `workflowSizeGuideline` |
| Disable env var | `CLAUDE_CODE_DISABLE_WORKFLOWS=1` |
| Editing reference skill | `/workflow-authoring` |
