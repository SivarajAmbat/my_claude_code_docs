# Connect to MCP servers (MCP quickstart) — Study Notes

> **Source:** [Connect to MCP servers – Claude Code Docs](https://code.claude.com/docs/en/mcp-quickstart)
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

### Purpose
MCP (Model Context Protocol) servers give Claude Code tools beyond its built-in ones, such as issue trackers, databases and browsers. They run either locally or as hosted services. This quickstart walks through connecting one server with the CLI, checking it, using it, and finding its config on disk.

### Before you begin
Claude Code installed and signed in, and a terminal in any project folder (an empty one is fine).

### Add and verify (hosted example)
1. **Add** the server from your shell, not from inside a session: `claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp`. The name is your choice and is used to label tools and in later commands. By default this writes to **local** config, meaning it is active for you in this project only.
2. **Check** with `claude mcp list`. Statuses: ✔ Connected; ! tools fetch failed (run `claude mcp get <name>` for details); ! Needs authentication; ✘ Failed to connect / Connection error; ⏸ Pending approval (project server); ⊘ Disabled for this project; ✘ Blocked by enterprise policy. Old Windows consoles may show ASCII fallbacks instead of the glyphs.
3. **Use**: start `claude` and ask it to use the server by name. Naming it is only for the demo, since Claude normally picks tools itself. Approve the first permission prompt. Tool calls are labeled with the server name.
4. **Remove** (optional): `claude mcp remove claude-code-docs`. Every server uses context-window space for its tool names and instructions, so prune servers you don't use.

### Where servers are saved

| Scope | File | Who/where |
|---|---|---|
| local (default) | `~/.claude.json` under the project's entry | You, this project |
| project | `.mcp.json` at repo root | Everyone who clones |
| user | `~/.claude.json` top-level `mcpServers` | You, all projects |

On Windows the file is `%USERPROFILE%\.claude.json`. `claude mcp get <name>` shows which scope holds a server. Inside a session, `/mcp` manages servers. The commands behave the same in PowerShell and CMD.

### Changing scope
Scope is fixed when you add a server. To change it, remove the entry (`--scope local`) and re-add it with `--scope user` or `--scope project`. Commit `.mcp.json` and teammates get an approval prompt.

### Local stdio server (Playwright)
`claude mcp add playwright -- npx -y @playwright/mcp@latest`. There's no `--transport` flag because stdio is the default. Everything after `--` is the start command, and `-y` skips the npx prompt. It needs Node.js 18+. The first `list` may fail while the package downloads, so retry. It drives your installed Chrome by default (use `--browser firefox` to change). Tool names look like `browser_navigate`.

### Servers that need sign-in (OAuth)
Example: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` → status shows Needs authentication → in `/mcp`, choose the server and select Authenticate → sign in through the browser. Static-token servers use `--header "Authorization: Bearer <token>"` instead.

### Editing `.mcp.json` by hand
An `mcpServers` object. HTTP entries use `type` + `url`. Stdio entries use `type`, `command` and `args`. The file is read at startup, and you approve the servers when prompted. If you dismissed the prompt, run `claude mcp reset-project-choices` and restart. Then verify with `/mcp`.

### Other surfaces
The Desktop app uses its Connectors UI. The separate Claude Desktop chat app can be imported with `claude mcp add-from-claude-desktop` (macOS/WSL). VS Code has its own guide. Cloud sessions use a committed `.mcp.json`, though project threads use claude.ai connectors. Connectors from claude.ai load automatically when you sign in with that account.

### Troubleshooting & next steps
Check `/mcp` or `claude mcp list`, then match the symptom. `/mcp` can reconnect or re-authenticate. Next steps: the Anthropic Directory, scopes, managed policy, @-mention resources, MCP prompts as `/` commands, and building a server with the MCP SDK.

> ⚠️ **Inconsistency flags:** the fetched page dropped some text. The troubleshooting symptom list was missing, the Windows path sentence is cut mid-thought (it seems to describe a config-dir override), and the link names for the Sentry selection step are blank. The example asks about `MCP_TIMEOUT` without explaining it on this page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | MCP | Open protocol for connecting tools to AI apps | A universal plug for Claude's toys |
| 2 | MCP server | Program/service exposing tools | A toy box Claude can open |
| 3 | Hosted (HTTP) server | Reached at a URL | A toy box at a friend's house |
| 4 | Local stdio server | Subprocess on your machine | A toy box in your room |
| 5 | `claude mcp add` | Registers a server | Adding a toy box to the list |
| 6 | `--transport http` | Marks the server as URL-based | "It's over the internet" |
| 7 | Server name | Your label for tools/commands | Writing a name on the box |
| 8 | `--` separator | Everything after is the start command | "Here's how to open it" |
| 9 | `claude mcp list` | Shows servers and status | Checking which boxes open |
| 10 | `claude mcp get` | Details and scope of one server | Reading one box's label |
| 11 | `claude mcp remove` | Unregisters a server | Taking a box off the shelf |
| 12 | `/mcp` | In-session MCP panel | The toy control room |
| 13 | ✔ Connected | Ready to use | The box is open |
| 14 | Needs authentication | Requires sign-in or token | Box needs a key |
| 15 | Pending approval | Project server awaiting your OK | Waiting for a grown-up's yes |
| 16 | Disabled for project | Turned off via `disabledMcpServers` | Box taped shut here |
| 17 | Blocked by policy | Org policy forbids it | School says no |
| 18 | Local scope | You + this project (default) | Toy only in your room |
| 19 | Project scope | `.mcp.json`, shared | Classroom toy everyone shares |
| 20 | User scope | You + all projects | Toy in your backpack |
| 21 | `~/.claude.json` | Holds local and user entries | Your personal toy list |
| 22 | `.mcp.json` | Project config, committed to git | Classroom toy list on the wall |
| 23 | Scope change | Remove then re-add | Move a toy by picking it up again |
| 24 | Playwright MCP | Local browser automation server | A robot that clicks the web for you |
| 25 | `npx -y` | Run a package without the install prompt | Open the box without asking |
| 26 | OAuth sign-in | Browser login for hosted servers | Showing your ID at the door |
| 27 | `--header` bearer token | Static-token auth at add time | A password note taped to the box |
| 28 | `reset-project-choices` | Re-show project approval prompts | Asking the question again |
| 29 | Context cost | Tool names/instructions use context | Each box takes room on the desk |
| 30 | `add-from-claude-desktop` | Import servers from the Desktop chat app | Copying toys from your other house |
| 31 | claude.ai connectors | Auto-load in the CLI with the same account | Toys that follow your account |

## Frameworks and mental models

**1. The four-step loop**
```
add  →  list (check status)  →  use in session  →  remove (optional)
```

**2. Pick a server shape**

| Shape | Command pattern | Example |
|---|---|---|
| Hosted, no auth | `--transport http <name> <url>` | claude-code-docs |
| Local stdio | `<name> -- <command>` | playwright |
| Hosted OAuth | http + `/mcp` Authenticate | sentry |
| Static token | http + `--header` | API-key services |

**3. Scope chooser**
```
Just me, this repo? → local (default)
Just me, every repo? → --scope user
Whole team?         → --scope project (.mcp.json, commit it)
```

**4. Status triage**

| Status | Next move |
|---|---|
| tools fetch failed | `claude mcp get <name>` |
| Needs authentication | `/mcp` → Authenticate, or `--header` |
| Failed / error | Retry (npx download), then troubleshooting |
| Pending approval | Run `claude` and approve |
| Disabled | Re-enable via `/mcp` |
| Blocked | Ask your admin |

**5. `.mcp.json` entry shape**: `mcpServers` → name → HTTP: `type` and `url` / stdio: `type`, `command`, `args`.

## Short quotes
1. "Run this in your terminal, not inside a claude session" — *Add and verify a server*
2. "Added confirmation means the entry was saved, not that the command runs." — *Add a local server*
3. "A server's scope is fixed when you add it" — *Change server scope*
4. "Each connected server takes some space in Claude's context window" — *Remove the server*

## Q&A
1. **What does MCP add to Claude Code?** External tools such as trackers, databases and browsers, provided by servers.
2. **Where do you run `claude mcp add`?** In your shell, before starting a session.
3. **Does the server name matter?** It's arbitrary. It labels tools and is used in later commands.
4. **Default scope?** Local: only you, only this project.
5. **How do you see whether a server works?** `claude mcp list` (or `/mcp` inside a session).
6. **What does "tools fetch failed" mean?** The server connected but couldn't list its tools. Check `claude mcp get`.
7. **Why name the server in the demo prompt?** To make sure the answer goes through it rather than web fetch.
8. **How do you confirm the MCP server answered?** The tool call is labeled with the server's name.
9. **Why remove unused servers?** They take up context-window space every session.
10. **Where is project scope stored?** `.mcp.json` at the repo root.
11. **How do you change a server's scope?** Remove it and re-add it with `--scope`.
12. **Why no `--transport` for Playwright?** Local servers default to stdio.
13. **Why might Playwright first show Failed to connect?** npx is still downloading the package.
14. **How do you sign in to Sentry?** `/mcp` → choose the server → Authenticate → browser.
15. **How do you pass a static token?** `--header "Authorization: Bearer <token>"`.
16. **You dismissed the .mcp.json approval prompt. Now what?** `claude mcp reset-project-choices`, then restart.
17. **How do you import from Claude Desktop?** `claude mcp add-from-claude-desktop` (macOS/WSL).

## Flashcards

| Front | Back |
|---|---|
| Register a server | `claude mcp add` |
| Hosted server flag | `--transport http` |
| List with status | `claude mcp list` |
| Show detail & scope | `claude mcp get <name>` |
| Unregister | `claude mcp remove <name>` |
| In-session panel | `/mcp` |
| Default scope | local |
| Project-scope file | `.mcp.json` |
| Local/user scope file | `~/.claude.json` |
| User-scope key | top-level `mcpServers` |
| Share with team | `--scope project` + commit |
| Stdio command separator | `--` |
| Playwright add | `claude mcp add playwright -- npx -y @playwright/mcp@latest` |
| Node version for Playwright | 18+ |
| Switch Playwright browser | `--browser firefox` |
| Sentry MCP URL | `https://mcp.sentry.dev/mcp` |
| Token auth flag | `--header` |
| Re-show approvals | `claude mcp reset-project-choices` |
| Import Desktop config | `claude mcp add-from-claude-desktop` |
| HTTP entry fields | `type`, `url` |
| stdio entry fields | `type`, `command`, `args` |
