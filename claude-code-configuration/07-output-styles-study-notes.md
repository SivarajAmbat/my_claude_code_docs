# Output Styles — Study Notes

> **Source:** [Output styles – Claude Code Docs](https://code.claude.com/docs/en/output-styles)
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

### What an output style is
An output style is a set of instructions that applies for a whole session. It sets Claude's role, tone and response format, so you don't have to repeat "be brief" or "explain your reasoning" in every prompt. Claude Code has four built-in styles on top of Default, and you can write your own. A custom style can even turn Claude into something other than a coding assistant, such as a writing helper or data analyst. A style is guidance Claude follows. It is **not** a guarantee. For things that must always happen, use hooks. For project knowledge, use CLAUDE.md.

### Built-in styles
- **Default** — no style selected. Claude uses the standard software-engineering system prompt.
- **Proactive** — starts work right away and makes reasonable assumptions about routine decisions. It only enters plan mode if you ask. It still checks in before destructive actions or changes to shared or production systems. It does **not** change your permission mode, so permission prompts work as before.
- **Concise** — puts the result first and drops preamble, narration and recaps. Simple answers take 1–3 sentences. It still writes in full when you ask for detail, and for anything safety-related (errors, failing tests, security warnings, destructive-action confirmations).
- **Explanatory** — works like Default but adds short "★ Insight" blocks (2–3 points) about the choices behind the code.
- **Learning** — adds Insight blocks and hands you small pieces with real design decisions to write. It marks them with `TODO(human)`, sends a "Learn by Doing" request (context, task, guidance), then waits for you.

### Changing your style
- `/output-style <style>` switches styles (case-insensitive). With no argument it lists the styles. It also works in non-interactive mode, the Agent SDK and Remote Control (built-in styles only there). Needs v2.1.269+.
- `/config` → Output style gives a terminal menu.
- VS Code: `/` menu → Output styles (v2.1.257+).
- Desktop app: set `outputStyle` in a settings file.
- The menus and the command save to `.claude/settings.local.json`. To set a default for all projects, put `outputStyle` in `~/.claude/settings.json`. Project settings override it.
- In the `outputStyle` field the name is **case-sensitive**.
- A new style applies from your next message. Before v2.1.251 you needed `/clear` or a new session.

### Creating a custom style
A Markdown file with YAML frontmatter, then your instructions. Locations:
- User: `~/.claude/output-styles`
- Project: `.claude/output-styles` (nested ones between the working directory and the repo root count too; the one closest to the working directory wins on a name clash)
- Managed policy: `output-styles` inside the managed settings directory
- Plugins can also ship an `output-styles/` directory.

The terminal reads style files at startup, so restart after creating or editing one. In VS Code you can also generate the file (v2.1.261+).

### Frontmatter fields (all optional, lowercase-hyphenated)
- `name` — label in the picker (defaults to the file name)
- `description` — text shown in the picker
- `keep-coding-instructions` — `true` keeps the built-in software-engineering section (default false)
- `force-for-plugin` — plugin styles only; auto-applies when the plugin is enabled and overrides the user's choice. If several plugins set it, the first one loaded wins.

A misspelled field is silently ignored. Broken YAML still loads the style under its file name with no fields set. Use `claude --debug` to see the parse error.

### Style vs other features
Use a style for session-wide voice or role, CLAUDE.md for project knowledge, a skill for one kind of task, a hook for guaranteed actions, a subagent for focused helpers with their own context, and `--append-system-prompt` for a one-off addition at launch. They combine.

### How it works under the hood
The style's instructions go with every request. In the **full** system prompt, custom styles drop the built-in engineering section unless `keep-coding-instructions: true`. The **shorter** system prompt never has that section, so the flag does nothing there. Set `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` to force the full prompt. Styles apply to the main conversation and to forked subagents, which inherit the parent's prompt. Other subagents are not affected. Cost: a style adds input tokens, but caching softens this. Explanatory and Learning make output longer, and Concise makes it shorter.

> ⚠️ **Source inconsistency flags:** The fetched page has gaps, such as a missing style name in "Claude Code starts in the ___ style" and a broken sentence about Default. The managed-policy path also appears as `.claude/output-styles` inside the managed directory. Check the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Output style | Session-wide instructions that shape role, tone and format | A costume Claude wears all day |
| 2 | Default style | No style; the standard engineering system prompt | Claude in normal clothes |
| 3 | Proactive | Acts immediately, assumes on routine choices | A helper who just gets going |
| 4 | Concise | Result first, no filler, 1–3 sentence simple answers | Short answers, please |
| 5 | Explanatory | Adds ★ Insight blocks explaining choices | A teacher who says why |
| 6 | Learning | Insights plus `TODO(human)` gaps for you to code | Homework with hints |
| 7 | Insight block | 2–3 point explanation near the code | A sticky note of tips |
| 8 | `TODO(human)` | Marker where you write the code | "Your turn" sign |
| 9 | Learn by Doing | Request with Context / Your Task / Guidance | Instructions on the worksheet |
| 10 | `/output-style` | Command to list or switch styles | The costume switch |
| 11 | `/config` Output style | Menu picker for styles | A wardrobe menu |
| 12 | `outputStyle` | Settings key holding the style name (case-sensitive) | The name tag on the costume |
| 13 | `.claude/settings.local.json` | Where pickers save your choice | Your private drawer |
| 14 | `~/.claude/settings.json` | User-wide default location | Your default outfit everywhere |
| 15 | Custom style file | Markdown with frontmatter plus instructions | Your homemade costume pattern |
| 16 | `~/.claude/output-styles` | User-level style folder | Your own closet |
| 17 | `.claude/output-styles` | Project-level style folder | The team closet |
| 18 | Nearest-wins rule | Closest nested directory wins on name clash | The closest closet is the one you use |
| 19 | `keep-coding-instructions` | Keeps the built-in engineering section | Keep your coding skills on under the costume |
| 20 | `force-for-plugin` | Plugin style applied automatically | The plugin dresses Claude for you |
| 21 | Silent field typo | Unknown fields are ignored without error | Misspelled notes get ignored |
| 22 | `claude --debug` | Shows YAML parse errors | A magnifying glass |
| 23 | Restart requirement | The terminal reads styles at startup | Reload to see new costumes |
| 24 | Full vs shorter system prompt | Only the full one has the engineering section | Long or short rulebook |
| 25 | `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` | Forces the full prompt | Use the long rulebook |
| 26 | Forked subagent | Inherits parent prompt and style | A twin who dresses the same |
| 27 | Hook vs style | Hooks are enforced; styles are requests | Rule vs polite ask |
| 28 | `--append-system-prompt` | Adds to the system prompt at launch | An extra note stapled on |
| 29 | Token impact | Style adds input; Explanatory/Learning add output | Longer stories cost more |
| 30 | Permission mode independence | Proactive doesn't skip permission prompts | Still asks before using scissors |

## Frameworks and mental models

**1. Style picker**

| You want | Style |
|---|---|
| Fewer questions, faster start | Proactive |
| Shorter replies | Concise |
| The reasons behind changes | Explanatory |
| Hands-on practice | Learning |
| Plain engineering | Default |

**2. Feature chooser (paraphrased)**
```
Every response, whole session? ──> Output style
Project facts/conventions?     ──> CLAUDE.md
One task type on demand?       ──> Skill
Must ALWAYS happen?            ──> Hook
Separate focused helper?       ──> Subagent
One-off launch tweak?          ──> --append-system-prompt
```

**3. Where to set it**

| Scope | Location |
|---|---|
| This project, just me | `.claude/settings.local.json` |
| All my projects | `~/.claude/settings.json` |
| Overridden by | Project settings files |

**4. Custom style lifecycle**
```
Create .md in output-styles/ → frontmatter + instructions
   → restart Claude Code → /output-style <name> → applies next message
```

**5. keep-coding-instructions truth table**

| Prompt type | Flag true | Flag false/absent |
|---|---|---|
| Full system prompt | Engineering section kept | Section dropped |
| Shorter system prompt | No effect (section absent) | No effect |

**6. Cost lens**
```
Input tokens  ↑ any style (cached after first request)
Output tokens ↑ Explanatory, Learning   ↓ Concise
```

## Short quotes
1. "It doesn't guarantee that something always happens or never happens." — *intro*
2. "Claude then stops and waits." — *Learning*
3. "A misspelled field is ignored without an error." — *Frontmatter reference*
4. "It's an instruction Claude follows, so nothing enforces it." — *Choose between an output style and other features*
5. "Claude Code sends the active style's instructions with every request." — *How output styles work*

## Q&A
1. **What does an output style control?** Claude's role, tone and response format for every reply in a session.
2. **How many built-in styles are there besides Default?** Four: Proactive, Concise, Explanatory and Learning.
3. **Does Proactive skip permission prompts?** No. Your permission mode still decides that.
4. **When does Concise still write long answers?** When you ask for detail, and for safety-related output such as errors, failing tests, security warnings and destructive confirmations.
5. **What does Learning add on top of Explanatory?** It leaves `TODO(human)` spots for you to write design-heavy code, then waits for you.
6. **Where do the pickers save your choice?** In `.claude/settings.local.json`.
7. **Is the style name case-sensitive?** Yes in the `outputStyle` field. No in the `/output-style` command.
8. **How do you set a default across all projects?** Put `outputStyle` in `~/.claude/settings.json`. Project settings can override it.
9. **When does a switched style take effect?** From your next message (v2.1.251+).
10. **Name the custom style locations.** `~/.claude/output-styles`, `.claude/output-styles` and the managed settings directory. Plugins can ship styles too.
11. **Why restart after editing a style?** The terminal only reads style files at startup.
12. **What does `keep-coding-instructions` do?** It keeps the built-in engineering guidance alongside your style, but only on the full system prompt.
13. **What happens if your YAML is invalid?** The style loads under its file name with no fields set. `claude --debug` shows the parse error.
14. **What does `force-for-plugin` do?** It auto-applies a plugin's style and overrides the user's setting. The first plugin loaded wins.
15. **Do styles affect subagents?** Only forked subagents, which inherit the parent's prompt. Other subagents are not affected.
16. **When should you use a hook instead?** When something must happen every time, such as formatting after edits or blocking a command.

## Flashcards

| Front | Back |
|---|---|
| Output style scope | Whole session, every response |
| Default style | No style instructions added |
| Proactive | Starts immediately, assumes on routine choices |
| Concise | Result first, no recap |
| Explanatory marker | ★ Insight block |
| Learning marker | `TODO(human)` |
| Switch command | `/output-style <style>` |
| Menu path | `/config` → Output style |
| Settings key | `outputStyle` |
| Picker save file | `.claude/settings.local.json` |
| User style folder | `~/.claude/output-styles` |
| Project style folder | `.claude/output-styles` |
| Nested name clash | Closest to working directory wins |
| Keep engineering rules | `keep-coding-instructions: true` |
| Plugin auto-apply | `force-for-plugin: true` |
| Debug bad YAML | `claude --debug` |
| Force full prompt | `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` |
| Guaranteed behavior | Use a hook |
| Project knowledge | Use CLAUDE.md |
| Style takes effect | Next message |
| Styles inherited by | Forked subagents |
| Longer output styles | Explanatory, Learning |
