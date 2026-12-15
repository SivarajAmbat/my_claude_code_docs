# Use Claude Code with Chrome — Study Notes

> **Source:** [Use Claude Code with Chrome – Claude Code Docs](https://code.claude.com/docs/en/chrome)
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

### What it does
Claude Code connects to the **Claude in Chrome** extension so it can drive your browser from the CLI or VS Code. It opens new tabs, shares your login state, and acts in a visible window. It pauses for logins and CAPTCHAs. Its tabs are grouped per session; `/clear` closes the group (unless surviving work runs), while `/resume`, exit, etc. close it only if it holds just empty tabs. Works in Chrome and Edge, and is detected in Brave, Arc, Vivaldi and Opera. **Not supported in WSL.**

### Capabilities
Live debugging (console, DOM), design checks against mocks, web-app testing, logged-in apps (Docs, Gmail, Notion) without APIs, data extraction, task automation, file uploads, GIF session recording.

### Prerequisites
Chromium browser, extension v1.0.36+, Claude Code, direct Anthropic plan (Pro/Max/Ultra/Team/Enterprise), signed in via `/login`. API keys or `claude setup-token` tokens keep Chrome off even with `--chrome`. Not via Bedrock, Google Cloud Agent Platform or Foundry. HIPAA orgs: off by default, Owner can enable; BAA doesn't cover third-party site data. ZDR orgs: unavailable in Claude Code.

### Getting started
`claude --chrome`, accept a one-time intro dialog, then ask in plain language. Approve per-site permission prompts (option to allow a site for the session). `/chrome` checks status, manages permissions, reconnects, and chooses among multiple connected browsers. If the extension is missing, a one-per-session "Claude wants to use your browser" prompt offers *Install extension*, *Not now*, or *Don't ask again* (suppressed by `deniedMcpServers` or a restrictive `managed-mcp.json`).

### Enable by default
Toggle via `/chrome` (CLI) or the *Enabled by default* switch (VS Code); the setting is shared. Costs more context because tools stay loaded. `claude --no-chrome` skips for one session. VS Code connects at start on v2.1.287+, else when you type `@browser`. A startup "extension detected" dialog sets the default by your answer.

### Permissions nuances
In auto mode, a classifier approval can skip the extension's per-site check unless rules deny sites. VS Code shows permission cards; with default-on, sites not allowed prompt in all modes (Auto/Bypass until `@browser` is typed). In plan mode, GIF recording and new tabs prompt.

### Example workflows
Test localhost forms, read console errors (ask for specific patterns), fill forms from a CSV, upload files (≤10 MB total; no multi-hard-link files; refuses credential-like names such as `.env`, `.pem`, `.key`, `.ssh`), draft in Google Docs, extract data to CSV, multi-site workflows, record GIFs (review for sensitive data), save screenshots. `/mcp` → `claude-in-chrome` → View tools lists tools.

### Troubleshooting
Extension not detected: check `chrome://extensions`, `claude --version`, Chrome running, `/chrome` → Reconnect, restart both. First enable installs a native messaging host file (`com.anthropic.claude_code_browser_extension.json`) — restart Chrome to load it; paths differ per OS/browser (registry on Windows). Projects can't turn Chrome on via `CLAUDE_CODE_ENABLE_CFC` in project settings (security). Modal JS dialogs block commands. Service workers idle in long sessions → Reconnect. Extension must be in the same org as Claude Code (check `/status`). Windows: named pipe `EADDRINUSE`, native host crashes. Errors: "Browser extension is not connected", "No tab available", "Receiving end does not exist", "No browsers are connected" (check `bridge.claudeusercontent.com` reachability).

> ⚠️ **Source inconsistencies:** some sentences are cut off on the captured page (e.g. the ZDR paragraph runs `--chrome/chrome reports…` together; the auto-mode and plan-mode sections begin mid-sentence). The warning about logging out of the extension losing shortcuts/scheduled tasks lacks context. Verify on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude in Chrome | Browser extension Claude Code drives | Claude's hands on your browser |
| 2 | `--chrome` | Start a CLI session with Chrome | Turning on the browser hands |
| 3 | `--no-chrome` | Skip Chrome for one session | Hands off today |
| 4 | `/chrome` | Status, permissions, reconnect, choose browser | The browser control panel |
| 5 | Shared login state | Uses sites you're signed in to | Claude borrows your keys |
| 6 | Visible window | Actions happen in real time on screen | You can watch Claude click |
| 7 | Login/CAPTCHA pause | Claude stops for you to handle | "Grown-up, please help here" |
| 8 | Tab group | Session's tabs grouped together | Claude's own toy bin |
| 9 | Chromium browsers | Chrome, Edge, Brave, Arc, Vivaldi, Opera | Cousins of Chrome |
| 10 | WSL | Not supported | Doesn't work in that playroom |
| 11 | Extension v1.0.36 | Minimum extension version | Toy must be new enough |
| 12 | `/login` requirement | API keys/tokens can't use Chrome | Need your real library card |
| 13 | HIPAA default off | Owner can enable; BAA excludes third-party sites | Extra-careful rule for hospitals |
| 14 | ZDR block | Unavailable in Claude Code | Strict no-keep mode, no browser |
| 15 | Site permission | Approve per site; optional session-wide | Asking before entering each house |
| 16 | Install prompt | One-per-session offer to install extension | "Want to add the browser hands?" |
| 17 | `deniedMcpServers` | Managed setting that can block it | The grown-up's no list |
| 18 | Enabled by default | Auto-connect setting shared by CLI/VS Code | Hands always on |
| 19 | Context cost | Tools stay loaded, using context | Carrying a heavy backpack |
| 20 | `@browser` | VS Code trigger to connect | Calling the browser by name |
| 21 | Console reading | Read logs and errors | Listening to the website complain |
| 22 | DOM state | Page structure Claude inspects | The page's skeleton |
| 23 | File upload limits | ≤10 MB total, no hard links, no credential files | Can't mail secrets or huge boxes |
| 24 | GIF recording | Record interactions as a GIF | Making a flipbook |
| 25 | Native messaging host | Config file letting Chrome talk to Claude Code | A phone line between them |
| 26 | `CLAUDE_CODE_ENABLE_CFC` | Ignored in project settings | A repo can't flip your browser on |
| 27 | Modal dialog block | Alerts stop commands | A pop-up blocking the door |
| 28 | Service worker idle | Extension sleeps, connection breaks | Helper dozed off |
| 29 | Same-org requirement | Extension and CLI in same org | Both must be on the same team |
| 30 | `bridge.claudeusercontent.com` | Host Claude Code must reach | The bridge between them |

## Frameworks and mental models

**1. Setup checklist**
```
Chromium browser → extension ≥1.0.36 → /login (claude.ai) → claude --chrome → approve site
```

**2. Turning Chrome on**

| Want | Do |
|---|---|
| This session only | `claude --chrome` |
| Every session | `/chrome` → enable by default |
| Skip once | `claude --no-chrome` |
| VS Code on demand | type `@browser` |

**3. Chrome vs other tools (from Computer use page)**
```
MCP server? → Bash? → Browser task → Chrome → else Computer use
```

**4. Upload refusal reasons**

| Cause | Fix |
|---|---|
| Read denied | Adjust permissions |
| >10 MB | Smaller files |
| Multiple hard links | Copy file first |
| Credential-like name | Don't upload secrets |

**5. Error → fix**

| Error | Fix |
|---|---|
| Not connected | Same account/org, restart, `/chrome` |
| Not detected | Enable in `chrome://extensions` |
| No tab available | New tab, retry |
| Receiving end does not exist | Reconnect extension |
| No browsers are connected | Open Chrome; check bridge host |

**6. Tab group cleanup**
```
/clear ─> close group (unless surviving work)
/resume, exit ─> close only if only empty tabs
```

## Short quotes
1. "When Claude encounters a login page or CAPTCHA, it pauses and asks you to handle it manually." — *Intro*
2. "Chrome integration isn't supported in Windows Subsystem for Linux (WSL)." — *Intro*
3. "Enabling Chrome by default increases context usage" — *Enable Chrome by default*
4. "a repository you check out must not be able to connect Claude to your browser" — *Project settings can't turn on Chrome*

## Q&A
1. **What is required to use Chrome integration?** Chromium browser, extension 1.0.36+, Claude Code, direct plan, `/login`.
2. **Does an API key work?** No, Chrome stays off even with `--chrome`.
3. **Which browsers?** Chrome and Edge; also detected in Brave, Arc, Vivaldi, Opera.
4. **Where is it unsupported?** WSL; third-party providers; ZDR orgs.
5. **What happens at a CAPTCHA?** Claude pauses and asks you.
6. **How do you check connection status?** `/chrome`.
7. **Why not always enable by default?** Browser tools consume context.
8. **How does VS Code connect?** At start (v2.1.287+ with default on) or when you type `@browser`.
9. **Why can't a project enable Chrome?** Security: cloned repos shouldn't connect Claude to your browser.
10. **Upload size limit?** 10 MB total per upload.
11. **Why might a GIF be risky to share?** It captures everything visible, including account details.
12. **What blocks browser commands?** JavaScript modal dialogs.
13. **Fix for "Receiving end does not exist"?** `/chrome` → Reconnect extension.
14. **Why "not connected" despite same account?** Extension signed into a different org.
15. **What file lets Chrome talk to Claude Code?** Native messaging host config `com.anthropic.claude_code_browser_extension.json`.

## Flashcards

| Front | Back |
|---|---|
| Launch flag | `claude --chrome` |
| Skip flag | `claude --no-chrome` |
| Control command | `/chrome` |
| VS Code trigger | `@browser` |
| Min extension version | 1.0.36 |
| Unsupported env | WSL |
| Auth needed | `/login` (claude.ai) |
| Upload cap | 10 MB total |
| Refused names | `.env`, `.pem`, `.key`, `.ssh` |
| MCP server name | `claude-in-chrome` |
| List tools | `/mcp` → claude-in-chrome → View tools |
| Ignored project env var | `CLAUDE_CODE_ENABLE_CFC` |
| Blocking policy setting | `deniedMcpServers` |
| Native host file | `com.anthropic.claude_code_browser_extension.json` |
| Windows pipe error | `EADDRINUSE` |
| Bridge host | `bridge.claudeusercontent.com` |
| Check org | `/status` |
| Idle connection fix | Reconnect extension |
| Default-on cost | Higher context use |
| Install prompt options | Install, Not now, Don't ask again |
