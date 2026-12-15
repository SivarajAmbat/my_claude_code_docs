# Platforms and integrations — Study Notes

> **Source:** [Platforms and integrations – Claude Code Docs](https://code.claude.com/docs/en/platforms)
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

### Where to run Claude Code
The same engine runs on every surface. Each surface suits a different working style:
- **CLI** — terminal work, scripts, remote servers. Has the full feature set, the Agent SDK, third-party providers, and computer use on macOS (supported plans).
- **Desktop** — visual diff review, app preview, parallel sessions, computer use (supported plans).
- **VS Code** — inline diffs, integrated terminal and file context without leaving the editor.
- **JetBrains** — diff viewer, selection sharing, terminal session in IntelliJ, PyCharm, WebStorm, etc.
- **Web** — cloud sessions (Anthropic-managed by default) for long tasks that need little steering; they continue after you disconnect.
- **Mobile** — the Claude app (iOS/Android) to start and watch cloud sessions, plus Remote Control for local ones.

Scripting and the Agent SDK are CLI-only. Desktop and IDE extensions give up some CLI-only features in exchange for visual review. You can mix surfaces on one project; config, project memory and MCP servers are shared across **local** surfaces.

> ⚠️ **Source inconsistency:** the paragraph on third-party providers (Bedrock, Google Cloud Agent Platform, Microsoft Foundry) is garbled on the captured page — link text is missing, so it's unclear exactly which surfaces support them beyond the CLI. Check the live page.

### Connect your tools
Integrations reach services outside the codebase: **Chrome** (drives your logged-in browser), **GitHub Actions** and **GitLab CI/CD** (Claude in pipelines), **Code Review** (automatic PR reviews), and **Claude Tag** (@Claude as a shared org identity on Team/Enterprise). MCP servers cover everything else (Linear, Notion, Google Drive, internal APIs).

### Work when away from the terminal
Four options differ by trigger, where Claude runs and setup:
- **Remote Control** — steer a running local session from claude.ai/code or the app (`claude remote-control` or `/remote-control`).
- **Channels** — push events from Telegram, Discord or your own server into a local CLI session.
- **Self-hosted environments** — cloud sessions on your org's own runners (Team/Enterprise).
- **Scheduled tasks** — recurring runs on CLI, Desktop or cloud.

Unsure? Start with the CLI in a project folder; prefer a GUI → Desktop.

### Related resources
Grouped links to platform pages (CLI quickstart, Desktop, VS Code, JetBrains, Web, Projects, Mobile), integrations (Chrome, Computer use, CI, Code Review, Claude Tag) and remote access (Remote Control, Channels, Scheduling).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Surface | A front end where you use Claude Code | A different door into the same room |
| 2 | Shared engine | All surfaces run the same core | One brain, many bodies |
| 3 | CLI | Terminal interface; most complete surface | The full toolbox |
| 4 | Agent SDK | Library to build agents on the Claude Code engine; CLI-only | LEGO to build your own helper |
| 5 | Scripting | Running Claude non-interactively in scripts; CLI-only | Leaving Claude a to-do list to do alone |
| 6 | Desktop app | GUI with diff viewer, app preview, parallel sessions | Claude's own house with big windows |
| 7 | App preview | Desktop view of the running app | A peek at what you built |
| 8 | VS Code extension | Claude inside VS Code with inline diffs | Claude sitting in your notebook |
| 9 | JetBrains plugin | Claude inside JetBrains IDEs | Same, for a different notebook brand |
| 10 | Selection sharing | Sending the code you highlighted to Claude | Pointing at the bit you mean |
| 11 | Web (cloud sessions) | Sessions on Anthropic-managed cloud; keep running offline | Claude working at the office while you sleep |
| 12 | Mobile | Claude app to start/monitor tasks | A remote in your pocket |
| 13 | Third-party providers | Bedrock, Google Cloud Agent Platform, Foundry | Getting the same toy from another shop |
| 14 | Computer use | Claude controls apps and screen (macOS CLI; Desktop) | Claude using the mouse for you |
| 15 | Shared config | Settings, memory, MCP shared across local surfaces | Same rulebook in every room |
| 16 | Chrome integration | Claude drives your logged-in browser | Claude browsing with your keys |
| 17 | GitHub Actions | Claude in GitHub CI | A robot on the factory line |
| 18 | GitLab CI/CD | Same for GitLab | Same robot, other factory |
| 19 | Code Review | Auto review of every PR | A teacher checking homework |
| 20 | Claude Tag | @Claude as an org's shared identity (Team/Enterprise) | A class helper everyone can call |
| 21 | MCP servers | Connectors to almost any external tool | Plugs for extra toys |
| 22 | Remote Control | Drive a local session from another device | A TV remote for your session |
| 23 | Channels | Push chat/server events into a session | A doorbell for Claude |
| 24 | Self-hosted environment | Cloud sessions on your org's infrastructure | Claude working in your own building |
| 25 | Scheduled tasks | Recurring automated runs | An alarm clock for chores |
| 26 | Mixing surfaces | Using several surfaces on one project | Starting a drawing at school, finishing at home |

## Frameworks and mental models

**1. Surface picker**

| If you want… | Use |
|---|---|
| Scripts, SDK, servers | CLI |
| Visual review, parallel sessions | Desktop |
| Stay in your editor | VS Code / JetBrains |
| Fire-and-forget, offline-safe | Web |
| Check in while away | Mobile |

**2. Away-from-terminal matrix**

| Option | Trigger | Runs on |
|---|---|---|
| Remote Control | You, from another device | Your machine |
| Channels | External event | Your machine (CLI) |
| Self-hosted env | Cloud session start | Org infrastructure |
| Scheduled tasks | Timer | CLI / Desktop / cloud |

**3. Local vs cloud**
```
Local surfaces (CLI, Desktop, IDE) ── share settings, memory, MCP
Cloud (web, mobile cloud sessions) ── keep running when you disconnect
Remote Control ── a cloud-style window onto a LOCAL session
```

**4. Integration matcher**

| Goal | Integration |
|---|---|
| Test web app, fill forms | Chrome |
| PR automation | GitHub Actions / GitLab CI |
| Catch bugs before humans | Code Review |
| Team-wide @Claude | Claude Tag |
| Anything else | MCP server |

**5. Trade-off line**
```
More features / scriptable ◄── CLI ── Desktop/IDE ── Web/Mobile ──► Less setup / more visual & remote
```

## Short quotes
1. "Claude Code runs the same underlying engine everywhere" — *Intro*
2. "scripting and the Agent SDK are CLI-only" — *Where to run Claude Code*
3. "Integrations let Claude work with services outside your codebase." — *Connect your tools*
4. "They differ in what triggers the work, where Claude runs, and how much you need to set up." — *Work when you are away*

## Q&A
1. **Which surface is most complete?** The CLI.
2. **Which features are CLI-only?** Scripting and the Agent SDK.
3. **What is shared across local surfaces?** Configuration, project memory and MCP servers.
4. **Which surfaces offer computer use?** CLI (macOS) and Desktop, on supported plans.
5. **When pick Web?** Long tasks needing little steering, or work that should go on while you're offline.
6. **What does Mobile give you?** Cloud sessions from the app plus Remote Control for local sessions.
7. **What does the Chrome integration use?** Your browser's logged-in sessions.
8. **Difference between Code Review and GitHub Actions?** Code Review auto-reviews every PR; Actions runs Claude in general CI workflows (reviews, triage, maintenance).
9. **What is Claude Tag?** @Claude as an org's shared identity with admin-configured access, Team/Enterprise only.
10. **How connect Linear or Notion?** Through MCP servers.
11. **Where does Remote Control run Claude?** On your own machine.
12. **Which away option reacts to chat apps?** Channels.
13. **Which needs runners deployed?** Self-hosted environments.
14. **Where can scheduled tasks run?** CLI, Desktop or cloud.
15. **Recommended starting point?** Install the CLI and run it in a project; Desktop if you avoid terminals.

## Flashcards

| Front | Back |
|---|---|
| Most complete surface | CLI |
| CLI-only features | Scripting, Agent SDK |
| Desktop highlights | Diff viewer, app preview, parallel sessions |
| VS Code highlights | Inline diffs, integrated terminal, file context |
| JetBrains highlights | Diff viewer, selection sharing, terminal |
| Web sessions run on | Cloud, Anthropic-managed by default |
| Mobile app platforms | iOS and Android |
| Shared across local surfaces | Config, project memory, MCP |
| Chrome integration | Browser control with logged-in sessions |
| GitLab equivalent of Actions | GitLab CI/CD |
| Auto PR review | Code Review |
| Shared org @Claude | Claude Tag |
| Catch-all integration | MCP servers |
| Start Remote Control | `claude remote-control` or `/remote-control` |
| Channels runs on | Your machine (CLI) |
| Self-hosted plans | Team and Enterprise |
| Scheduled tasks run on | CLI, Desktop, or cloud |
| No terminal? | Use Desktop |
