# Use Claude Code in VS Code — Study Notes

> **Source:** [Use Claude Code in VS Code – Claude Code Docs](https://code.claude.com/docs/en/vs-code)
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

### What the extension is
The Claude Code extension puts a chat panel next to your files in VS Code. Claude can read, create and edit files and run commands. You can review its plans and edits in the editor. It is the recommended way to use Claude Code in VS Code, and it also works in Cursor and other VS Code-based editors.

### Install
- Install from your editor's marketplace page, or search "Claude Code" in the Extensions view. Other VS Code forks can get it from Open VSX.
- Anthropic publishes to the Visual Studio Marketplace and Open VSX, but notes that marketplaces are third-party software it doesn't audit.

### Prerequisites
- VS Code **1.94.0** or later.
- A paid Claude plan (Pro, Max, Ultra, Team, Enterprise) or a Claude Console account (API billing).
- Bedrock, Google Cloud, Microsoft Foundry or a company gateway each have their own sign-in path.

### First conversation
The extension bundles its own copy of Claude Code, so you only need to sign in. A guided tour is available via **Claude Code: Open Walkthrough** in the Command Palette.
1. Open a file and click the orange starburst Claude icon at the top right of the editor.
2. Sign in: "Claude.ai subscription" or "Anthropic Console", then finish in the browser.
3. Ask a question. By default Claude sees your open file and selection, and can search the project.
4. Ask for an edit (e.g. fix typos). From v2.1.283, new chats start in **auto mode**, so Claude edits without asking. Switch to **Manual** to approve each edit.
- Screenshots reflect the default "New Look" design for fresh installs from v2.1.339.

### Feature areas
Chat (files, models, responses) · control and review edits · sessions and background tasks · connecting tools (MCP, plugins, Chrome) · sign-in and usage.

### Sign in and usage
- **Claude.ai subscription** — paid plans.
- **Anthropic Console** — API billing. Sign-in creates an API key in your Console org.
- **Anthropic Console (no API key)** — if shown, lets you pay for API usage without creating a key.
- If the browser doesn't open, visit the URL shown in the panel and paste the authorization code back in.
- Switching: type `/` and choose **Status**, **Switch account** or **Sign out**. Signing out also clears saved MCP logins and plugin secrets. With a gateway, Sign out (and usually Switch account) is hidden.

### Third-party providers
1. Turn on `claudeCode.disableLoginPrompt`.
2. Follow the Bedrock / Google Cloud Agent Platform / Foundry guide.
3. Put the provider env vars (e.g. `CLAUDE_CODE_USE_FOUNDRY`) in the `env` block of `~/.claude/settings.json` so both extension and CLI see them.
- Features that need a claude.ai account aren't available on these providers.

### Claude apps gateway sign-in (v2.1.316+)
Open sign-in (`/` → **Sign in to Cloud gateway**, or Switch account) → click **Cloud gateway** → check the gateway URL and certificate fingerprint against what your admin published → check that the code in the browser matches the panel. If anything differs, cancel and tell your admin. If you're told the flow must be completed in the terminal, update the extension or run `/login` in the CLI.

### Usage
`/usage` shows plan-limit bars for subscription users, and session cost and tokens for API-key or provider users.

### Next steps
Guide to using the extension, troubleshooting, settings and shortcuts, extension vs CLI, disable or uninstall, security.

*Source note:* the page has a few broken sentences where links were stripped (e.g. "After you install the extension," just stops). This looks like a rendering artifact, not missing steps.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Code extension | VS Code add-on giving a Claude chat panel beside files | Claude moves into your notebook |
| 2 | Chat panel | The conversation UI inside the editor | The talking window |
| 3 | Claude icon | Orange starburst at the editor's top right that opens the panel | The doorbell to call Claude |
| 4 | Cursor / VS Code forks | Other editors built on VS Code that can run the extension | Cousins of VS Code |
| 5 | Visual Studio Marketplace | Microsoft's extension store | The main toy shop |
| 6 | Open VSX Registry | Open extension registry used by forks | The other toy shop |
| 7 | VS Code 1.94.0 | Minimum editor version | You must be this tall to ride |
| 8 | Bundled Claude Code | Extension ships its own copy of the engine | Batteries included |
| 9 | Open Walkthrough | Guided tour command | A tour guide |
| 10 | Default context | Open file and selection are sent automatically | Claude peeks at the page you're on |
| 11 | Auto mode | Default from v2.1.283; edits happen without asking | Claude just does it |
| 12 | Manual mode | Claude asks before each edit | "May I?" every time |
| 13 | New Look | Newer chat-panel design setting | A fresh coat of paint |
| 14 | Claude.ai subscription sign-in | Login using a paid Claude plan | Using your membership card |
| 15 | Anthropic Console sign-in | Login with API billing; creates an API key | Pay-as-you-go card |
| 16 | Console (no API key) | API billing without a key being created | Paying without a spare key |
| 17 | Authorization code | Code pasted back if the browser doesn't open | A secret handshake |
| 18 | Status / Switch account / Sign out | `/` menu account entries | Who am I, swap me, log me out |
| 19 | Sign-out side effect | Clears MCP server logins and plugin secrets | Leaving empties your pockets |
| 20 | `claudeCode.disableLoginPrompt` | Hides the sign-in screen for provider setups | Skip the front desk |
| 21 | `env` block in `~/.claude/settings.json` | Shared env vars for extension and CLI | One shelf both helpers read |
| 22 | `CLAUDE_CODE_USE_FOUNDRY` | Example provider env var | A switch for the Foundry road |
| 23 | Claude apps gateway | Org-run gateway you sign in through (v2.1.316+) | The company's own gate |
| 24 | Certificate fingerprint | Identity check for the gateway | Checking the guard's badge |
| 25 | `/usage` | Shows plan limits or session cost/tokens | The fuel gauge |
| 26 | Third-party provider limits | claude.ai-only features unavailable | Some rides need a park pass |

## Frameworks and mental models

**1. First-run path**
```
Install → open a file → click starburst → sign in → ask → ask for an edit
```

**2. Which sign-in?**

| You have | Choose |
|---|---|
| Pro/Max/Ultra/Team/Enterprise | Claude.ai subscription |
| Console account, API billing | Anthropic Console |
| Bedrock / Google Cloud / Foundry | disableLoginPrompt + env vars |
| Company gateway | Cloud gateway button |

**3. Gateway trust checklist**

| Check | If it doesn't match |
|---|---|
| Gateway URL | Cancel, tell your admin |
| Cert fingerprint | Cancel, tell your admin |
| Browser code = panel code | Close page, tell your admin |

**4. What `/usage` shows**

| Sign-in | View |
|---|---|
| Subscription | Plan-limit bars and breakdown |
| API key / provider | Session cost and tokens |

**5. Edit-control dial**
```
Auto (no asking, default) <──────> Manual (ask every edit)
```

## Short quotes
1. "Extension marketplaces are third-party software, which Anthropic doesn't endorse, maintain, or audit." — *Install the VS Code extension*
2. "The VS Code extension includes its own copy of Claude Code for the chat panel" — *Start your first conversation*
3. "By default, Claude Code connects directly to Anthropic's API." — *Use third-party providers*

## Q&A
1. **Minimum VS Code version?** 1.94.0.
2. **Which plans work?** Pro, Max, Ultra, Team, Enterprise, or a Console account with API billing.
3. **Do I need the CLI installed separately for the chat panel?** No, the extension bundles its own copy.
4. **How do I open the chat panel?** Open a file and click the orange starburst icon at the top right.
5. **What does Claude see by default?** The open file and your selected text. It can also search the project.
6. **Why did Claude edit without asking?** From v2.1.283, chats start in auto mode. Switch to Manual to approve each edit.
7. **What happens on Console sign-in?** An API key is created in your Console org (unless you use the no-API-key option).
8. **Browser didn't open during login?** Go to the URL shown, then paste the authorization code into VS Code.
9. **What else is lost when signing out?** Saved MCP server logins and plugin secrets.
10. **How do I set up Bedrock/Foundry?** Turn on `disableLoginPrompt`, follow the provider guide, and put the env vars in `~/.claude/settings.json` `env`.
11. **Why put env vars in settings.json?** So the extension and the CLI both get them.
12. **What should you verify on gateway sign-in?** The URL, the certificate fingerprint, and the matching browser code.
13. **Gateway says to complete in the terminal?** Update the extension, or run `/login` from the CLI.
14. **How do I check usage?** Type `/usage`.
15. **Where's a guided tour?** Command Palette → Claude Code: Open Walkthrough.

## Flashcards

| Front | Back |
|---|---|
| Min VS Code version | 1.94.0 |
| Claude icon look | Orange starburst, top right of editor |
| Guided tour command | Claude Code: Open Walkthrough |
| Default mode since v2.1.283 | Auto |
| Mode to approve each edit | Manual |
| Registries Anthropic publishes to | VS Marketplace, Open VSX |
| Setting to hide login for providers | `claudeCode.disableLoginPrompt` |
| Where provider env vars go | `env` in `~/.claude/settings.json` |
| Example provider env var | `CLAUDE_CODE_USE_FOUNDRY` |
| Gateway sign-in min version | v2.1.316 |
| Account menu entries | Status, Switch account, Sign out |
| Sign-out also clears | MCP logins, plugin secrets |
| Command for usage | `/usage` |
| Console sign-in creates | An API key |
| Default design for new installs (v2.1.339) | New Look |
| Gateway identity checks | URL + certificate fingerprint + code |
