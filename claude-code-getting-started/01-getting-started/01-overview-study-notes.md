# Overview — Study Notes

> **Source:** [Overview – Claude Code Docs](https://code.claude.com/docs/en/overview)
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

### What Claude Code is
Claude Code is an agentic coding assistant from Anthropic. It reads a whole codebase, changes files, runs commands and connects to dev tools. It helps build features, fix bugs and automate routine work across many files at once.

### Getting started by surface
One engine, several front ends:
- **Terminal CLI** — the most complete option. Install natively (auto-updates), with Homebrew or with WinGet (these two need manual upgrades). Linux package managers are also supported.
  - macOS / Linux / WSL: `curl -fsSL https://claude.ai/install.sh | bash`
  - Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`
  - Homebrew: `brew install --cask claude-code` (stable channel, roughly a week behind) or `claude-code@latest`
  - WinGet: `winget install Anthropic.ClaudeCode`
  - Check with `claude --version`. Start with `cd your-project` then `claude`. You log in on first run, unless an approved `ANTHROPIC_API_KEY` is set.
  - On native Windows, Git for Windows is recommended so the Bash tool works. Without it, Claude Code falls back to PowerShell.
- **VS Code / Cursor extension** — inline diffs, @-mentions, plan review and history inside the editor.
- **Desktop app** — macOS, Windows (x64/ARM64), Linux beta. Visual diffs, side-by-side sessions, scheduled tasks and cloud sessions, under the Code tab.
- **Web** (claude.ai/code) — no local setup. Long-running or parallel tasks, repos you don't have locally, and mobile access.
- **JetBrains plugin** — IntelliJ, PyCharm, WebStorm and others. Needs the CLI installed separately.

Common install errors: a "not found" error usually means a PATH issue. Errors about `&&` or `irm` usually mean the wrong Windows shell.

### What you can do and where
Every surface shares the same `CLAUDE.md` files, settings and MCP servers. Beyond the main surfaces, there are integrations for specific needs (see the table under Frameworks).

### Next steps
Quickstart, memory/CLAUDE.md, common workflows and best practices, Claude Academy courses, settings and troubleshooting.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agentic coding tool | An AI that plans and acts on code (edits, runs commands), not just suggests | A helper who does the chores, not just tells you how |
| 2 | Surface | A place you use Claude Code: CLI, IDE, desktop, web, mobile | Different doors into the same room |
| 3 | Shared engine | All surfaces run the same core and share config | Same brain, different bodies |
| 4 | Native install | Official installer script; auto-updates | The toy that fixes itself |
| 5 | Homebrew cask | macOS package; stable or latest channel; manual upgrade | A shop where you pick fresh or tested toys |
| 6 | WinGet | Windows package manager install; manual upgrade | Windows' app shop |
| 7 | `claude --version` | Confirms the install works | Asking "are you there?" |
| 8 | PATH | Folders the shell searches for commands | The map the computer uses to find programs |
| 9 | `ANTHROPIC_API_KEY` | API key env var that can skip login | A key under the mat |
| 10 | Git for Windows | Gives Claude a Bash shell on Windows | A translator so Claude can speak Bash |
| 11 | VS Code extension | Editor panel with diffs, @-mentions and plans | Claude sitting inside your notebook |
| 12 | Desktop app | Standalone app with parallel sessions and scheduling | Claude's own house |
| 13 | Claude Code on the web | Cloud sessions in a browser or on mobile | Claude working at the office while you're home |
| 14 | JetBrains plugin | IDE integration; needs the CLI | A plug that still needs the battery |
| 15 | CLAUDE.md | Project instruction file read by all surfaces | A note on the fridge for Claude |
| 16 | MCP server | External tool connection via the Model Context Protocol | Extra toys Claude can borrow |
| 17 | Remote Control | Continue a local session from another device | A TV remote for your session |
| 18 | Channels | Push events (chat, webhooks) into a session | A doorbell that tells Claude something happened |
| 19 | `claude --cloud` | Hand a local task off to the cloud | Passing the ball to a teammate |
| 20 | Scheduled tasks | Run Claude on a recurring timer (cloud or desktop) | An alarm clock for work |
| 21 | GitHub Actions / GitLab CI | Run Claude in pipelines for reviews and triage | A robot on the factory line |
| 22 | Code Review | Automatic PR review | A teacher checking homework |
| 23 | Claude Tag | Slack bug reports turned into PRs (Team/Enterprise) | Shouting a problem, getting a fix |
| 24 | Chrome integration | Debug live web apps in the browser | Claude looking at the website with you |
| 25 | Agent SDK | Build your own agents on the Claude Code engine | LEGO set to build your own helper |

## Frameworks and mental models

**1. Pick your surface**

| Need | Surface |
|---|---|
| Full power, scripting | Terminal CLI |
| Stay in your editor | VS Code / JetBrains |
| Visual diffs, many sessions | Desktop |
| No setup, long or parallel jobs | Web / mobile |

**2. Pick your install channel**
```
Want auto-updates? ── yes ──> Native installer
        │ no
        ├─ macOS ──> Homebrew (stable vs @latest)
        └─ Windows ──> WinGet
```

**3. Integration matcher (paraphrased)**

| Goal | Option |
|---|---|
| Resume from phone | Remote Control |
| React to external events | Channels |
| Local → mobile handoff | `--cloud` + mobile app |
| Recurring jobs | Scheduled tasks |
| PR automation | GitHub Actions / GitLab CI, Code Review |
| Slack → PR | Claude Tag |
| Live web debugging | Chrome |
| Custom agents | Agent SDK |

**4. Install troubleshooting triage:** not found → PATH · `&&` error → you're in PowerShell · `irm` error → you're in CMD.

## Short quotes
1. "reads your codebase, edits files, runs commands, and integrates with your development tools" — *intro*
2. "Native installations automatically update in the background" — *Terminal tab*
3. "connects to the same underlying Claude Code engine" — *Use Claude Code everywhere*

## Q&A
1. **What makes Claude Code "agentic"?** It acts: it edits files and runs commands, not just suggests code.
2. **Which surface has the most features?** The terminal CLI.
3. **Which install auto-updates?** The native installer. Homebrew and WinGet need manual upgrades.
4. **Homebrew stable vs latest?** Stable runs about a week behind and skips bad releases. Latest ships right away.
5. **How do you verify an install?** Open a new terminal and run `claude --version`.
6. **"claude not found" — why?** The install folder isn't on PATH yet.
7. **Why install Git for Windows?** So Claude can use Bash. Otherwise it uses PowerShell.
8. **How do you skip the login prompt?** Set and approve `ANTHROPIC_API_KEY`.
9. **What does the JetBrains plugin need?** The CLI, installed separately.
10. **Where does web Claude Code run?** In the cloud, at claude.ai/code.
11. **What do all surfaces share?** CLAUDE.md, settings and MCP servers.
12. **How do you continue a local session on a phone?** Remote Control.
13. **How do you automate PR reviews?** GitHub Actions, GitLab CI/CD or Code Review.
14. **Which plans have Claude Tag?** Team and Enterprise.
15. **What do you use to build custom agents?** The Agent SDK.

## Flashcards

| Front | Back |
|---|---|
| Install on macOS/Linux | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Install on PowerShell | `irm https://claude.ai/install.ps1 \| iex` |
| WinGet ID | `Anthropic.ClaudeCode` |
| Verify install | `claude --version` |
| Start a session | `cd project` → `claude` |
| Auto-updating install | Native installer |
| Homebrew cask (fresh) | `claude-code@latest` |
| Bash on Windows needs | Git for Windows |
| Web URL | claude.ai/code |
| JetBrains prerequisite | Claude Code CLI |
| Shared config file | CLAUDE.md |
| Phone continuation | Remote Control |
| Push external events | Channels |
| Hand off to the cloud | `claude --cloud` |
| Slack → PR | Claude Tag |
| Build your own agents | Agent SDK |
| `&&` error means | You're in PowerShell |
| `irm` not recognized means | You're in CMD |
