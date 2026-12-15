# Debug your configuration — Study Notes

> **Source:** [Debug your configuration – Claude Code Docs](https://code.claude.com/docs/en/debug-your-config)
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

### Why config "doesn't work"
When an instruction is ignored or a feature is missing, there are three usual causes: the file never loaded, it loaded from a different place than you expected, or another file overrode it. The page is about checking what actually loaded. Install, login and network problems are covered on other troubleshooting pages.

### See what loaded into context
Run `/context` first. It breaks the context window into categories: system prompt, tools, MCP tools, subagents (with where each came from), memory files, skills and messages. `/context all` expands the per-item list. Follow up with a command for the area you care about: `/memory`, `/skills`, `/hooks`, `/mcp`, `/permissions`, `/doctor`, `/debug [issue]` and `/status`.
- Subdirectory CLAUDE.md files load only when needed, so they won't show at session start.
- If a file loaded but Claude still ignores a rule, the wording is usually the problem. Vague rules, rules that conflict between files, and very long files all lower adherence.
- CLAUDE.md is guidance, not enforcement. To block an action, use permissions or hooks. Bash/PowerShell rules can miss the same command written another way, so they are not a security boundary.

### Check resolved settings
Scopes merge. Managed settings apply first. After that, the closer scope wins: local beats project, and project beats user. CLI flags and environment variables add another override layer. `claude doctor` (run in the shell, no session) prints read-only diagnostics. `/doctor` inside a session also suggests fixes and asks before applying them. `/status` shows which sources are active, including managed settings.

### Check MCP servers
Use `/mcp` for status. Common failures:
- Project servers in `.mcp.json` need a one-time approval. If you dismissed it, run `claude mcp reset-project-choices` and restart.
- **Failed** status → often a relative path in `command`/`args`. These resolve from the launch directory, not from where `.mcp.json` sits.
- **Connected but zero tools** → Reconnect. If that doesn't help, run `claude --debug=mcp` and read stderr in `~/.claude/debug/<session-id>.txt`.

### Check hooks
If a hook is **missing from `/hooks`**: it may be in a standalone file (hooks belong under the `"hooks"` key in a settings file), or its matcher may be an array (invalid). An invalid array under PreToolUse, PermissionRequest or PreSkillShellCommand stops the rest of that file's hooks from loading. A hook in a skill's frontmatter only appears after the skill is invoked.
If a hook **shows but never fires**, check the matcher. Use `|` to list several tools (`"Edit|Write"`). A comma works the same way from v2.1.191. A misspelled tool name fails silently. Edits to `settings.json` apply live after a short delay, so no restart is needed (v2.1.257+ also picks up a `.claude/` folder created mid-session). To watch hooks being evaluated, run `claude --debug`.

### Test against a clean configuration
`claude --safe-mode` turns off your customizations: CLAUDE.md, skills, plugins, hooks, MCP, custom commands/agents, output styles, keybindings, auto memory, themes, LSP, status line and more. Auth, model, built-in tools and permissions still work. Some managed (organization) configuration stays on in safe mode, such as policy and managed hooks. Other parts are turned off, such as managed skills, CLAUDE.md and MCP.
For a deeper test, start from an empty directory with a fresh `CLAUDE_CONFIG_DIR` and `--setting-sources user`. If the problem goes away, add your config files back one at a time. If it stays, look at managed settings (`/status`), environment variables and general troubleshooting. Seeing the first-run screens again tells you the clean directory is in use. In PowerShell the variable stays set for the whole window until you remove it.

### Common causes (symptom → fix)
The page closes with a symptom/cause/fix checklist. See Framework 5 for a condensed version.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/context` | Shows everything in the current context window by category | Emptying your backpack to see what's inside |
| 2 | `/context all` | Expanded per-item breakdown | Looking at every pencil, not just "pencils" |
| 3 | `/memory` | Lists memory file locations and the auto memory toggle | The list of notes Claude reads |
| 4 | `/skills` | Lists skills from project, user and plugins | Claude's trick list |
| 5 | `/hooks` | Shows active hook configs | The list of alarms you've set |
| 6 | `/mcp` | MCP servers and connection status | Which toy boxes are plugged in |
| 7 | `/permissions` | Allow/deny rules currently in effect | The house rules in force right now |
| 8 | `/doctor` | In-session checkup that proposes fixes | A doctor who also offers medicine |
| 9 | `claude doctor` | Read-only shell diagnostics, no session | A quick thermometer check |
| 10 | `/debug [issue]` | Turns on debug logging and asks Claude to diagnose | Asking Claude to read its own diary |
| 11 | `/status` | Active settings sources, incl. managed | Who's in charge right now |
| 12 | On-demand subdirectory CLAUDE.md | Loads only when Claude touches that folder | A note that appears when you open that drawer |
| 13 | Instruction adherence | How reliably Claude follows a loaded rule | Whether Claude listens, not just hears |
| 14 | Guidance vs enforcement | CLAUDE.md advises; permissions/hooks block | Asking nicely vs locking the door |
| 15 | Settings scopes | Managed, user, project, local | Layers of rules from school to your desk |
| 16 | Precedence | Managed first, then local > project > user | The closest grown-up wins |
| 17 | Override layer | CLI flags and env vars override files | A last-minute sticky note |
| 18 | Project MCP approval | One-time OK needed for `.mcp.json` servers | Saying "yes, this friend can visit" |
| 19 | `claude mcp reset-project-choices` | Brings the approval prompt back | Un-doing a "no" |
| 20 | Relative path pitfall | Paths resolve from the launch folder | Directions that only work from your front door |
| 21 | `claude --debug=mcp` | MCP-focused debug logging | Listening only to the toy box's complaints |
| 22 | Debug log | `~/.claude/debug/<session-id>.txt` | Claude's diary file |
| 23 | `"hooks"` key | Where hooks live in settings | The hooks shelf |
| 24 | Matcher | String naming the tools a hook reacts to | The name tag the alarm listens for |
| 25 | `|` separator | Matches several tools in one string | "This OR that" |
| 26 | Case-sensitive tool names | `Bash`, not `bash` | Names need capital letters |
| 27 | Live settings reload | `settings.json` edits apply without a restart | Changes that work right away |
| 28 | Skill-frontmatter hooks | Register only once the skill is invoked | Alarm set only when you open the game |
| 29 | `--safe-mode` | Session with your customizations off | Playing with the factory settings |
| 30 | Managed config in safe mode | Some org policy and hooks stay on | School rules still apply at home-base |
| 31 | `CLAUDE_CONFIG_DIR` | Points Claude at another config folder | A spare, empty bedroom |
| 32 | `--setting-sources user` | Skips project-level config | Ignore this classroom's posters |
| 33 | Bisecting config | Add files back one at a time to find the culprit | Putting toys back until it breaks |
| 34 | `~/.claude.json` vs `~/.claude/settings.json` | App state vs real settings | The diary vs the rulebook |
| 35 | `SKILL.md` folder layout | `.claude/skills/name/SKILL.md` | Each trick gets its own folder |
| 36 | `disable-model-invocation` | Only the user can trigger the skill | A button only you can press |
| 37 | `omitClaudeMd` | Subagent setting that skips CLAUDE.md | Helper who skips the fridge note |
| 38 | `mcpServers` key in `.mcp.json` | The required key, at the repo root | The correct label on the toy box |

## Frameworks and mental models

**1. Three root causes**
```
Config ignored?
 ├─ Didn't load at all ........ /context, /memory, /skills, /hooks, /mcp
 ├─ Loaded from the wrong place  check paths and scopes
 └─ Overridden ................ /status, precedence, env vars
```

**2. Settings precedence ladder**

| Order | Layer |
|---|---|
| Applied first | Managed |
| Highest of the rest | Local (`settings.local.json`) |
| Middle | Project (`.claude/settings.json`) |
| Lowest | User (`~/.claude/settings.json`) |
| Extra layer | CLI flags / env vars |

**3. Hook triage**
```
Not in /hooks? → wrong file? array matcher? skill not invoked?
In /hooks, never fires? → matcher: "|" list, exact case, spelling, version for ","
Still stuck → claude --debug and watch evaluation
```

**4. MCP status decoder**

| `/mcp` shows | Likely cause | Action |
|---|---|---|
| Missing / disabled | Approval dismissed | `claude mcp reset-project-choices` |
| Failed | Relative path | Use absolute paths |
| Connected, 0 tools | No tool list returned | Reconnect → `--debug=mcp` |

**5. Common pitfalls (condensed)**

| Symptom | Fix |
|---|---|
| Global permissions/hooks ignored | Put them in `~/.claude/settings.json`, not `~/.claude.json` |
| Skill not listed | Use the folder + `SKILL.md` layout |
| Skill never auto-runs | Check for `disable-model-invocation` and the description wording |
| Explore/Plan ignore CLAUDE.md | Restate the rule in the delegating prompt |
| MCP in settings.json ignored | Put it in root `.mcp.json` under `mcpServers` |
| `Bash(rm *)` bypassed | Use a PreToolUse hook |
| No cleanup at exit | Add a SessionEnd hook |

**6. Isolation ladder:** normal session → `--safe-mode` → clean `CLAUDE_CONFIG_DIR` + `--setting-sources user` → bisect files back in.

## Short quotes
1. "the closer scope overrides the broader one" — *Check resolved settings*
2. "To block an action, use permissions or hooks." — *See what loaded into context*
3. "A misspelled tool name produces a matcher that matches nothing" — *Check hooks*
4. "Authentication, model selection, built-in tools, and permissions work normally." — *Test against a clean configuration*

## Q&A
1. **What should you run first when config seems ignored?** `/context` (or `/context all`).
2. **Why might a subdirectory CLAUDE.md be missing from `/context`?** These files load on demand, not at startup.
3. **A rule loaded but Claude ignores it. Why?** Usually the wording: it's vague, it conflicts with another file, or the file is too long.
4. **Is a Bash deny rule a security boundary?** No. The same command written differently can get past it. Use hooks.
5. **What is the precedence among user, project and local?** Local > project > user. Managed settings apply first.
6. **`claude doctor` vs `/doctor`?** The first is a read-only shell check. The second runs in a session and offers fixes.
7. **A project MCP server never shows up. Why?** The approval prompt was dismissed. Reset it with `claude mcp reset-project-choices`.
8. **Why do relative MCP paths break?** They resolve from the folder you launched Claude in.
9. **MCP shows connected with 0 tools. What next?** Reconnect, then run `claude --debug=mcp` and read stderr in the debug log.
10. **Where do project/user hooks go?** Under `"hooks"` in a settings file. Only plugins use `hooks/hooks.json`.
11. **How do you match Edit and Write in one matcher?** `"Edit|Write"`.
12. **Do settings edits need a restart?** No. They apply after a short delay.
13. **What does `--safe-mode` keep working?** Auth, model selection, built-in tools and permissions.
14. **How do you run with a truly clean config?** Use an empty directory, a new `CLAUDE_CONFIG_DIR` and `--setting-sources user`.
15. **What does seeing the first-run screens tell you?** That the clean config directory is in use.
16. **The problem persists in a clean config. Where do you look?** Managed settings (`/status`), environment variables and general troubleshooting.
17. **Why do Explore/Plan subagents ignore CLAUDE.md?** They skip it at startup. Restate the instruction in your prompt.
18. **Why does an MCP block in `settings.json` do nothing?** `settings.json` doesn't read `mcpServers`.

## Flashcards

| Front | Back |
|---|---|
| First diagnostic command | `/context` |
| Expand context breakdown | `/context all` |
| Active settings sources | `/status` |
| Effective allow/deny rules | `/permissions` |
| Read-only shell check | `claude doctor` |
| Re-show MCP approval | `claude mcp reset-project-choices` |
| MCP debug logging | `claude --debug=mcp` |
| Debug log path | `~/.claude/debug/<session-id>.txt` |
| Multi-tool matcher | `"Edit|Write"` |
| Comma separator works from | v2.1.191 |
| Matcher case | Case-sensitive (`Bash`) |
| Hooks location | `"hooks"` key in settings.json |
| Disable customizations | `claude --safe-mode` |
| Alternate config dir | `CLAUDE_CONFIG_DIR` |
| Skip project config | `--setting-sources user` |
| Skill file layout | `.claude/skills/name/SKILL.md` |
| User-only skill flag | `disable-model-invocation: true` |
| Project MCP file | `.mcp.json` at repo root, `mcpServers` key |
| `~/.claude.json` holds | App state / UI toggles, not settings |
| Block `rm` reliably | PreToolUse hook |
| Run cleanup at exit | SessionEnd hook |
| Subagent skip-CLAUDE.md field | `omitClaudeMd` |
| Local overrides | settings.local.json > settings.json > user |

> **Flag:** The source mentions both "PowerShell" and "Bash" rules as non-boundaries but only gives a Bash example. There is also a rendering glitch where `.claude/settings.json` and `CLAUDE.md` run together. Several cross-links appear blank in the fetched text.
