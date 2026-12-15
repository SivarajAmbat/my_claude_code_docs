# Configure permissions — Study Notes

> **Source:** [Configure permissions – Claude Code Docs](https://code.claude.com/docs/en/permissions)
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

### Permission system
Tiered by tool type (in Manual mode):
- **Read-only** (Read, Grep) — no prompt inside working/additional directories.
- **Bash** — prompts except a built-in read-only set; "don't ask again" saves permanently per repo + command.
- **File modification** — prompts (except Claude's own plan/memory files); approval lasts until session end only.
- **WebFetch** — prompts except preapproved doc domains; saved per repo + domain.
- **WebSearch** — prompts; saved per repo.

Saved approvals go to `.claude/settings.local.json` at the git repo root (main checkout for worktrees). Some prompts offer only a one-time approval when the saved rule couldn't fully describe what it would allow.

### Comments on prompts
On Yes/No, press **Tab** to attach a comment. Enter submits; Tab closes. On Yes the comment arrives after the result; on No it becomes the denial reason and Claude keeps going (No without comment stops the turn). Not available on WebFetch/browser prompts or "remember" options.

### Managing rules
`/permissions` shows all rules and their source file; changes apply from Claude's next tool call. Three rule kinds: **allow**, **ask**, **deny**. Evaluation order is **deny → ask → allow**, first match wins, and specificity doesn't matter — an allow can't carve an exception from a deny. A bare-name deny (e.g. `Bash`) removes the tool from Claude's context; a scoped deny (`Bash(rm *)`) blocks matching calls. `EndConversation` can't be removed this way. Rules are enforced by Claude Code, not by the model — CLAUDE.md doesn't change them.

### Permission modes
`default` (Manual), `acceptEdits` (auto-accept edits plus `mkdir`/`touch`/`mv`/`cp` in workspace), `plan` (explore and plan), `auto` (background classifier checks actions), `dontAsk` (auto-deny anything that would prompt), `bypassPermissions` (skip prompts — only in isolated containers/VMs). Disable bypass or auto via `disableBypassPermissionsMode` / `disableAutoMode` set to `"disable"`.

### Rule syntax
`Tool` or `Tool(specifier)`. `Bash` = `Bash(*)` = all commands. Use canonical tool names, not UI labels (e.g. `TaskStop`, not "Stop Task"). Deny/ask rules can match a top-level parameter (`Agent(model:opus)`, `Bash(run_in_background:true)`), one parameter per rule, `*` wildcard, literal pre-normalization value; primary content fields (`command`, `file_path`, `url`…) can't be matched that way. Check parameters with `claude -p ... --output-format stream-json --verbose`.

### Bash wildcards
`*` matches any text including spaces. Put it **after the subcommand** (`Bash(git log *)`), otherwise you approve too much (`Bash(git * main)` matches `git push origin main` and `git -c ...`). A trailing ` *` also matches the bare command; the space matters (`ls *` ≠ `ls*`, which also matches `lsof`). `:*` suffix is equivalent to trailing ` *`.

### Tool-name globs
Deny/ask can use `*` or `mcp__*`. Allow globs only after a literal `mcp__<server>__` prefix (e.g. `mcp__github__get_*`).

### Bash matching details
- **Compound commands** split on `&&`, `||`, `;`, `|`, `|&`, `&`, newlines; every part must be allowed; deny/ask match any part, even nested in subshells or loops. Approving a compound saves up to 5 per-subcommand rules.
- **Wrappers stripped:** `timeout`, `time`, `nice`, `nohup`, `stdbuf`, `command`, `builtin`, `noglob`, safe env assignments, bare `xargs`. *Not* stripped: `direnv exec`, `devbox run`, `mise exec`, `docker exec`.
- **Exec wrappers** (`watch`, `setsid`, `flock`…) and `find` with `-exec`/`-delete` can't be approved by prefix rules.
- **Not a security boundary:** `Bash(curl *)` doesn't stop `/usr/bin/curl` or `sh -c 'curl …'`. Use sandboxing or PreToolUse hooks for real enforcement.
- **Read-only commands** run without prompts in workspace, but still prompt for outside paths, risky globs, other docker daemons, `ps` that prints env, UNC paths, special shell vars, >10,000-char commands, `cd` + `git`.
- **Redirections** check the target against Edit/Read rules (`>` and `<`); `tee` targets too.
- URL-restricting Bash rules are fragile — prefer denying curl/wget and allowing `WebFetch(domain:…)`.

### PowerShell
Same shape as Bash; aliases canonicalized; case-insensitive; AST-based compound splitting.

### Read and Edit
Read deny rules best-effort cover Grep, Glob, @-mentions, pasted image paths, directory listings and IDE context; also block Write at that path. `.claudeignore` has no effect. `Write(...)`, `Grep(...)`, `Glob(...)` path rules don't match — use `Edit(...)` / `Read(...)`. Shell subprocesses can still bypass these.

### Path patterns (gitignore syntax)
`//path` absolute, `~/path` home, `/path` relative to the **settings source** (project root, or `~/.claude` for user settings!), `path`/`./path` relative to cwd. Windows paths normalize to `/c/...`. Bare names match any depth. `src/**` in allow = top-level only; in deny/ask = any depth. `!` negation carves out of earlier rules in the same source only.

### Symlinks and network paths
Allow needs both requested and resolved path to match; deny applies if either matches. Network paths (UNC, `/net/...`) always prompt — even allow rules, hooks and auto mode don't skip it (v2.1.292+). Map shares to drives/mounts and use `--add-dir`.

### WebFetch, MCP, Agent, Cd
- `WebFetch(domain:example.com)` exact host; `*.example.com` subdomains only. Bare `WebFetch` vs `WebFetch(domain:*)`: only the domain form also changes the sandbox allowlist.
- MCP: `mcp__server`, `mcp__server__*`, `mcp__server__tool`; special chars become `_`; plugin servers use `mcp__plugin_<plugin>_<server>__*`.
- `Agent(Explore)` etc. deny subagents. `Cd(...)` rules govern the user's `/cd`; any Cd allow rule switches to allowlist mode.

### Hooks, mods and precedence
PreToolUse hooks can deny, force a prompt, or allow — but deny/ask rules still apply after an "allow". An exit-code-2 hook blocks even when an allow rule matches. Plan-mode hook "allow" doesn't approve non-read-only calls. Mods' power depends on whether managed settings / Team-Enterprise login are present.

### Working directories
Extend via `--add-dir`, `/add-dir`, or `additionalDirectories`. `/cd` moves the session and loads the new directory's settings, hooks, MCP, skills. Added directories grant file access, not configuration (only `/add-dir` loads skills/commands/agents; settings file entries don't). `blockReads/WritesOutsideWorkingDirectories` refuse outside paths in every mode.

### Sandbox interplay, managed settings and trust
Permissions govern tools; sandboxing adds OS enforcement for shell. Deny at any level wins across scopes and CLI. Project allow rules and additional directories wait for **workspace trust**; deny/ask don't. `claude -p`/SDK never shows trust dialogs, so for untrusted repos use `--setting-sources user`, `--bare`, or `--settings '{"disableAllHooks": true}'`.

> ⚠️ **Source inconsistencies noted:** several sentences on the fetched page had missing words or link text (e.g. the wrapper list started at "stdbuf" with earlier wrappers missing; "To prevent bypassPermissionsauto mode from being used"). The wrapper list above includes `timeout` because the page's own example uses it; other entries (`time`, `nice`, `nohup`) are my inference — verify on the source. The page also says sandboxing "isn't a security boundary" while elsewhere recommending it for enforcement independent of command text — worth reading carefully.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Permission rule | Allow/ask/deny entry for a tool use | A sign saying "OK", "ask first" or "no" |
| 2 | Deny → ask → allow | Evaluation order; first match wins | "No" signs are read first |
| 3 | Bare-name deny | Removes the tool from Claude's context | Hiding the toy completely |
| 4 | Scoped deny | Blocks only matching calls | Toy allowed, but not for that game |
| 5 | `/permissions` | Dialog listing rules and sources | The rulebook viewer |
| 6 | Manual (default) mode | Prompts for most edits/commands/network | Always asking a grown-up |
| 7 | acceptEdits | Auto-accepts edits and basic file commands | Free to color, still ask to go outside |
| 8 | plan mode | Explore and plan before changing | Drawing the map before the trip |
| 9 | auto mode | Classifier reviews actions instead of you | A robot hall monitor |
| 10 | dontAsk | Auto-denies anything that would prompt | "If you'd have to ask, the answer is no" |
| 11 | bypassPermissions | Skips prompts; isolated envs only | No rules — only in a padded room |
| 12 | Specifier | Text in parentheses narrowing a rule | The fine print on the sign |
| 13 | Parameter rule | `Tool(param:value)` for deny/ask | Matching by the toy's color |
| 14 | Trailing wildcard | `Bash(npm run *)` covers a command family | "Any npm run game" |
| 15 | Subcommand placement | Put `*` after the subcommand | Say "git log anything", not "git anything" |
| 16 | Compound command split | Each `&&`/`|` part checked separately | Every step in a recipe needs approval |
| 17 | Wrapper stripping | Removes `timeout` etc. before matching | Peeling the wrapper off the candy |
| 18 | Not a security boundary | Rules match text, not the program | A sign is not a locked door |
| 19 | Read-only command set | Built-in safe commands that don't prompt | Looking is fine, touching needs asking |
| 20 | Redirection check | `>`/`<` targets checked against Edit/Read rules | Where the output lands matters |
| 21 | gitignore path syntax | Pattern style for Read/Edit paths | Same patterns as git's "ignore" list |
| 22 | `//` vs `/` | Absolute vs settings-source-relative | Starting from the planet vs from your house |
| 23 | `!` negation | Carves exceptions out of earlier deny rules | "Except this one" |
| 24 | Symlink rule | Allow needs both paths; deny needs either | A shortcut can't sneak past a "no" |
| 25 | Network path prompt | UNC/`/net` reads always prompt | Calling another house always needs asking |
| 26 | WebFetch domain rule | `WebFetch(domain:host)` hostname match | Which websites Claude may visit |
| 27 | MCP rule names | `mcp__server__tool` | Naming the borrowed toy exactly |
| 28 | PreToolUse hook | Script that judges a call before prompt | A guard who checks at the door |
| 29 | Working directories | Folders Claude can access | The rooms Claude may enter |
| 30 | Workspace trust | Approval before project allow rules apply | Checking a stranger's rules before following them |
| 31 | Sandboxing | OS-level shell isolation | A real fence, not just a sign |

## Frameworks and mental models

**1. Decision flow for a tool call**
```
deny rule match? ── yes ─► BLOCK
   │ no
ask rule match? ─── yes ─► PROMPT
   │ no
allow rule / read-only / mode allows? ─ yes ─► RUN
   │ no
mode decides (prompt / classifier / auto-deny)
```

**2. Modes at a glance**

| Mode | Edits | Shell | Unknown → |
|---|---|---|---|
| default | ask | ask | prompt |
| acceptEdits | auto | basic fs auto | prompt |
| plan | no | explore | prompt |
| auto | auto | classifier | classifier |
| dontAsk | per rules | per rules | deny |
| bypassPermissions | auto | auto | run |

**3. Writing a safe Bash rule**
```
✓ Bash(git log *)       program + subcommand + *
✗ Bash(git * main)      * before subcommand → too broad
✓ Bash(ls *)            space before * (no lsof)
✓ Bash(devbox run npm test)  runner + inner command
```

**4. Path anchor cheat sheet**

| Prefix | Anchors at |
|---|---|
| `//` | Filesystem root |
| `~/` | Home |
| `/` | Settings source (project root / `~/.claude`) |
| none / `./` | Current directory |

**5. Signs vs fences**

| Layer | Enforces | Bypassable by `sh -c`? |
|---|---|---|
| Permission rules | Tool calls Claude writes | Yes (Bash text) |
| PreToolUse hook | Your own logic | Depends on hook |
| Sandbox | OS filesystem/network | No (for shell children) |

**6. Trust gate**

| Content | Before trust |
|---|---|
| deny/ask rules | Apply |
| allow rules, additionalDirectories | Held |
| hooks, env, helpers | Used (careful with `-p`!) |
| `.mcp.json` servers | Asked (interactive) / connected (`-p`) |

## Short quotes
1. "Rules are evaluated in order: deny, then ask, then allow." — *Manage permissions*
2. "Permission rules are enforced by Claude Code, not by the model." — *Manage permissions*
3. "Put the * after the subcommand." — *Wildcard patterns*
4. "Bash permission patterns that try to constrain command arguments are fragile." — *Read-only commands*
5. "PreToolUse hook decisions don't bypass permission rules." — *Precedence among rules, hooks, and mods*

## Q&A
1. **Which approvals save permanently?** Bash commands, WebFetch domains and WebSearch (per repo); file edits last only the session.
2. **Where are saved approvals stored?** `.claude/settings.local.json` at the git repo root.
3. **How do you attach a comment to an approval?** Highlight Yes/No and press Tab.
4. **If `Bash(aws *)` is denied and `Bash(aws s3 ls)` allowed, what happens?** Denied — deny is checked first, specificity doesn't matter.
5. **Bare `Bash` deny vs `Bash(rm *)` deny?** Bare removes the tool entirely; scoped blocks matching calls.
6. **What does `dontAsk` do?** Auto-denies anything that would otherwise prompt.
7. **When should `bypassPermissions` be used?** Only in isolated containers or VMs.
8. **Why is `Bash(git * main)` risky?** It matches any git subcommand and options, like `git push` or `git -c`.
9. **Does `Bash(ls *)` match `lsof`?** No; `Bash(ls*)` does.
10. **How is `npm test && rm -rf x` judged?** Each part separately; all must be allowed, any part can trigger deny/ask.
11. **Does `Bash(curl *)` deny stop all curl use?** No — absolute paths or `sh -c` bypass it; use sandbox or hooks.
12. **Why doesn't `Grep(docs/**)` deny work?** Grep/Glob paths are checked against Read rules; use `Read(docs/**)`.
13. **What does `/secrets/**` in user settings refer to?** `~/.claude/secrets/**`, not your project.
14. **How do allow and deny treat symlinks?** Allow requires both paths match; deny triggers on either.
15. **Can a hook "allow" override an ask rule?** No — deny and ask still apply.
16. **Do `additionalDirectories` in settings load skills?** No; only `/add-dir` / `--add-dir` loads some configuration.
17. **Why be careful with `claude -p` in unknown repos?** It never shows trust dialogs, and hooks/env still run; use `--setting-sources user` or `--bare`.
18. **Bare `WebFetch` allow vs `WebFetch(domain:*)`?** Only the domain form also opens the sandbox network allowlist.

## Flashcards

| Front | Back |
|---|---|
| Rule evaluation order | deny → ask → allow |
| View/edit rules | `/permissions` |
| Rule format | `Tool` or `Tool(specifier)` |
| All Bash commands | `Bash` or `Bash(*)` |
| Trailing-wildcard alt syntax | `:*` (e.g. `Bash(ls:*)`) |
| Every MCP tool (deny) | `mcp__*` |
| All tools of one server | `mcp__server__*` |
| Deny a subagent | `Agent(Explore)` |
| Domain fetch rule | `WebFetch(domain:example.com)` |
| Subdomains only | `WebFetch(domain:*.example.com)` |
| Absolute path in rule | `//path` |
| Home path in rule | `~/path` |
| Max rules saved per compound approval | 5 |
| Commands always prompting length | > 10,000 characters |
| Mode with classifier | `auto` |
| Mode that auto-denies | `dontAsk` |
| Disable bypass | `disableBypassPermissionsMode: "disable"` |
| Extend access at startup | `--add-dir <path>` |
| Move the session | `/cd <path>` |
| Block outside writes | `permissions.blockWritesOutsideWorkingDirectories` |
| `.claudeignore` effect | None — use Read deny rules |
| Hook exit code that blocks | 2 |
| Rules waiting on trust | allow + additionalDirectories |
| Network path example | `\\server\share\file` |
| Real OS enforcement for shell | Sandboxing |
