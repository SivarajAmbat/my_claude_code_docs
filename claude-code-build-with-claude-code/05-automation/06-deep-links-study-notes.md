# Launch Sessions from Links (Deep Links) — Study Notes

> **Source:** [Launch sessions from links – Claude Code Docs](https://code.claude.com/docs/en/deep-links)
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

### What a deep link is
A deep link is a URL using the custom `claude-cli://` scheme. Clicking it opens a new terminal window running Claude Code, optionally in a chosen folder and with a prompt already typed in. The prompt is **never sent automatically**; you review it and press Enter. Good homes for these links: incident runbooks, monitoring alerts/dashboards and CI failure notifications.

### How it works
The scheme works like `mailto:`. The app showing the link hands the URL to the OS, the OS recognizes `claude-cli://` and launches Claude Code locally, a terminal opens in the target folder with the prompt filled in, and you edit/send. The link can live anywhere, but the session always runs on the machine where you clicked. The hosting platform must allow custom URL schemes.

### What the launched session shows
A warning line under the input says the prompt came from an external link and stays until you send or clear it. For prompts longer than 1,000 characters the warning adds the character count and urges you to scroll and read everything. Normal permission rules, `CLAUDE.md` and folder trust prompts still apply.

### Building a link
Base form: `claude-cli://open` (opens in home directory, empty prompt). Query parameters:
- `q` — prompt text, URL-encoded; `%0A` for newlines; max 5,000 characters.
- `cwd` — absolute working directory. Rejected: network/UNC paths, `..` segments, invisible or bidirectional control characters.
- `repo` — GitHub `owner/name` slug, resolved to a local clone Claude Code has seen; falls back to home directory if none.
If both `cwd` and `repo` are given, `cwd` wins (even if that path doesn't exist).

### cwd vs repo
Use `cwd` when everybody has the project at the same absolute path (standard devcontainer/VM image). Use `repo` when links are shared and clone locations differ. `repo` picks the clone or worktree where you most recently ran `claude` (each run records the path against the slug; clones and worktrees tracked separately). It does not switch branches. The welcome header shows which path was chosen.

### Examples
- **Runbook:** add a Markdown link with an encoded prompt as a triage step. Encode with `encodeURIComponent` or any URL encoder. Clickers need the handler registered and must have run `claude` in their clone. GitHub-rendered Markdown strips this scheme.
- **Shell:** macOS `open "<url>"`; Linux `xdg-open "<url>"`; PowerShell `Start-Process "<url>"`; cmd.exe `start "" "<url>"` (empty title argument needed).

### Registration and platforms
The handler registers on macOS, Linux and Windows when you **send something** in an interactive session (even `/help`; just starting doesn't count) or start agent view (e.g. `claude agents`) in a trusted folder. Writes are user-level only:
- macOS: `~/Applications/Claude Code URL Handler.app`
- Linux: `claude-code-url-handler.desktop` under `$XDG_DATA_HOME/applications` (default `~/.local/share/applications`)
- Windows: `HKEY_CURRENT_USER\Software\Classes\claude-cli`

Terminal choice: macOS reuses the terminal from your last interactive session (iTerm2, Ghostty, kitty, Alacritty, WezTerm, Terminal.app); Linux uses `$TERMINAL`, then `x-terminal-emulator`, then common emulators; Windows prefers Windows Terminal, then PowerShell, then cmd.exe. Opt out with the `disableDeepLinkRegistration` setting in `settings.json`; enforce org-wide via managed settings. It affects `claude-cli://` only.

> ⚠️ **Source inconsistency:** the fetched text of the opt-out sentence is garbled (it reads roughly "set "disable"settings.json"). The setting key named later on the page is `disableDeepLinkRegistration`; check the live page for the exact value to set.

### Related handlers
- VS Code extension: `vscode://anthropic.claude-code/open` opens an editor tab instead of a terminal.
- Claude Desktop uses its own `claude://` links (including SSH sessions).
- The mobile app has its own new-session link (see linked page).

### Troubleshooting
- **Nothing happens:** handler not registered — run an interactive session, send a prompt, exit, retry. Headless Linux may have nothing for `xdg-open` to dispatch to.
- **`xdg-open` missing:** install `xdg-utils` (e.g. `sudo apt install xdg-utils`); common in containers, minimal servers, WSL.
- **Shows as plain text:** renderer allows only http/https (GitHub READMEs, issues, PRs, wikis). Put the URL in a code block for copy-paste.
- **Opens in home dir:** `repo` only knows clones you've run `claude` in; do that once, or switch to `cwd`.
- **Wrong terminal:** macOS — run `claude` once in your preferred terminal; Linux — set `$TERMINAL`; Windows — order is fixed, install Windows Terminal.

### Learn more
Store long runbook prompts as a skill so `q` only names it; use non-interactive mode for scripted runs without a terminal.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Deep link | A `claude-cli://` URL that opens Claude Code in a new terminal | A magic link that opens Claude's door |
| 2 | Custom URL scheme | A URL prefix the OS maps to an app, like `mailto:` | A secret word that tells the computer which toy to grab |
| 3 | `claude-cli://open` | The base form of every deep link | The front door address |
| 4 | Pre-filled prompt | Prompt text placed in the input but not sent | A note written for you; you decide to hand it over |
| 5 | `q` parameter | URL-encoded prompt text, max 5,000 chars | What you want to say, packed for travel |
| 6 | `%0A` | Encoded line break in `q` | The "new line" button in code form |
| 7 | `cwd` parameter | Absolute path for the working directory | "Start in this exact room" |
| 8 | `repo` parameter | `owner/name` slug resolved to a known local clone | "Start in my copy of that project, wherever it is" |
| 9 | cwd precedence | If both given, `cwd` wins and `repo` is ignored | The exact address beats the nickname |
| 10 | Rejected paths | UNC/network, `..`, invisible/bidi characters | Tricky addresses get turned away |
| 11 | Clone tracking | Each `claude` run records repo path against its slug | Claude remembers where you keep each toy box |
| 12 | Most recent clone | `repo` opens the clone/worktree you last used | It goes to the box you played with last |
| 13 | No branch switch | Links don't change the checked-out branch | It opens the box as you left it |
| 14 | External-link warning | Banner saying the prompt came from a link | A sticker: "someone else wrote this" |
| 15 | 1,000-char warning | Long prompts show count and a review reminder | "This note is long — read all of it!" |
| 16 | Handler registration | OS learns the scheme when you send a prompt interactively | Teaching the computer the secret word |
| 17 | Agent view registration | `claude agents` in a trusted folder also registers | Another way to teach it |
| 18 | User-level install | Handler written only to per-user locations | Only your room gets the new rule |
| 19 | macOS handler app | `~/Applications/Claude Code URL Handler.app` | Mac's helper app |
| 20 | Linux `.desktop` file | `claude-code-url-handler.desktop` in applications dir | Linux's helper card |
| 21 | Windows registry key | `HKCU\Software\Classes\claude-cli` | Windows' address book entry |
| 22 | Terminal detection | Rules per OS for which terminal opens | Picking which window to open |
| 23 | `$TERMINAL` | Linux env var for preferred terminal | Telling Linux your favorite window |
| 24 | `disableDeepLinkRegistration` | Setting that stops handler registration | "Don't learn the secret word" |
| 25 | Managed settings | Org-enforced settings users can't override | Rules from the principal |
| 26 | `xdg-open` | Linux command that opens a URL with its handler | Linux's "open this" button |
| 27 | `xdg-utils` | Package providing `xdg-open` | The box the button comes in |
| 28 | `start ""` | cmd.exe form; empty title before URL | Giving the window a blank name tag first |
| 29 | Scheme stripping | Renderers like GitHub drop non-http links | The post office throws away odd stamps |
| 30 | VS Code handler | `vscode://anthropic.claude-code/open` opens an editor tab | A different door, into your notebook |

## Frameworks and mental models

**1. Click-to-session pipeline**
```
Click link ─> app hands URL to OS ─> OS sees claude-cli:// ─> launches Claude Code locally
         ─> new terminal in cwd/repo ─> prompt pre-filled ─> YOU review + press Enter
```

**2. Choosing the location parameter**

| Situation | Use |
|---|---|
| Same absolute path for everyone (devcontainer, VM image) | `cwd` |
| Shared link, everyone clones elsewhere | `repo` |
| Both supplied | `cwd` wins |
| No matching clone for `repo` | Falls back to home dir |

**3. Open-from-shell cheat sheet**

| OS / shell | Command |
|---|---|
| macOS | `open "<url>"` |
| Linux | `xdg-open "<url>"` |
| PowerShell | `Start-Process "<url>"` |
| cmd.exe | `start "" "<url>"` |

**4. Terminal selection order**

| OS | Order |
|---|---|
| macOS | Terminal of last interactive session |
| Linux | `$TERMINAL` → `x-terminal-emulator` → common list |
| Windows | Windows Terminal → PowerShell → cmd.exe |

**5. Symptom → fix**

| Symptom | Fix |
|---|---|
| Nothing happens | Send a prompt in an interactive session to register |
| `xdg-open` not found | Install `xdg-utils` |
| Plain text, not clickable | Put URL in a code block |
| Opens in home dir | Run `claude` in the clone once, or use `cwd` |
| Wrong terminal | Use it once (macOS) / set `$TERMINAL` / install Windows Terminal |

**6. Safety layers**
```
Link prompt ─> not auto-sent ─> "external link" warning (+count if >1,000 chars)
            ─> permissions, CLAUDE.md, trust prompts apply as usual
```

## Short quotes
1. "The prompt is populated but not sent until you press Enter." — *Intro*
2. "the session always opens locally on the computer where you clicked." — *How deep links work*
3. "If you pass both, cwd takes precedence and repo is ignored" — *Build a link*
4. "The link does not change which branch is checked out." — *Choose between cwd and repo*
5. "Starting one and sending nothing doesn't register the handler." — *Registration and supported platforms*

## Q&A
1. **What does a deep link do?** Opens Claude Code in a new local terminal, optionally in a chosen directory with a pre-filled prompt.
2. **Is the prompt executed automatically?** No — you must press Enter after reviewing it.
3. **What is the minimal link?** `claude-cli://open`, which opens in your home directory with an empty prompt.
4. **What are the three parameters?** `q` (prompt), `cwd` (absolute path), `repo` (GitHub slug).
5. **What is the `q` limit?** 5,000 characters, URL-encoded, with `%0A` for line breaks.
6. **Which `cwd` values are rejected?** Network/UNC paths, paths with `..`, and paths with invisible or bidirectional control characters.
7. **How does `repo` find a folder?** It uses the clone or worktree where you most recently ran `claude` for that slug.
8. **What warning appears in a launched session?** A line noting the prompt came from an external link; for >1,000 characters it also shows the count and asks you to review.
9. **When does the handler get registered?** When you send anything in an interactive session, or start agent view in a trusted folder.
10. **Where is the Windows handler stored?** `HKEY_CURRENT_USER\Software\Classes\claude-cli`.
11. **How do you open a link from cmd.exe?** `start "" "<url>"` — the empty string is the window title.
12. **Why does a deep link in a GitHub README not work?** GitHub strips non-http(s) schemes; use a code block instead.
13. **How do you stop registration?** Set `disableDeepLinkRegistration`; use managed settings to enforce it org-wide.
14. **What if the session opens in the home directory?** Claude Code hasn't seen a clone for that slug — run `claude` there once or use `cwd`.
15. **How do you get a VS Code tab instead of a terminal?** Use `vscode://anthropic.claude-code/open`.
16. **How can long runbook prompts be kept short in a link?** Store them as a skill and have `q` name the skill.

## Flashcards

| Front | Back |
|---|---|
| Deep link scheme | `claude-cli://` |
| Base deep link | `claude-cli://open` |
| Prompt parameter | `q` |
| Max `q` length | 5,000 characters |
| Line break encoding | `%0A` |
| Absolute folder parameter | `cwd` |
| GitHub slug parameter | `repo` |
| `cwd` + `repo` both set | `cwd` wins |
| `repo` with no known clone | Opens home directory |
| Prompt auto-sent? | No, press Enter |
| Long-prompt warning threshold | 1,000 characters |
| Registration trigger | Sending something in an interactive session |
| macOS handler location | `~/Applications/Claude Code URL Handler.app` |
| Linux preferred terminal var | `$TERMINAL` |
| Windows terminal order | Windows Terminal → PowerShell → cmd.exe |
| Opt-out setting | `disableDeepLinkRegistration` |
| Linux open command | `xdg-open` (from `xdg-utils`) |
| PowerShell open command | `Start-Process` |
| Encode a prompt | `encodeURIComponent` |
| VS Code tab URL | `vscode://anthropic.claude-code/open` |
| Desktop app scheme | `claude://` |
