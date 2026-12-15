# Quickstart — Study Notes

> **Source:** [Quickstart – Claude Code Docs](https://code.claude.com/docs/en/quickstart)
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

### Purpose and prerequisites
The quickstart walks through the terminal CLI: install it, sign in on the first session, then use it on a real project. You need a terminal, a project, and an account: a Claude subscription (Pro, Max, Ultra, Team, Enterprise), a Claude Console account, or a supported cloud provider. Total beginners are pointed to a terminal guide. Other surfaces (web, desktop, VS Code, JetBrains, CI) have their own pages.

### Step 1 — Install
- Native installer (recommended, auto-updates): `curl -fsSL https://claude.ai/install.sh | bash` on macOS/Linux/WSL; `irm https://claude.ai/install.ps1 | iex` in PowerShell; a `curl ... install.cmd` one-liner for CMD.
- Tell the Windows shells apart: PowerShell shows `PS C:\`, CMD shows just `C:\`.
- The installer is silent while downloading. Then open a **new** terminal and run `claude --version`.
- Error triage: "not found" means PATH; an `&&` error means you're in PowerShell; an `irm` error means you're in CMD.
- Git for Windows is recommended on native Windows so the Bash tool works. Without it, PowerShell is used. WSL doesn't need it.
- Homebrew: `claude-code` (stable, about a week behind, skips bad releases) or `claude-code@latest`. Upgrade manually with `brew upgrade`.
- WinGet: `winget install Anthropic.ClaudeCode`. Upgrade manually with `winget upgrade`.
- Linux packages exist for Debian, Fedora, RHEL and Alpine.

### Step 2 — First session
`cd` into a project and run `claude`. First run asks you to log in through the browser. An approved `ANTHROPIC_API_KEY` skips this. Account options: subscription plans (recommended), Console (prepaid API credits), Bedrock / Google Cloud Agent Platform / Microsoft Foundry, or a self-hosted gateway with corporate SSO. The login is saved. The header shows the version, model and directory. `/help`, `/resume` and `/login` are the first commands to know.

### Steps 3–7 — Using it
- **Ask questions** about the project (what it does, its stack, the entry point, the folder layout) or about Claude Code itself. You don't add context by hand; Claude reads the files it needs.
- **First change:** ask for a small edit. Approve it if asked. The permission mode decides what needs approval. `Shift+Tab` switches modes.
- **Git in plain language:** check status, commit with a good message, create branches, show the log, resolve conflicts.
- **Features and bugs:** describe the goal in natural language.
- **Other workflows:** refactors, unit tests, README updates, reviewing your changes. Treat it like a helpful colleague.

### Essential commands
Shell: `claude`, `claude "task"`, `claude -p "query"` (one-off, then exit), `claude -c` (continue the latest session here), `claude -r` (resume a chosen one). In a session: `/clear`, `/help`, `/exit` (or Ctrl+D twice).

### What's next and help
Next pages: how Claude Code works, best practices, common workflows, extensions. Help: `/help`, the docs, Claude Academy (Claude Code 101) and Discord.

> ⚠️ **Source note:** the page has a "Pro tips for beginners" heading with no content in the captured text (it was probably an interactive or collapsed element). Some link labels are also missing ("the  shows…", "see ."), so a few cross-references can't be named exactly.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Terminal CLI | Claude Code as a command-line program | Talking to Claude by typing in a black box |
| 2 | Prerequisites | Terminal, project and a qualifying account | Bring your shoes, ball and ticket |
| 3 | Native installer | Official script install with background auto-updates | A toy that upgrades itself at night |
| 4 | install.sh | Installer for macOS/Linux/WSL via curl | The Mac/Linux recipe |
| 5 | install.ps1 | PowerShell installer run with `irm ... \| iex` | The Windows blue-window recipe |
| 6 | install.cmd | CMD installer: download, run, delete | The old-Windows-window recipe |
| 7 | PS prompt cue | `PS C:\` = PowerShell; `C:\` = CMD | Name tags for two lookalike rooms |
| 8 | PATH issue | Shell can't find `claude` because its folder isn't listed | The computer's map is missing a street |
| 9 | Git for Windows | Supplies Bash on native Windows | A translator so Claude speaks Bash |
| 10 | PowerShell fallback | Shell tool used when Git Bash is absent | Plan B language |
| 11 | Homebrew stable vs latest | Two casks: delayed-and-safe vs immediate | Tested snacks vs fresh-from-the-oven |
| 12 | WinGet | Windows package install, manual upgrades | The Windows app shop |
| 13 | `claude --version` | Prints a version and "(Claude Code)" | "Are you there?" — "Yes!" |
| 14 | First-run login | Browser auth on first launch | Showing your ticket at the gate |
| 15 | `ANTHROPIC_API_KEY` | Env var key that skips login once you approve it | A key under the doormat |
| 16 | Console account | API access with prepaid credits | A prepaid arcade card |
| 17 | Cloud providers | Bedrock, Google Cloud Agent Platform, Foundry | Getting Claude through a big company store |
| 18 | Self-hosted gateway | Org-run gateway; `/login` opens with SSO | The company's own front door |
| 19 | `/login` | Switch accounts or re-authenticate | Swapping your name badge |
| 20 | Automatic context | Claude reads the files it needs by itself | It finds the books, you don't carry them |
| 21 | Permission mode | Sets which actions need your approval | House rules for what Claude can touch |
| 22 | `Shift+Tab` | Cycle permission modes | The rules dial |
| 23 | Conversational Git | Git tasks asked in plain words | Asking instead of memorizing spells |
| 24 | `claude -p` | Print mode: one query, then exit | Ask one question and hang up |
| 25 | `claude -c` / `-r` | Continue latest / resume a picked session | Bookmark vs picking a book from the shelf |
| 26 | `/clear` | Start fresh; old one stays resumable | A clean page in the same notebook |
| 27 | `/exit`, Ctrl+D ×2 | Leave Claude Code | Saying bye-bye |
| 28 | Claude Academy | Free courses such as Claude Code 101 | Claude school |

## Frameworks and mental models

**1. The 7-step on-ramp**
```
Install → Start session/login → Ask → Small change → Git → Bug/feature → Other workflows
```

**2. Install channel chooser**

| Situation | Choose | Updates |
|---|---|---|
| Default | Native installer | Automatic |
| macOS, want caution | `brew install --cask claude-code` | Manual |
| macOS, want newest | `claude-code@latest` | Manual |
| Windows package manager | WinGet | Manual |

**3. Windows shell error triage**

| Symptom | Meaning | Fix |
|---|---|---|
| `claude` not recognized | PATH not updated | New terminal / fix PATH |
| `&&` not a valid separator | You're in PowerShell | Use the PowerShell command |
| `irm` not recognized | You're in CMD | Use the CMD command |

**4. Which login?**
```
Personal/Team plan ──> subscription login (recommended)
API credits ─────────> Console
Enterprise cloud ────> Bedrock / Agent Platform / Foundry
Org gateway ─────────> /login → SSO
Env key set ─────────> approve ANTHROPIC_API_KEY, no prompt
```

**5. Start vs resume matrix**

| Want | Command |
|---|---|
| New interactive | `claude` |
| New with first prompt | `claude "task"` |
| Answer and exit | `claude -p "q"` |
| Latest here | `claude -c` |
| Pick an old one | `claude -r` / `/resume` |

## Short quotes
1. "Native installations automatically update in the background" — *Step 1*
2. "Claude Code reads your project files as needed. You don't have to manually add context." — *Step 3*
3. "Talk to Claude like you would a helpful colleague." — *Step 7*

## Q&A
1. **Which accounts work?** Pro/Max/Ultra/Team/Enterprise subscriptions, Console, supported cloud providers, or an org gateway.
2. **Which install is recommended?** The native installer, because it auto-updates.
3. **Why does the installer look frozen?** It shows no progress while downloading.
4. **How do you confirm the install?** Open a new terminal and run `claude --version`.
5. **What does an `&&` error tell you?** You ran the CMD command in PowerShell.
6. **What happens without Git for Windows?** Claude uses PowerShell instead of Bash.
7. **Homebrew `claude-code` vs `@latest`?** Stable lags about a week and skips regressions; latest ships right away.
8. **How do you update a WinGet install?** `winget upgrade Anthropic.ClaudeCode`.
9. **How do you skip the browser login?** Set `ANTHROPIC_API_KEY` and approve it.
10. **How do you switch accounts mid-session?** `/login`.
11. **Do you need to paste files in for context?** No. Claude reads what it needs.
12. **What controls whether edits need approval?** The permission mode, cycled with `Shift+Tab`.
13. **How do you run a single non-interactive query?** `claude -p "query"`.
14. **`-c` vs `-r`?** `-c` continues the latest session in this directory; `-r` lets you pick one.
15. **Does `/clear` delete history?** No. You can get the old conversation back with `/resume`.
16. **Where can you get help?** `/help`, the docs, Claude Academy and Discord.

## Flashcards

| Front | Back |
|---|---|
| macOS/Linux install | `curl -fsSL https://claude.ai/install.sh \| bash` |
| PowerShell install | `irm https://claude.ai/install.ps1 \| iex` |
| CMD install file | `install.cmd` (download, run, delete) |
| Spot PowerShell | Prompt starts with `PS` |
| Verify install | `claude --version` |
| "not recognized" | PATH problem |
| WinGet ID | `Anthropic.ClaudeCode` |
| Stable Homebrew cask | `claude-code` |
| Latest Homebrew cask | `claude-code@latest` |
| Auto-updates? | Native only |
| Start a session | `cd project` then `claude` |
| Skip login | Approved `ANTHROPIC_API_KEY` |
| Re-authenticate | `/login` |
| Cycle permission modes | `Shift+Tab` |
| One-shot query | `claude -p` |
| Continue latest | `claude -c` |
| Resume picker | `claude -r` or `/resume` |
| New conversation | `/clear` |
| Exit | `/exit` or Ctrl+D twice |
| WSL needs Git for Windows? | No |
| Linux distros with packages | Debian, Fedora, RHEL, Alpine |
| Beginner course | Claude Code 101 on Claude Academy |
