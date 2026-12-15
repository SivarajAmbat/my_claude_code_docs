# JetBrains IDEs — Study Notes

> **Source:** [JetBrains IDEs – Claude Code Docs](https://code.claude.com/docs/en/jetbrains)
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

### What the plugin does
A dedicated JetBrains plugin links Claude Code to IntelliJ IDEA, PyCharm, Android Studio, WebStorm, PhpStorm, GoLand and most other JetBrains IDEs. It gives you IDE diffs, automatic selection context and access to IDE diagnostics.

### Features
- **Quick launch:** `Cmd+Esc` (Mac) / `Ctrl+Esc` (Win/Linux), or the Claude Code button.
- **Diff viewing:** changes open in the IDE diff viewer. You can switch this with the *Diff tool* option in `/config`.
- **Selection context:** the current selection or tab is shared automatically. Read deny rules block sharing for files that match them.
- **File references:** `Cmd+Option+K` / `Alt+Ctrl+K` inserts references like `@src/auth.ts#L1-99`.
- **Diagnostics:** Claude can call `getDiagnostics` to read lint and syntax errors. It doesn't poll for them after each edit on its own.

### Installation
The plugin doesn't ship its own CLI. It runs `claude` in the IDE's integrated terminal, so you have to install the CLI separately. If `claude` isn't on PATH you'll see a "Cannot launch Claude Code" notice, and you can set the full path in the plugin settings. Any paid Claude plan (Pro, Max, Ultra, Team, Enterprise) or a Console account works. No API key is needed.

### Usage
- Run `claude` in the IDE terminal and every integration feature turns on.
- From an external terminal, run `/ide` to connect. You'll see a message like "Connected to IntelliJ IDEA". Start from the project root so Claude sees the same files as the IDE.

### Configuration
- **Claude Code side:** in `/config`, set *Diff tool* to `auto` (IDE) or `terminal`. This entry only shows up while Claude Code is connected to the IDE.
- **Plugin side** (Settings → Tools → Claude Code [Beta]): a custom Claude command (e.g. `/usr/local/bin/claude` or `npx @anthropic-ai/claude-code`), an option to suppress "not found" notices, Option+Enter for multi-line prompts (macOS only), and automatic plugin updates (applied on restart).
- **WSL:** set the command to `wsl -d Ubuntu -- bash -lic "claude"`, using your own distro name.
- **ESC not interrupting:** in Settings → Tools → Terminal, either untick "Move focus to the editor with Escape" or delete the "Switch focus to Editor" keybinding.

### Special configurations
- **Remote Development:** install the plugin on the remote host via Plugin (Host), not on your local client.
- **WSL2 "No available IDEs detected":** usually caused by NAT networking or Windows Firewall. WSL1 isn't affected. The recommended fix is a firewall rule that allows your WSL subnet: run `hostname -I`, turn the address into an x.y.0.0/16 subnet, then add an inbound rule with `New-NetFirewallRule`. The alternative is `networkingMode=mirrored` in `.wslconfig` (Windows 11 22H2+ only), followed by `wsl --shutdown`.

### Troubleshooting
- **Plugin not working:** run from the project root, check the plugin is enabled, restart the IDE fully (possibly more than once), and on remote setups install it on the host.
- **IDE not detected:** check the plugin is installed and enabled, restart, and make sure you launched from the integrated terminal if you expected an automatic connection.
- **Command not found:** run `claude --version`, set the command path, or use the WSL command format.

### Security considerations
In `acceptEdits` mode, Claude could edit IDE config files that the IDE runs automatically. That could get around the Bash permission prompts. The advice: prefer Manual mode for edits (both acceptEdits and auto approve in-directory edits, except in protected paths), use only trusted prompts, and know which files Claude can change.

### Built-in IDE MCP server
- The plugin runs a hidden local MCP server named `ide`. It doesn't appear in `/mcp`, but it matters if your org allowlists MCP tools.
- Each prompt includes the selection and the active file path, shown as "⧉ Selected N lines from <file>". A deny rule (e.g. for `.env`) blocks both.
- **Transport:** an ephemeral OS-assigned port, unencrypted `ws://` on loopback. A fresh token is stored in `~/.claude/ide/<port>.lock` (or under `$CLAUDE_CONFIG_DIR/ide/`) and sent as the `X-Claude-Code-Ide-Authorization` header.
- **Only one tool reaches the model:** `mcp__ide__getDiagnostics`, which is read-only and covers one file per call. There is no code-execution tool.
- **Network binding:** 127.0.0.1 by default. The advanced option "Accept connections from all network interfaces" exposes the server to the LAN, for WSL2 NAT or remote setups.

> ⚠️ **Source inconsistency:** the Features list says the diagnostics tool is `getDiagnostics`, while the MCP section names it `mcp__ide__getDiagnostics`. These are probably the short and fully qualified (hook-visible) names of the same tool. Parts of the fetched page also had missing link text (e.g. "set the full path in the plugin's ."), so some cross-references weren't readable.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | JetBrains plugin | Bridge between the Claude Code CLI and JetBrains IDEs | A cable joining Claude to your coding app |
| 2 | Supported IDEs | IntelliJ, PyCharm, Android Studio, WebStorm, PhpStorm, GoLand, etc. | Lots of sibling apps that all fit the same plug |
| 3 | Quick launch | `Cmd/Ctrl+Esc` opens Claude Code | A magic button to call Claude |
| 4 | IDE diff viewer | Shows proposed changes side by side in the IDE | Before-and-after pictures |
| 5 | Diff tool setting | `/config` option: `auto` or `terminal` | Choosing where to see the pictures |
| 6 | Selection context | Selected code or the active tab is sent with each prompt | Pointing at the part you mean |
| 7 | File reference shortcut | `Cmd+Option+K` / `Alt+Ctrl+K` inserts `@file#Lx-y` | A sticky note pointing to lines |
| 8 | Diagnostics sharing | Claude reads lint and syntax errors on request | Claude peeks at the red squiggles |
| 9 | Separate CLI | The plugin needs `claude` installed and on PATH | The remote needs batteries bought separately |
| 10 | "Cannot launch Claude Code" | Notice shown when `claude` can't be found | "I can't find Claude!" |
| 11 | `/ide` | Connects an external-terminal session to the IDE | Phoning the IDE to link up |
| 12 | Project root | Start directory, so Claude and the IDE see the same files | Standing in the same room |
| 13 | Claude command setting | Custom path or command used to launch Claude | Telling the plugin where Claude lives |
| 14 | Option+Enter multi-line | macOS option for multi-line prompts | A key for a new line without sending |
| 15 | ESC keybinding fix | Stop the terminal's Escape from moving focus to the editor | Making the stop button work again |
| 16 | Remote Development | Plugin must be installed on the remote host | Put the plug where the computer really is |
| 17 | WSL command | `wsl -d <distro> -- bash -lic "claude"` | Knocking on Linux's door from Windows |
| 18 | WSL2 NAT issue | Network isolation blocks IDE detection | A wall between two houses |
| 19 | Firewall rule | Allow the WSL subnet inbound via `New-NetFirewallRule` | Putting a gate in the wall |
| 20 | Mirrored networking | `networkingMode=mirrored`, Windows 11 22H2+ | Making both houses share one yard |
| 21 | acceptEdits risk | Auto-approved edits could change auto-run IDE configs | Letting someone rewrite the house rules unchecked |
| 22 | Manual mode | Approve each edit yourself | Saying "ask me first" |
| 23 | `ide` MCP server | Hidden local server the plugin runs | A secret phone line |
| 24 | Lock file | `~/.claude/ide/<port>.lock` holds the auth token | The password kept in a drawer |
| 25 | Auth header | `X-Claude-Code-Ide-Authorization` | Saying the password at the door |
| 26 | Ephemeral port | Random port, not configurable | A new door number every day |
| 27 | `mcp__ide__getDiagnostics` | The only model-visible tool; read-only, one file per call | Claude can look, not touch |
| 28 | Deny rule | Blocks selection and open-file context for matching paths | A "private" sign on a drawer |
| 29 | Listening interface | Loopback by default; can be opened to all interfaces | Talking quietly vs. over a loudspeaker |

## Frameworks and mental models

**1. Two parts to install**
```
JetBrains plugin  ──runs──>  claude CLI (on PATH)  ──connects via──>  ide MCP server
```

**2. How to connect**

| Where you start `claude` | What to do |
|---|---|
| IDE integrated terminal | Nothing. It connects automatically |
| External terminal | Run `/ide` |

**3. Where to change settings**

| Want to change | Where |
|---|---|
| Diff location | `/config` → Diff tool |
| Launch command / WSL | Plugin settings → Claude command |
| ESC behavior | Settings → Tools → Terminal |
| LAN exposure | Plugin → Networking (Advanced) |

**4. WSL2 "No IDEs" decision**
```
Windows 11 22H2+? ── yes ──> firewall rule (recommended) OR mirrored networking
        └─ no ──> firewall rule only
```

**5. Troubleshooting ladder:** installed? → enabled? → project root? → full restart → remote host? → WSL networking.

**6. Security posture**

| Mode | Risk in a JetBrains IDE |
|---|---|
| Manual | Lowest. You review every edit |
| acceptEdits / auto | Edits to auto-run IDE configs could get around Bash prompts |

## Short quotes
1. "It does not bundle its own copy of the CLI" — *Installation*
2. "The JetBrains plugin does not expose a code-execution tool to the model." — *Built-in IDE MCP server*
3. "the port is not configurable" — *Built-in IDE MCP server*
4. "WSL1 uses the host's network directly and isn't affected." — *WSL configuration*

## Q&A
1. **Does the plugin include the CLI?** No. You install `claude` separately and it has to be on PATH (or set in the plugin settings).
2. **How do you connect from an external terminal?** Run `claude`, then `/ide`.
3. **Why might the Diff tool option be missing from `/config`?** It only shows up while Claude Code is connected to the IDE.
4. **What are the Diff tool values?** `auto` (IDE viewer) or `terminal`.
5. **What's the shortcut for inserting a file reference?** `Cmd+Option+K` on Mac, `Alt+Ctrl+K` on Windows/Linux.
6. **Does Claude check diagnostics automatically after each edit?** No. It calls the diagnostics tool when it decides to.
7. **Where does the plugin go in Remote Development?** On the remote host, via Plugin (Host).
8. **What usually causes "No available IDEs detected" on WSL2?** NAT networking or Windows Firewall.
9. **What's the recommended WSL2 fix?** An inbound firewall rule that allows your WSL /16 subnet.
10. **What's needed for mirrored networking?** Windows 11 22H2+, `networkingMode=mirrored` in `.wslconfig`, then `wsl --shutdown`.
11. **What should you do if ESC doesn't interrupt Claude?** Disable "Move focus to the editor with Escape" or remove the "Switch focus to Editor" keybinding.
12. **Why is acceptEdits riskier in JetBrains?** Claude could edit IDE config files that run automatically, which gets around Bash prompts.
13. **How do you keep `.env` content from reaching Claude?** Add a read deny rule for it.
14. **Where is the IDE auth token stored?** `~/.claude/ide/<port>.lock`, or `$CLAUDE_CONFIG_DIR/ide/` if that's set.
15. **Why is the `ws://` transport left unencrypted?** On loopback, a local attacker could read the token from the lock file anyway, so TLS wouldn't add protection.
16. **When would you enable "Accept connections from all network interfaces"?** When the CLI can't reach the IDE over loopback (WSL2 NAT, remote IDE).

## Flashcards

| Front | Back |
|---|---|
| Quick launch shortcut | `Cmd+Esc` / `Ctrl+Esc` |
| File reference shortcut | `Cmd+Option+K` / `Alt+Ctrl+K` |
| Connect from an outside terminal | `/ide` |
| Diff tool values | `auto` or `terminal` |
| Plugin settings path | Settings → Tools → Claude Code [Beta] |
| WSL Claude command | `wsl -d <distro> -- bash -lic "claude"` |
| Remote dev install location | Remote host (Plugin (Host)) |
| WSL2 detection blocker | NAT networking / Windows Firewall |
| Find WSL IP | `hostname -I` |
| Mirrored mode setting | `networkingMode=mirrored` in `.wslconfig` |
| Mirrored mode needs | Windows 11 22H2+ |
| Restart WSL | `wsl --shutdown` |
| Hidden MCP server name | `ide` |
| Only model-visible IDE tool | `mcp__ide__getDiagnostics` (read-only) |
| Lock file location | `~/.claude/ide/<port>.lock` |
| Auth header | `X-Claude-Code-Ide-Authorization` |
| Default bind address | 127.0.0.1 |
| Safest edit mode in JetBrains | Manual |
| Missing CLI notice | "Cannot launch Claude Code" |
| Plans supported | Pro, Max, Ultra, Team, Enterprise, Console |
