# Troubleshooting (Performance, Stability, Search) — Study Notes

> **Source:** [Troubleshooting – Claude Code Docs](https://code.claude.com/docs/en/troubleshooting)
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

### Scope and routing
This page handles problems once Claude Code is already running: CPU/memory, hangs, compaction loops, terminal display quirks and search. It routes other symptoms elsewhere: install, PATH, TLS, update downloads, release verification, auto-update footer and login/OAuth/cloud credentials → *Troubleshoot installation and login*; settings, hooks, MCP not loading → *Debug your configuration*; unexpected auto mode → *Which mode a session starts in*; tool calls denied in `claude -p`/SDK after an update without a permission mode → its own section; API 5xx/529/429, model not found, disk-full command errors, VS Code/SDK "exited with code 1" → *Error reference*; VS Code and JetBrains detection → their integration pages. Unsure? Run `/doctor` in-session (proposes fixes after you confirm), `claude doctor` from the shell if it won't start, `/mcp` for MCP status.

### High CPU or memory
Steps: `/compact` often (a "Not enough messages to compact." reply means too few turns, possible even when one huge paste filled context); restart between big tasks; add build dirs to `.gitignore`; restart with `claude --safe-mode` to test whether a plugin, MCP server or hook is to blame. Heap over 2.5 GB triggers a critical warning — restart and `claude --continue` (or `/compact` in most modes). If memory stays high, `/heapdump` writes `<session-id>.heapsnapshot` and `<session-id>-diagnostics.json` to `~/Desktop` (home dir on Linux without Desktop) and prints a summary with JS-heap vs native split and leak indicators. **Never share the heapsnapshot** — it holds the conversation and credentials. Attach only the diagnostics JSON to issues, or open the snapshot in Chrome DevTools (Memory → Load, sort by retained size). Native memory isn't in the snapshot; report leak indicators instead.

### Large tables cut off
Tables over 200 rows show the first 200 plus a "more rows" line. Only display is capped; copying gets everything. Ask Claude to write huge tables to a file. (Pre-v2.1.208 rendered all rows and could stall on resume.)

### Autocompact thrashing
The error means compaction worked but a file/tool output refilled the window repeatedly, so Claude Code stops looping. Recover by: reading the file in chunks; `/compact` with a focus (e.g. keep only plan and diff); pushing the work to a subagent; `/autocompact` and, if it shows 400k, `/autocompact 1M`; `/clear` if history isn't needed. If it recurs after `/clear`, compare the Messages row in the context view: Messages largest → oversized outputs again; others larger → trim what loads at startup.

### Hangs
Ctrl+C to cancel; if dead, close the terminal; `claude --resume` in the same folder to continue.

### Terminal display quirks
- **Garbled glyphs in VS Code/Cursor/Devin Desktop terminal:** GPU renderer; `/terminal-setup` turns `terminal.integrated.gpuAcceleration` off.
- **Stray `>0q` / `>4m`:** VTE terminals older than 0.53; update Claude Code to v2.1.301+, check `echo $VTE_VERSION` (below 5300 = too old) and upgrade the terminal.
- **Slow wheel scroll in fullscreen rendering:** `/scroll-speed` or `CLAUDE_CODE_SCROLL_SPEED` (not effective in JetBrains terminal); PgUp/PgDn for half-screens; `/tui default` for the classic renderer.

### Clipboard
- **Inside the sandbox:** `pbcopy`, `xclip`, `wl-copy` may fail from sandboxed Bash. Have Claude print the content, then use `/copy` (runs in the Claude Code process, can copy one code block, also writes a file and prints its path). Adding these to `excludedCommands` alone doesn't unsandbox the call.
- **Over SSH:** Claude Code sends OSC 52 sequences (outside tmux); terminals may ignore them (iTerm2 needs a setting; Terminal.app unsupported), and the "sent via OSC 52" notice isn't proof of delivery. Alternatives: hold the native-selection key (Fn in Terminal.app, Option in iTerm2) while dragging, or set `CLAUDE_CODE_DISABLE_MOUSE=1` remotely.

### Search and discovery
If Search or `@file` can't find files, the bundled ripgrep may not run. Install system ripgrep (`brew install ripgrep`, `sudo apt install ripgrep`, `apk add ripgrep`, `pacman -S ripgrep`, `winget install BurntSushi.ripgrep.MSVC`) and set `USE_BUILTIN_RIPGREP=0` (shell or `env` block in settings). Confirm in `claude doctor`: the Search line should show your ripgrep path instead of `OK (bundled)`.

### Slow/incomplete search on WSL
Cross-filesystem reads are slow, so results can be thin while `claude doctor` still says OK. Narrow searches by directory/file type, move the project to `/home/` instead of `/mnt/c/`, or run natively on Windows.

### More help
`/doctor`, `/mcp`, `/feedback`, GitHub issues, or ask Claude about itself. Account/billing → Anthropic support via Get help.

> ⚠️ **Source inconsistencies:** some fetched sentences drop words or links (e.g. "Outside , running /compact frees memory too"; "Claude Code ; type it in full" about `/heapdump`; the sandbox clipboard paragraph starts mid-sentence; the ripgrep install list only labels macOS). The notes interpret these conservatively — check the live page for exact conditions.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/doctor` | In-session checkup that proposes fixes | A nurse visit inside the game |
| 2 | `claude doctor` | Shell-level diagnostics when it won't start | A nurse visit from outside |
| 3 | `/mcp` | Shows MCP server status | Checking which helpers are awake |
| 4 | `/compact` | Summarize the conversation to shrink context | Squishing notes into a summary |
| 5 | Not enough messages | Too few turns to summarize | Nothing to squish yet |
| 6 | `--safe-mode` | Start without plugins/MCP/hooks to isolate causes | Playing with no extra toys to find the noisy one |
| 7 | 2.5 GB warning | Critical heap memory alert | The "too full" light |
| 8 | `claude --continue` | Resume last conversation in a fresh process | Picking up where you left off, rested |
| 9 | `/heapdump` | Writes heap snapshot + diagnostics JSON | Taking an X-ray of memory |
| 10 | `.heapsnapshot` | Full JS heap incl. secrets | X-ray showing everything — keep private |
| 11 | `-diagnostics.json` | Shareable memory stats, no content | The doctor's summary note |
| 12 | JS heap vs native | Where memory lives; snapshot shows only heap | Toy box vs things outside the box |
| 13 | Leak indicators | Growth rate, open handles | Signs the bucket has a hole |
| 14 | Table row cap | Display shows 200 rows max | Only the first pages shown |
| 15 | Autocompact thrashing | Context refills right after compaction repeatedly | Cleaning the room while someone dumps toys back |
| 16 | Focused `/compact` | Compact with instructions on what to keep | "Keep only the plan" |
| 17 | Subagent offload | Run big work in a separate context | A helper with their own desk |
| 18 | `/autocompact 1M` | Raise auto-compact window to 1M tokens | A bigger desk |
| 19 | `/clear` | Discard the conversation | Fresh sheet of paper |
| 20 | Messages row | Context breakdown showing conversation size | How much space your chat takes |
| 21 | `claude --resume` | Pick a past session back up | Opening a saved game |
| 22 | GPU acceleration | Editor terminal renderer that may garble text | A fancy painter who smudges |
| 23 | `/terminal-setup` | Writes terminal settings incl. GPU off | Fixing the painter's brushes |
| 24 | VTE < 0.53 | Old terminal library printing stray codes | Old radio that crackles |
| 25 | `/scroll-speed` | Lines per wheel notch | How far one scroll goes |
| 26 | `/tui default` | Switch to classic renderer | The old-style screen |
| 27 | Sandbox clipboard limit | Sandboxed Bash can't reach clipboard | Locked room, can't reach the shelf |
| 28 | `/copy` | Copies from the Claude Code process, plus file fallback | A helper outside the room passes it to you |
| 29 | OSC 52 | Escape sequence asking terminal to set clipboard | A note asking the terminal to copy |
| 30 | `CLAUDE_CODE_DISABLE_MOUSE` | Let terminal handle selection | Giving the mouse back to the terminal |
| 31 | Bundled ripgrep | Built-in search binary | Claude's own magnifying glass |
| 32 | `USE_BUILTIN_RIPGREP=0` | Use system ripgrep instead | Use your own magnifying glass |
| 33 | WSL cross-filesystem penalty | Slow reads on `/mnt/c/` | Reading books across the street |

## Frameworks and mental models

**1. Which page?**

| Symptom | Page |
|---|---|
| Install, PATH, TLS, login | Troubleshoot installation and login |
| Settings/hooks/MCP not loading | Debug your configuration |
| API errors, model not found, disk full | Error reference |
| IDE not detected | VS Code / JetBrains integration |
| CPU, memory, hangs, search | This page |

**2. Memory triage ladder**
```
/compact → restart between tasks → .gitignore build dirs → --safe-mode
→ >2.5GB? restart + --continue → still high? /heapdump → share diagnostics.json only
```

**3. Heapdump outputs**

| File | Contains | Share? |
|---|---|---|
| `.heapsnapshot` | Everything incl. conversation, credentials | ❌ Never publicly |
| `-diagnostics.json` | Stats only | ✅ Attach to issue |

**4. Thrashing recovery**

| Step | Action |
|---|---|
| 1 | Read files in chunks |
| 2 | `/compact <focus>` |
| 3 | Subagent |
| 4 | `/autocompact 1M` |
| 5 | `/clear` |
| Recurs? | Messages row largest → repeat 1–3; else trim startup loads |

**5. Clipboard decision**
```
Sandboxed?  → ask Claude to print → /copy
Over SSH?   → OSC 52 (terminal-dependent) → else native-select key or CLAUDE_CODE_DISABLE_MOUSE=1
```

**6. Search fix flow**
```
Search/@file empty → install system ripgrep → USE_BUILTIN_RIPGREP=0 → claude doctor shows path
On WSL and thin results → narrow query / move to /home / native Windows
```

## Short quotes
1. "If claude won't start at all, run claude doctor from your shell instead." — *Intro*
2. "Don't attach it to a public issue or share it." — *High CPU or memory usage*
3. "Only the display is capped: the full table stays in the conversation" — *Large tables are cut off*
4. "Claude Code stops retrying to avoid wasting API calls on a loop that isn't making progress." — *Auto-compaction stops with a thrashing error*
5. "claude doctor shows Search as OK in this case." — *Slow or incomplete search results on WSL*

## Q&A
1. **What does this page cover?** Performance, stability and search after Claude Code is running.
2. **What's the first tool to try if unsure?** `/doctor` in-session, or `claude doctor` if it won't start.
3. **How do you test whether an extension causes high usage?** Restart with `claude --safe-mode`.
4. **What happens above 2.5 GB heap?** A critical warning; restart and resume with `claude --continue`.
5. **What does `/heapdump` produce?** A heap snapshot and a diagnostics JSON, plus an in-chat summary.
6. **Which heapdump file is safe to share?** Only the `-diagnostics.json`.
7. **How do you analyze the snapshot yourself?** Chrome DevTools → Memory → Load, sort by retained size.
8. **Why might a table look incomplete?** Display caps at 200 rows; the data is intact.
9. **What causes autocompact thrashing?** Large file/tool output refilling context right after compaction.
10. **How can you enlarge the auto-compact window?** `/autocompact 1M`.
11. **How do you recover from a hang?** Ctrl+C, else close the terminal, then `claude --resume`.
12. **Fix for garbled text in VS Code's terminal?** `/terminal-setup` to disable GPU acceleration.
13. **What causes stray `>0q`?** VTE older than 0.53; update Claude Code to v2.1.301+ or the terminal.
14. **Why does `pbcopy` fail in the sandbox, and the fix?** Sandboxed Bash can't reach the clipboard; use `/copy`.
15. **How does copy work over SSH?** Via OSC 52, if your terminal honors it.
16. **How do you switch to system ripgrep?** Install it and set `USE_BUILTIN_RIPGREP=0`.
17. **Why is search thin on WSL?** Slow reads on the Windows filesystem; move the project to `/home/`.
18. **Where do account/billing issues go?** Anthropic support via Get help.

## Flashcards

| Front | Back |
|---|---|
| In-session checkup | `/doctor` |
| Shell checkup | `claude doctor` |
| MCP status | `/mcp` |
| Isolate plugins/hooks | `claude --safe-mode` |
| Critical memory threshold | 2.5 GB heap |
| Resume in fresh process | `claude --continue` |
| Memory dump command | `/heapdump` |
| Never share | `.heapsnapshot` |
| Safe to share | `-diagnostics.json` |
| Table display cap | 200 rows |
| Raise compaction window | `/autocompact 1M` |
| Discard conversation | `/clear` |
| Pick up a session | `claude --resume` |
| Disable GPU in editor terminal | `/terminal-setup` |
| Min VTE version | 0.53 (VTE_VERSION 5300) |
| Scroll speed env var | `CLAUDE_CODE_SCROLL_SPEED` |
| Classic renderer | `/tui default` |
| Sandbox-safe copy | `/copy` |
| SSH clipboard mechanism | OSC 52 |
| Let terminal handle selection | `CLAUDE_CODE_DISABLE_MOUSE=1` |
| Use system ripgrep | `USE_BUILTIN_RIPGREP=0` |
| Windows ripgrep install | `winget install BurntSushi.ripgrep.MSVC` |
| WSL project location | `/home/`, not `/mnt/c/` |
| Report a problem | `/feedback` |
