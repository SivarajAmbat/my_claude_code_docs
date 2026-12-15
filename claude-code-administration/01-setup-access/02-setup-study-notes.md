# Set up Claude Code — Study Notes

> **Source:** [Set up Claude Code – Claude Code Docs](https://code.claude.com/docs/en/setup)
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

### System requirements
- OS: macOS 13+, Windows 10 1809+ / Server 2019+, Ubuntu 20.04+, Debian 10+, Alpine 3.19+.
- 4 GB+ RAM, x64 or ARM64; internet required; Bash, Zsh, PowerShell or CMD; supported country.
- ripgrep is normally bundled. Git is optional, but `claude plugin eval` and uploading a local repo to a cloud session need git 2.31+.

### Install Claude Code
- **Native (recommended, auto-updates):** `curl -fsSL https://claude.ai/install.sh | bash` (macOS/Linux/WSL), `irm https://claude.ai/install.ps1 | iex` (PowerShell), or the `install.cmd` download for CMD.
- The installer shows no progress. Open a new terminal and run `claude --version`.
- "Not found" → PATH problem. `&&` error → you're in PowerShell; `irm` not recognized → you're in CMD.
- **Homebrew:** `claude-code` (stable, ~1 week behind) or `claude-code@latest`. Manual `brew upgrade`.
- **WinGet:** `winget install Anthropic.ClaudeCode`; manual `winget upgrade`.
- Also apt/dnf/apk. Start with `claude` in your project. A Desktop app exists for non-terminal users.

### Set up on Windows
| Option | Sandboxing | Use when |
|---|---|---|
| Native | No | Windows-native projects |
| WSL 2 | Yes | Linux toolchains / sandboxing |
| WSL 1 | No | WSL 2 not available |

Native: no Admin needed. Without Git for Windows, Claude uses the PowerShell tool; with it, Git Bash (path override: `CLAUDE_CODE_GIT_BASH_PATH`). With Git installed, the PowerShell tool is also on by default for claude.ai/Console accounts; cloud-provider sessions opt in with `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`. WSL: install and run inside the WSL terminal.

### Alpine / musl
Needs extra packages (bash, curl and runtime libs) — e.g. `apk add bash curl`. *(Flag: the fetched text dropped the names of some required libraries; check the source.)*

### Verify
`claude --version` prints e.g. `2.1.211 (Claude Code)`. `claude doctor` gives read-only diagnostics: install health, settings validation, warnings and fixes.

### Authenticate
Needs Pro, Max, Ultra, Team, Enterprise or Console (free plan excluded), or a third-party provider. Run `claude` and follow the browser. An approved `ANTHROPIC_API_KEY` skips login.

### Updates
- Native: background checks at startup and periodically; applied next launch. `claude doctor` shows the last attempt.
- Package managers: manual by default. `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1` lets Claude run Homebrew/WinGet upgrades (WinGet may fail while running due to file lock). apt/dnf/apk stay manual (need root). Notices can arrive before packages publish. `brew cleanup` frees space.
- **Custom launchers:** `~/.local/bin/claude` is normally a symlink into `~/.local/share/claude/versions/`. Replace it with your own script and it survives updates, but all versions are kept. Restore with `ln -sfn ~/.local/share/claude/versions/VERSION ~/.local/bin/claude`.
- **Release channel:** `autoUpdatesChannel` = `"latest"` (default) or `"stable"`. Switching to stable can *downgrade* — avoid with `minimumVersion`. New models may need latest. Homebrew picks channel by cask; Linux repos by repo URL.
- **Pin minimum:** set `minimumVersion` to your current version together with stable (or via `/config`; switching back to latest clears it).
- **Org limits:** managed `minimumVersion` can't be overridden; `requiredMinimumVersion` refuses startup outside range.
- **Disable:** `DISABLE_AUTOUPDATER=1` stops only background checks; `DISABLE_UPDATES` blocks all paths including `claude update`.
- **Manual:** `claude update`.

### Advanced installation
- Specific version or channel: pass `stable` or e.g. `2.1.89` to the installer script.
- **Linux repos** (signed, stable/latest): apt with key at `/etc/apt/keyrings/claude-code.asc`; dnf via `/etc/yum.repos.d/claude-code.repo`; apk with an RSA public key. Key fingerprint ends `…BAA929FF1A7ECACE`. Upgrades via system tools.
- **npm:** `npm install -g @anthropic-ai/claude-code@latest`; never sudo; installs the same native binary via per-platform optional deps; upgrade with install @latest, not `npm update -g`. Special handling for npm 12.
- **Network storage:** sessions read the binary continually → deletion mid-session crashes ("Bus error"). Install locally, keep versions side by side, delete only when no machine uses them, set `DISABLE_UPDATES`. Native installer keeps only the two newest versions plus active ones.
- **Integrity:** each release has a GPG-signed `manifest.json` with SHA256 checksums (signatures from 2.1.89). macOS binaries signed + notarized; Windows Authenticode signed; Linux relies on manifest or repo signatures.

*Flag:* the platform list for npm in the fetched text omits `linux-x64` and `win32-x64`, which seems odd — verify on the source.

### Uninstall
Per method: delete `~/.local/bin/claude` and `~/.local/share/claude` (native); `brew uninstall --cask`; `winget uninstall`; package remove + repo files; `npm uninstall -g`. Config removal (`~/.claude`, `~/.claude.json`, project `.claude`, `.mcp.json`) wipes settings and history; IDE plugins and Desktop recreate `~/.claude` unless removed first.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Native installer | Official script; auto-updates | A toy that fixes itself |
| 2 | `claude --version` | Prints installed version | "What's your age?" |
| 3 | `claude doctor` | Read-only diagnostics | A check-up at the doctor |
| 4 | PATH | Folders searched for commands | The computer's map |
| 5 | PowerShell vs CMD | Two Windows shells with different syntax | Two languages; use the right one |
| 6 | Git for Windows | Provides Git Bash for the Bash tool | A Bash translator |
| 7 | PowerShell tool | Shell tool for Windows commands | Claude speaking Windows |
| 8 | `CLAUDE_CODE_GIT_BASH_PATH` | Points to bash.exe | Telling Claude where Bash lives |
| 9 | WSL 2 | Linux VM on Windows; supports sandboxing | A Linux room in a Windows house |
| 10 | musl/Alpine | Minimal Linux needing extra packages | A tiny house that needs extra furniture |
| 11 | Auto-update | Background download, applied on restart | New toy appears after a nap |
| 12 | `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` | Lets Claude run brew/winget upgrades | Asking Claude to go shopping |
| 13 | Custom launcher | Your own script at `~/.local/bin/claude` | Your own front door |
| 14 | `autoUpdatesChannel` | latest vs stable | Fresh bread vs day-old tested bread |
| 15 | Stable channel | ~1 week old, skips bad releases | Waiting to see if it breaks |
| 16 | `minimumVersion` | Refuses installs below a version | "No going backwards" |
| 17 | `requiredMinimumVersion` | Managed; refuses to start out of range | Bouncer at the door |
| 18 | `DISABLE_AUTOUPDATER` | Stops background updates only | Turn off the alarm, keep the button |
| 19 | `DISABLE_UPDATES` | Blocks all update paths | Lock the toy box |
| 20 | `claude update` | Update now | "Get the new one now" |
| 21 | Signed apt/dnf/apk repos | System package repos with GPG key | A trusted shop with a seal |
| 22 | npm install | Global package delivering native binary | Same toy, different box |
| 23 | Optional dependencies | Per-platform binary packages | Picking the right-size shoe |
| 24 | Network storage risk | Deleting binary crashes sessions | Pulling the chair while someone sits |
| 25 | Signed manifest | GPG-signed SHA256 list | A sealed list of fingerprints |
| 26 | Code signing | macOS notarization, Windows Authenticode | A brand stamp on the box |
| 27 | `~/.claude` | User settings and state directory | Claude's backpack |
| 28 | `.mcp.json` | Project MCP config | List of borrowed toys |

## Frameworks and mental models

**1. Pick an install method**
```
Want auto-updates? ─ yes → Native installer
   no → macOS: Homebrew (stable / @latest)
        Windows: WinGet
        Linux: apt / dnf / apk
        Already Node-based: npm (no sudo)
```

**2. Which Windows shell am I in?**

| Prompt | Shell | Command |
|---|---|---|
| `PS C:\>` | PowerShell | `irm … \| iex` |
| `C:\>` | CMD | `curl … install.cmd` |

**3. Update control ladder**

| Want | Use |
|---|---|
| Delay a week | `autoUpdatesChannel: "stable"` |
| No downgrade | + `minimumVersion` |
| No background updates | `DISABLE_AUTOUPDATER=1` |
| No updates at all | `DISABLE_UPDATES` |
| Org-wide start gate | `requiredMinimumVersion` / `requiredMaximumVersion` |

**4. Verify chain of trust**
```
Import GPG key → check fingerprint → fetch manifest + .sig → gpg --verify → sha256 the binary
```

**5. Network storage rules**
Local disk · side-by-side versions · delete only when unused everywhere · `DISABLE_UPDATES`.

**6. Install → verify → auth**
```
install → new terminal → claude --version → claude doctor → claude (login)
```

## Short quotes
1. "Native installations automatically update in the background" — *Install Claude Code*
2. "The free claude.ai plan does not include Claude Code access." — *Authenticate*
3. "Do NOT use sudo npm install -g" — *Install with npm*
4. "Manifest signatures are available for releases from 2.1.89 onward." — *Binary integrity*

## Q&A
1. **Minimum macOS?** 13.0.
2. **Minimum RAM?** 4 GB.
3. **Git version needed for cloud upload?** 2.31+.
4. **What does `&&` not a valid separator mean?** You're in PowerShell, not CMD.
5. **What happens without Git for Windows?** Claude uses the PowerShell tool.
6. **Which Windows option supports sandboxing?** WSL 2.
7. **What does `claude doctor` do?** Read-only install/settings diagnostics.
8. **When do updates take effect?** Next launch.
9. **Why might switching to stable downgrade you?** Stable is older; set `minimumVersion`.
10. **Difference between `DISABLE_AUTOUPDATER` and `DISABLE_UPDATES`?** First stops background only; second blocks manual too.
11. **Why avoid `npm update -g`?** It honours the old semver range.
12. **Why not sudo npm?** Self-updates run without sudo, plus security risks.
13. **What's a "Bus error" on Linux here?** The binary vanished mid-session (network storage).
14. **How many old versions does the native installer keep?** Two newest plus active ones.
15. **How are Linux binaries verified?** Signed manifest or repo signatures.
16. **How do you restore the managed launcher?** Symlink with `ln -sfn` to a version, then `claude doctor`.
17. **What's lost when removing `~/.claude`?** Settings, allowed tools, MCP configs, history.

## Flashcards

| Front | Back |
|---|---|
| macOS/Linux install | `curl -fsSL https://claude.ai/install.sh \| bash` |
| PowerShell install | `irm https://claude.ai/install.ps1 \| iex` |
| WinGet ID | `Anthropic.ClaudeCode` |
| Homebrew stable cask | `claude-code` |
| Homebrew latest cask | `claude-code@latest` |
| npm package | `@anthropic-ai/claude-code` |
| Diagnostics | `claude doctor` |
| Manual update | `claude update` |
| Channel setting | `autoUpdatesChannel` |
| Default channel | `latest` |
| Floor setting | `minimumVersion` |
| Stop background updates | `DISABLE_AUTOUPDATER=1` |
| Block all updates | `DISABLE_UPDATES` |
| Let Claude run brew/winget | `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1` |
| Git Bash override | `CLAUDE_CODE_GIT_BASH_PATH` |
| Launcher path | `~/.local/bin/claude` |
| Versions dir | `~/.local/share/claude/versions/` |
| apt key path | `/etc/apt/keyrings/claude-code.asc` |
| Key fingerprint tail | `…BAA9 29FF 1A7E CACE` |
| Install specific version | `… \| bash -s 2.1.89` |
| Alpine prereqs | `apk add bash curl` |
| Windows sig check | `Get-AuthenticodeSignature` |
| macOS sig check | `codesign --verify` |
| User config | `~/.claude`, `~/.claude.json` |
