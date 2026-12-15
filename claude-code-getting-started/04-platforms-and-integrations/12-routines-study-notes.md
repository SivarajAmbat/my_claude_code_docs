# Automate Work with Scheduled Tasks (Routines) — Study Notes

> **Source:** [Automate work with scheduled tasks – Claude Code Docs](https://code.claude.com/docs/en/routines)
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

### What they are
A cloud scheduled task (previously called a **routine**) is a saved Claude Code setup: a prompt, repos and connectors that run automatically on Anthropic's cloud or your org's self-hosted runners. They keep working while your laptop is closed. It's a **research preview** in Claude Code, including on Enterprise. Tasks in claude.ai chat and Cowork are GA on Enterprise with unified Chat/Cowork. Available on Pro, Max, Ultra, Team and Enterprise. On Team/Enterprise, a single Owner toggle (Organization settings > Capabilities > Remote sessions) covers both kinds of task, and turning it off stops existing tasks. Custom roles also need the scheduled tasks permission.

**Triggers** (you can combine them; a schedule isn't required):
- **Schedule:** recurring, or a one-off at a future time
- **API:** HTTP POST with a bearer token
- **GitHub:** PR, release or issue events

Local alternatives: Desktop scheduled tasks and `/loop`.

### Example use cases
Nightly backlog grooming with a Slack summary, alert triage via the API that ends in a draft fix PR, custom PR review on `pull_request.opened`, deploy verification called from CD, weekly docs-drift PRs, and porting merged SDK changes to a sister SDK.

### Create a task
You can create one on the web (claude.ai/code/routines), in Desktop (Code tab → Scheduled), or from the CLI (`/schedule`). All three sync to the same account. Runs are full autonomous cloud sessions with shell, skills (including repo skills) and connectors. You don't pick a permission mode. What a task can reach is set by its repos, environment and connectors, so scope them tightly. Tasks are **personal**: they aren't shared, they use your limits, and their actions appear as you (commits, Slack, Linear).

**Web steps:** name + a self-contained prompt → trigger (+ to add more) → repo(s) (without a repo, a schedule-only task becomes a claude.ai chat task) → environment (network, vars, setup script, which is cached) → model and effort → connectors (all included by default; remove extras since writes are possible) → Create → Run now / History. Claude's branches use the `claude/` prefix.

**Prompt trust:** a fired saved prompt counts as the assignment, but it's not live user input and can't serve as consent for actions during the run.

**Variants:** a dialog with repo and environment in the main view (pick the repo before a GitHub trigger), and a full-page form in Desktop (the API token is shown once after Create).

**CLI:** `/schedule daily PR review at 9am`, or a one-off such as `/schedule clean up feature flag in one week`. The alias is `/routines`. API triggers are web-only. GitHub triggers from the CLI need v2.1.225+. A task without a schedule has no next run time.

### Triggers in detail
- **Schedule:** presets are entered in local time. On-the-hour runs can start a few minutes late, so pick something like 9:07. Custom cron is set in the edit dialog or with `/schedule update`. Plain cron fields are **UTC** unless a `CRON_TZ=` prefix is present. Intervals shorter than hourly are rejected. One-offs mark themselves Completed and can be re-armed via One-time/Once. Natural language works (`/schedule tomorrow at 9am, …`).
- **API:** a Fire URL plus **Generate token** (shown once; it takes effect without Save). Delete or Regenerate take effect immediately. Each token is scoped to one task. POST to `/fire` with `Authorization: Bearer`, the beta header `experimental-cc-routine-2026-04-01` and `anthropic-version`, plus an optional `text`. The `text` is a freeform string wrapped in `<routine-fire-payload>` and marked as untrusted, so the prompt must explicitly opt in to acting on it. The response contains `type: routine_fire`, a session ID and a URL. Breaking changes ship under new dated headers, and the two previous header versions keep working. It's claude.ai-only, not part of the Platform API.
- **GitHub:** needs the Claude GitHub App (`/web-setup` doesn't install it and doesn't deliver webhooks). Every event gets a new session. Per-task and per-account hourly caps apply, and events over the cap are dropped. Event categories: Pull request, Release, Issue. PR filters: author, title, body, base/head branch, labels, is draft, is merged. Operators: equals, contains, starts with, is one of, is not one of, matches regex. Regex must match the **whole** value (`.*hotfix.*`). All filters must match.

### Manage
The detail page shows repos, connectors, prompt, schedule, tokens, triggers and history. Run status is **Succeeded / Failed / Cancelled**, and it describes how the session ended, not whether the task was achieved. Archiving a succeeded run's session turns it into Cancelled. Controls: Run now, a pause switch, Edit, Delete. CLI: `/schedule list | update | run`, and you can ask why a run did nothing (v2.1.227+).

### Repos and branches
GitHub access comes from the App or `/web-setup`. If the connection is missing, runs are skipped for up to **72 h**, after which the task turns off. Runs start from the default branch, or from the PR head commit for GitHub-triggered runs on the first repo. Pushes go to `claude/…`. Use branch protection or rulesets; rules that your connected access can bypass won't block pushes.

### Connectors
These are your claude.ai MCP connectors. Local `claude mcp add` servers don't show up. Add them as connectors, or commit them in `.mcp.json` (single-repo tasks that aren't project threads).

### Permissions and artifacts
Cloud runs start in **auto mode** when it's available. A run still pauses for ask rules or repeated blocks. Otherwise it keeps the mode it launched in. Artifact publishing: in auto mode, new artifacts publish once the classifier allows it and stay private until you share them. In Accept edits runs started by a schedule or Run now, an existing artifact is republished without asking only under strict conditions. API- or GitHub-triggered runs always ask.

### Environments
The Default environment uses Limited network access with package managers allowed. Blocked hosts produce 403 or ENOTFOUND. Add domains in the environment settings; changes apply from the next run. Org-managed environments are read-only to members.

### Usage and limits
Runs use subscription usage. Hourly caps: 100 scheduled runs per account (excess runs wait); 30 Run now + API + re-arm per task (excess fails); 100 Run now/re-arm per account; 100 API fires per account. There is no overage on hourly caps. Usage credits allow metered overage on subscription limits. A paused subscription puts tasks on hold.

### Legacy "routines" naming
Still used in some Desktop third-party builds, the URL `claude.ai/code/routines`, `/routines`, and the API path, header, response type and payload tag.

### Troubleshooting
"Unknown command /schedule" usually means: API key, profile or cloud-provider auth (remove `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper`), being signed out, running inside a cloud session, cloud sessions disabled by policy, scheduled tasks off, or a missing role permission. History warnings cover concurrency limits, an unavailable environment, blocked access, temporary errors, a missing repo or branch, rejected settings, usage limits, and generic failure.

> ⚠️ **Source inconsistencies:** (1) The page mixes "scheduled task" and "routine" (URL, API, `<routine-fire-payload>`) and acknowledges the old name. (2) The research-preview note says one toggle sits at "Capabilities > Remote sessions" while other text points to an unnamed settings link. (3) Some sentences were truncated in the fetch (e.g. "The earlier name, routines,", "To answer a waiting prompt, open the run from the task's , a run can continue a thread…"). (4) The rate-limit table counts "setting a one-off task to run again" in two rows.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Cloud scheduled task | Saved prompt + repos + connectors that run automatically | A robot chore you set up once |
| 2 | Routine (legacy name) | Former name, still in URLs and the API | Its old nickname |
| 3 | Research preview | Behavior and API may change | Still a test toy |
| 4 | Schedule trigger | Recurring or one-off time | An alarm clock |
| 5 | API trigger | POST to `/fire` with a bearer token | A doorbell button others can press |
| 6 | GitHub trigger | PR, release or issue events start runs | A motion sensor on the repo |
| 7 | Combined triggers | One task, several start conditions | Several ways to ring the same bell |
| 8 | `/schedule` | CLI command to create and manage tasks | Telling Claude "do this later" |
| 9 | `/routines` | Alias for `/schedule` | Same command, old name |
| 10 | Self-contained prompt | Explicit goal and success criteria | Instructions a babysitter can follow alone |
| 11 | Prompt not consent | A fired prompt can't approve actions mid-run | A note isn't a live "yes" |
| 12 | Personal ownership | Tasks belong to you; actions appear as you | Your robot signs your name |
| 13 | `claude/` branches | Default push prefix | Claude's own drawer |
| 14 | Environment | Network, vars, cached setup script | The workshop rulebook |
| 15 | Network secrets | Safer than env vars for API keys | Keys kept in a safe |
| 16 | Connectors default-on | All MCP connectors included; remove extras | Take only the toys you need |
| 17 | Preset time zone | Presets use local time | Your own clock |
| 18 | Cron in UTC | Bare 5-field cron is UTC unless `CRON_TZ=` | World clock, not yours |
| 19 | Hourly minimum | Faster-than-hourly cron is rejected | Can't ring more than once an hour |
| 20 | On-the-hour lateness | Use :07 rather than :00 | Avoid the rush hour |
| 21 | One-off run | Runs once, then marked Completed | A single reminder |
| 22 | Fire token | Shown once; per task; regenerate or delete | A one-time-view password |
| 23 | Beta header | `experimental-cc-routine-2026-04-01` | The secret handshake version |
| 24 | `<routine-fire-payload>` | Wrapper that marks fire text as untrusted | A "don't trust this note" envelope |
| 25 | Opt-in payload | The prompt must reference the payload to act on it | Saying "read the note in the envelope" |
| 26 | Claude GitHub App requirement | Needed for webhooks | The sensor has to be installed |
| 27 | Event caps | Hourly limits; extra events are dropped | Too many rings get ignored |
| 28 | PR filters | Author, branches, labels, draft, merged… | Only ring for certain visitors |
| 29 | Full-match regex | `matches regex` tests the whole value | The pattern must cover the whole word |
| 30 | Run status | Succeeded/Failed/Cancelled = how the session ended | Did the game end, not who won |
| 31 | 72-hour grace | Missing GitHub → runs skipped, then task off | Three days to fix the key |
| 32 | Auto mode in runs | Classifier approves; pauses on ask rules or repeated blocks | A robot safety guard |
| 33 | Artifact publishing rules | Stricter for API- and GitHub-triggered runs | Ask first if a stranger rang |
| 34 | Hourly run limits | 100 per account / 30 per task, etc. | Max rides per hour |
| 35 | Usage credits | Metered overage beyond subscription limits | Paying extra coins to keep playing |
| 36 | Desktop tasks & `/loop` | Local scheduling alternatives | Alarms on your own computer |

## Frameworks and mental models

**1. Anatomy of a task**
```
[Prompt] + [Repos] + [Environment] + [Connectors] + [Model/Effort]
        ↑ fired by: Schedule | API | GitHub event
        → new cloud session per run → History
```

**2. Trigger picker**

| Need | Trigger |
|---|---|
| Nightly/weekly chores | Schedule |
| Alerts, CD pipelines, internal tools | API |
| React to PRs/releases/issues | GitHub |
| A reminder in a week | One-off schedule |

**3. Blast-radius scoping:** repos (what code) × environment network (what hosts) × connectors (what services). Shrink all three.

**4. Fire payload safety**
```
POST /fire {text} → wrapped as <routine-fire-payload> (untrusted)
   → acted on ONLY if the saved prompt explicitly says to
```

**5. Run status ≠ success**

| Status | Meaning |
|---|---|
| Succeeded | Session ended normally (the work may still be incomplete) |
| Failed | Session ended abnormally |
| Cancelled | Session archived, not failed |

**6. Rate limits**

| Action | Cap | Scope |
|---|---|---|
| Scheduled runs | 100/h | Account (waits) |
| Run now + API + re-arm | 30/h | Per task (fails) |
| Run now / re-arm | 100/h | Account |
| API fires | 100/h | Account |

**7. Scheduling options:** cloud scheduled tasks (laptop can be off) vs Desktop scheduled tasks (local files) vs `/loop` (inside an open session).

## Short quotes
1. "A scheduled task doesn't need a schedule" — *Intro*
2. "The fired prompt is therefore not live user input and can't act as approval or consent" — *Create from the web*
3. "Expressions that run more often than once per hour are rejected." — *Add a schedule trigger*
4. "The token is shown once and can't be retrieved later" — *Add an API trigger*
5. "None of these hourly limits has overage." — *Usage and limits*

## Q&A
1. **What were scheduled tasks called before?** Routines.
2. **What are the three trigger types?** Schedule, API and GitHub.
3. **Does a task need a schedule?** No. It can run on API or GitHub triggers alone.
4. **Which plans have them?** Pro, Max, Ultra, Team and Enterprise.
5. **Whose identity do task actions use?** Yours: your GitHub user and your connector accounts.
6. **What time zone does a bare cron expression use?** UTC, unless there's a `CRON_TZ=` prefix.
7. **What's the shortest allowed interval?** Once per hour.
8. **Why schedule at 9:07 instead of 9:00?** Runs exactly on the hour can start several minutes late.
9. **Can you add an API trigger from the CLI?** No. It's web only.
10. **How is fire `text` treated?** As an untrusted string wrapped in `<routine-fire-payload>`. The prompt has to opt in to acting on it.
11. **Does `/web-setup` enable GitHub triggers?** No. You need the Claude GitHub App for webhooks.
12. **How does `matches regex` behave?** It must match the whole value. Use `.*x.*` for a substring, or use `contains`.
13. **Does "Succeeded" mean the work got done?** No. It only means the session ended normally, so read the transcript.
14. **What happens if GitHub disconnects?** Runs are skipped for up to 72 h, then the task turns off.
15. **What permission mode do cloud runs use?** Auto mode when it's available.
16. **Why don't locally added MCP servers show up?** They're stored on your machine. Add them as connectors or put them in `.mcp.json`.
17. **What causes "Unknown command: /schedule"?** API-key or provider auth, being signed out, being inside a cloud session, policy, the toggle being off, or a missing role.
18. **What's the per-task hourly cap on Run now + API?** 30 (shared).

## Flashcards

| Front | Back |
|---|---|
| Old name | Routines |
| Web URL | claude.ai/code/routines |
| CLI command | `/schedule` (alias `/routines`) |
| CLI subcommands | `list`, `update`, `run` |
| Trigger types | Schedule, API, GitHub |
| Fire endpoint | `/v1/claude_code/routines/<id>/fire` |
| Beta header | `experimental-cc-routine-2026-04-01` |
| Auth header | `Authorization: Bearer <token>` |
| Payload wrapper | `<routine-fire-payload>` |
| Response type | `routine_fire` |
| Bare cron zone | UTC |
| Zone prefix | `CRON_TZ=` |
| Min interval | Hourly |
| Branch prefix | `claude/` |
| GitHub event categories | Pull request, Release, Issue |
| Webhooks need | Claude GitHub App |
| CLI GitHub trigger version | v2.1.225+ |
| Run-history Q&A version | v2.1.227+ |
| GitHub grace window | 72 hours |
| Default network | Limited + package managers |
| Scheduled runs cap | 100/h per account |
| Per-task manual cap | 30/h |
| Run statuses | Succeeded, Failed, Cancelled |
| Local alternatives | Desktop scheduled tasks, `/loop` |
| Overage on subscription limits | Usage credits |
