# Extend Claude Code (Features Overview) — Study Notes

> **Source:** [Extend Claude Code – Claude Code Docs](https://code.claude.com/docs/en/features-overview)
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

### Overview
The built-in tools handle most coding. This page covers the **extension layer**, which changes what Claude knows, connects it to outside systems, and automates work. Extensions: CLAUDE.md (always-on context), output styles (role, tone, format), skills (reusable knowledge and workflows, the most flexible), code intelligence (LSP), MCP (external services), subagents (isolated loops that return summaries), dynamic workflows (scripts that run many subagents), cross-session messaging, hooks (actions fired on lifecycle events), artifacts (session output as a private web page), and plugins/marketplaces (packaging). Beginners should start with CLAUDE.md.

### Match features to goals
Features run along a spectrum: always-on context → on-demand capabilities → event-driven automation. Plugins bundle skills, hooks, subagents and MCP. Plugin skills are namespaced (`/plugin:skill`) so they don't collide.

### Build up over time (trigger → add)
Each feature has a "you need this now" signal. Claude repeats a mistake → CLAUDE.md. You keep asking for the same response format → output style. You retype a prompt → user-invocable skill. You paste a playbook a third time → skill. You copy data from a tool Claude can't see → MCP. Claude hunts for symbols → code intelligence plugin. Side-task output floods the chat → subagent. Something must happen every time → hook. A second repo needs the same setup → plugin. The same signals tell you when to revise what you already have.

### Comparisons
- **Skill vs subagent:** a skill is content loaded into a context; a subagent is a worker with its own context. They combine (the `skills:` field, `context: fork`).
- **CLAUDE.md vs skill:** always loaded vs on demand. Keep CLAUDE.md under ~200 lines.
- **CLAUDE.md vs output style:** facts about the project vs how responses look. Neither is enforced.
- **CLAUDE.md vs rules vs skills:** rules in `.claude/rules/` can be path-scoped.
- **Subagent vs dynamic workflow:** Claude decides turn by turn vs a script decides; use workflows for big jobs or cross-checked findings.
- **MCP vs skill:** tools and data access vs know-how for using them.
- **Hook vs skill:** deterministic, zero context cost vs interpreted by Claude. Guardrails belong in hooks (e.g. a PreToolUse hook that blocks `.env` edits). A CLAUDE.md "never" is only a request.

### Precedence
CLAUDE.md files and hooks all apply together, so keep CLAUDE.md files consistent. For skills, subagents and MCP servers with the same name, only one wins, and org-managed versions win first. After that: skills → personal beats project; subagents → project beats personal; MCP → personal-in-this-project, then project-shared, then user-global.

### Combine features
Common pairs: Skill+MCP (connection plus know-how), Skill+Subagent (`/audit` fanning out), CLAUDE.md+Skills (rule plus full guide), Hook+MCP (post-edit Slack notice).

### Context costs
Every feature takes up context and can add noise. CLAUDE.md and output style cost on every request. Skill descriptions cost a little on every request. MCP costs little until a tool is used. Code intelligence costs little and may save reads. Subagents are isolated. Hooks cost nothing unless they return output. Use `disable-model-invocation: true` for skills with side effects. `/mcp` shows server status and `/context all` shows per-tool tokens. Subagents start with their own prompt, their listed skills, CLAUDE.md and git status (built-in Explore/Plan start without these; `omitClaudeMd` drops CLAUDE.md). Forks get the parent's conversation.

> ⚠️ **Source note:** the comparison list names six tabs, but the text also includes a seventh comparison (Hook vs Skill). The "Understand how features load" tab list names only three tabs, yet the content covers skills and subagents too. Several link targets are blank, and "/code-review/batch" looks like two skill names run together (`/code-review`, `/batch`).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Extension layer | Features added on top of the built-in tools | Accessories for your robot |
| 2 | CLAUDE.md | Persistent instructions loaded every session | The fridge note |
| 3 | Output style | Session-wide role, tone and format | Choosing Claude's voice |
| 4 | Skill | Markdown file with knowledge or a workflow | A recipe card |
| 5 | Reference skill | Knowledge used throughout the session | A cookbook on the shelf |
| 6 | Action skill | Invocable task like `/deploy` | A "do this now" button |
| 7 | Code intelligence | Language-server navigation and diagnostics | A map of where every word lives |
| 8 | MCP | Protocol connecting external services | A phone line to other apps |
| 9 | Subagent | Isolated worker returning a summary | A helper in another room |
| 10 | Dynamic workflow | Script running many subagents, one result | A team captain with a plan |
| 11 | Cross-session messaging | Passing a message between your sessions | Passing notes between classrooms |
| 12 | Hook | Action fired on a lifecycle event | A doorbell that triggers a chime |
| 13 | Artifact | Session output as a private interactive web page | A poster instead of a whisper |
| 14 | Plugin | Installable bundle of extensions | A toy box with many toys |
| 15 | Marketplace | Place to distribute plugins | The toy store |
| 16 | Namespacing | `/plugin:skill` naming avoids clashes | Last names for toys |
| 17 | Rules (`.claude/rules/`) | Topic instructions, optionally path-scoped | Rules just for the kitchen |
| 18 | `paths` frontmatter | Restricts a rule to matching files | Only applies in certain rooms |
| 19 | `context: fork` | Run a skill in isolated context | Do the recipe in another kitchen |
| 20 | `skills:` field | Preloads skills into a subagent | Packing a helper's lunchbox |
| 21 | `disable-model-invocation` | Only you can trigger the skill; no description cost | A button only grown-ups press |
| 22 | PreToolUse hook | Fires before a tool runs, can block it | A guard at the door |
| 23 | PostToolUse hook | Fires after a tool runs, e.g. lint | Clean-up after play |
| 24 | Determinism | Hooks always fire; skills are interpreted | Alarm clock vs reminder from a friend |
| 25 | Guardrail | Rule enforced by a hook, not a prompt | A locked door, not a "please" sign |
| 26 | Precedence | Which same-named feature wins | Who gets the last cookie |
| 27 | Managed (org) features | Admin-deployed features that win | Principal's rules |
| 28 | Context cost | Tokens a feature consumes | How heavy the backpack is |
| 29 | Tool search | Deferred loading of MCP schemas | Opening a manual only when needed |
| 30 | `/mcp` | Show MCP connection status | Checking which phones have signal |
| 31 | `/context all` | Per-item token breakdown | Weighing every item in the bag |
| 32 | `omitClaudeMd` | Subagent starts without CLAUDE.md | Helper who skips the fridge note |
| 33 | 200-line rule of thumb | Keep CLAUDE.md short; move the rest out | Short notes get read |

## Frameworks and mental models

**1. Spectrum of activation**
```
Always-on ───────────── On-demand ───────────── Event-driven
CLAUDE.md, style     skills, subagents, MCP         hooks
```

**2. Trigger → add (paraphrased)**

| Signal | Add |
|---|---|
| Same mistake twice | CLAUDE.md |
| Same format request | Output style |
| Same prompt retyped | Skill (user-invocable) |
| Data Claude can't see | MCP |
| Noisy side task | Subagent |
| Must always happen | Hook |
| Second repo | Plugin |

**3. Request vs enforcement**
```
"never edit .env" in CLAUDE.md/skill  → request (may vary)
PreToolUse hook that blocks           → enforcement (always)
```

**4. Precedence cheat table**

| Feature | Rule |
|---|---|
| CLAUDE.md, hooks | All apply |
| Skills | Org > personal > project |
| Subagents | Org > project > personal |
| MCP | Org > local-project personal > project shared > user |

**5. Context cost ladder (low → high)**: Hooks (0) · Subagents (isolated) · MCP (names) · Code intel · Skill descriptions · CLAUDE.md / output style (full, every request)

**6. Combination patterns**: MCP = pipe, Skill = manual · Skill fans out to Subagents · CLAUDE.md = headline rule, Skill = full guide · Hook triggers MCP action.

## Short quotes
1. "are the most flexible extension" (said of skills) — *Overview*
2. "Keep CLAUDE.md under 200 lines." — *Compare similar features*
3. "is a request, not a guarantee" (said of "never edit .env" written as an instruction) — *Hook vs Skill*
4. "Every feature you add consumes some of Claude's context." — *Understand context costs*

## Q&A
1. **Where should a new user start?** CLAUDE.md for project conventions.
2. **What's the most flexible extension?** Skills.
3. **How do plugin skills avoid name clashes?** Namespacing like `/my-plugin:review`.
4. **When do you add a hook?** When something must happen every time without asking.
5. **Skill vs subagent, in one line?** A skill is content; a subagent is an isolated worker.
6. **Can a skill run isolated?** Yes, with `context: fork`.
7. **CLAUDE.md vs output style?** What Claude knows vs how it responds.
8. **When are rules better than CLAUDE.md?** For path- or language-specific guidance loaded only for matching files.
9. **Subagent vs dynamic workflow?** Claude steers subagents turn by turn; a workflow script controls many subagents.
10. **How do MCP and skills relate?** MCP gives the tools; a skill teaches how to use them well.
11. **Why put guardrails in hooks?** Hooks are deterministic. Instructions can be ignored.
12. **Same skill name in personal and project?** Personal wins, unless the org manages one.
13. **Same subagent name?** Project wins over personal.
14. **What costs context on every request?** CLAUDE.md, the active output style, and skill descriptions.
15. **What's the context cost of hooks?** Zero, unless they return output.
16. **What do subagents start with?** Their own prompt, listed skills, CLAUDE.md and git status (Explore/Plan omit these), plus the lead's prompt.
17. **How do you see MCP status and per-tool tokens?** `/mcp` and `/context all`.

## Flashcards

| Front | Back |
|---|---|
| Always-on context | CLAUDE.md |
| Response voice/format | Output style |
| Invocable workflow | Skill (`/name`) |
| External service | MCP |
| Isolated worker | Subagent |
| Script of many subagents | Dynamic workflow |
| Event automation | Hook |
| Packaging/distribution | Plugin + marketplace |
| Visual shareable output | Artifact |
| Path-scoped instructions | `.claude/rules/` + `paths` |
| Preload skills in subagent | `skills:` field |
| Skill in isolated context | `context: fork` |
| User-only skill | `disable-model-invocation: true` |
| Block a tool call | PreToolUse hook |
| Lint after edit | PostToolUse hook |
| CLAUDE.md size guide | Under 200 lines |
| Skill precedence | Personal > project |
| Subagent precedence | Project > personal |
| Hook context cost | Zero unless output |
| MCP status | `/mcp` |
| Skip CLAUDE.md in a subagent | `omitClaudeMd` |
| Second repo needs setup | Make a plugin |
