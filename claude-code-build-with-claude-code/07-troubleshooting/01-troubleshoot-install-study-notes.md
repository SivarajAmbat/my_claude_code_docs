# Troubleshoot Installation and Login — Study Notes

> **Source:** [Troubleshoot installation and login – Claude Code Docs](https://code.claude.com/docs/en/troubleshoot-install)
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

### Scope
This page is for failed installs and sign-in problems. Runtime issues go to the Troubleshooting page; settings/hooks issues go to Debug your configuration. It opens with a long error→fix lookup table (paraphrased in Frameworks below). If you'd rather avoid the terminal, the Desktop app installs graphically (Linux via apt).

### Diagnostic checks
- **Network:** `curl -sI https://downloads.claude.ai/claude-code-releases/latest` (use `curl.exe` in PowerShell, since `curl` there is an alias for `Invoke-WebRequest`). 200 = reachable; 403 = proxy/filter or unsupported region; 5xx = temporary. No output / can't resolve → firewall, regional block, or TLS. Behind a proxy set `HTTP_PROXY` and `HTTPS_PROXY` before installing.
- **PATH:** installer puts the binary at `~/.local/bin/claude` (Windows `%USERPROFILE%\.local\bin\claude.exe`) and prints a "not in your PATH" setup note but doesn't edit PATH. The VS Code extension bundles a private CLI and doesn't add it to PATH. Check the file exists, check PATH, then append an `export PATH="$HOME/.local/bin:$PATH"` line to `~/.zshrc` (macOS zsh), `~/.bashrc` (Linux bash) or `~/.bash_profile` (macOS bash login shell — or existing `~/.bash_login`/`~/.profile`). Windows: add to User PATH via `[Environment]::SetEnvironmentVariable` or System Settings. Still missing? Old terminal window, editor-inherited PATH, line not saved (`grep`), or wrong shell's file (`echo $0`).
- **Conflicting installs:** `which -a claude` / `where.exe claude`. Possible sources: native (`~/.local/bin/claude`, symlink into `~/.local/share/claude/versions/`), legacy local npm (`~/.claude/local/`), global npm, Homebrew, WinGet. Keep one — native recommended — and remove others (`npm uninstall -g @anthropic-ai/claude-code`, `rm -rf ~/.claude/local`, `brew uninstall --cask claude-code`, `winget uninstall Anthropic.ClaudeCode`).
- **Directory permissions (macOS/Linux):** install writes to `~/.claude/downloads/`, `~/.local/bin/`, `~/.local/share/claude/`, `~/.local/state/claude/`, `~/.cache/claude/`, `~/.claude.json` (XDG vars and `CLAUDE_CONFIG_DIR` relocate these). Test writability in a loop; fix with `sudo chown`.
- **Binary works?** `ls -la "$(command -v claude)"`, on Linux `ldd ... | grep "not found"`, then `claude --version`.

### Common installation issues
- **Script returns HTML:** bash `syntax error near unexpected token '<'`, PowerShell parse errors quoting HTML/CSS, `System.Xml.XmlDocument` not recognized, CMD `< was unexpected`, or bare curl 403. The URL served a page instead of the script — maybe "App unavailable in region". Retry later or use Homebrew/WinGet (but network checks first for a 403).
- **command not found after install:** fix PATH; on Windows right after an update, restore `claude.exe`.
- **permission denied writing rc file:** `ls -l ~/.zshrc`; if owner is root, `sudo chown $(whoami)`; if you, `chmod u+w`.
- **curl (23)/(56):** bash didn't get the whole script (56 = download interrupted, 23 = pipe write failed). Check network, retry.
- **Homebrew:** "No Cask with this name" → `brew update`. `claude-code` is stable (~1 week behind); `claude-code@latest` is newest. Upgrade the cask you actually have (`brew list --cask | grep claude-code`).
- **TLS/SSL:** update CA certs (`ca-certificates` on Debian/Ubuntu; macOS updates via OS), enable TLS 1.2 in PowerShell 5.1, and for TLS-inspecting proxies set `CURL_CA_BUNDLE` and `NODE_EXTRA_CA_CERTS` to the corporate PEM (Windows PowerShell installer uses the Windows cert store). Revocation errors `CRYPT_E_NO_REVOCATION_CHECK`/`CRYPT_E_REVOCATION_OFFLINE`: add `--ssl-revoke-best-effort` to the CMD curl, or use the PowerShell installer or WinGet.
- **Failed to fetch version:** cert error → TLS steps; otherwise network.
- **Download dropped / timed out:** up to 3 attempts for drops/stalls/checksum failures; HTTP errors aren't retried; a 10-minute total deadline isn't retried. Rerun `claude update`, set proxy, ask network team to allow `downloads.claude.ai`, run `claude doctor`.
- **Release verification failed:** nothing installed, old version still works. `sidecar_fetch_*` reason → rerun; others → try later; repeated → file an issue.
- **Red "Auto-update failed" footer:** harmless; run `claude update` in a shell to see the real cause.
- **Wrong Windows command:** `irm` not recognized → you're in CMD (open PowerShell or use the CMD installer); `&&` not valid → PowerShell running the CMD command; `fsSL` parameter / `bash` not recognized → macOS/Linux command on Windows; script text printed → you ran only the download half.
- **Scripts disabled (npm on Windows):** execution policy blocks `npm.ps1`/`claude.ps1`. Use `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, call the `.cmd` shims, or use the PowerShell installer.
- **File in use on Windows:** close other installers / wait for antivirus, delete `%USERPROFILE%\.claude\downloads`, rerun.
- **claude.exe missing after update:** rename newest `claude.exe.old.<timestamp>` back to `claude.exe`, or reinstall.
- **Killed on low-memory Linux:** OOM killer, exit 137. Install needs ~512 MB free; running needs ≥4 GB RAM. Add a 2 GB swap file, close processes, or use a bigger instance.
- **Docker hang:** set `WORKDIR /tmp` before installing; give Docker Desktop more memory.
- **Raw mode not supported:** older versions showed a managed-settings approval dialog during piped install; v2.1.246+ defers it (unless forced refresh like `forceRemoteSettingsRefresh`). Rerun the installer.
- **`claude update`/`doctor` hangs:** a directory sits at a shell-config path (pre-v2.1.214). Find with `ls -ld`, move it aside, update by rerunning installer.
- **Claude Desktop hijacks `claude` on Windows:** older Desktop registered `Claude.exe` in WindowsApps; update Desktop.
- **Needs Git for Windows or PowerShell:** neither shell found. Add PowerShell's default folder to PATH or install Git ("Add to PATH"). Detection order: default Git folders, then `git` on PATH (skipping ones inside the launch folder under `node_modules`/venv paths). Override with `CLAUDE_CODE_GIT_BASH_PATH` — file must be named `bash.exe`; endpoint security may block it.
- **32-bit Windows:** you opened "Windows PowerShell (x86)"; check `[Environment]::Is64BitOperatingSystem`.
- **musl/glibc mismatch:** check `ldd --version`; reinstall the right variant (manifest available per version).
- **Illegal instruction:** wrong architecture (`uname -m`) or CPU lacks AVX (pre-2013 CPUs, some VMs). No native workaround; alternative installers use the same binary.
- **dyld errors on macOS:** macOS older than 13.0; update macOS.
- **Bus error / Bun crash mid-session:** executable became unreadable (e.g. network storage); start new session.
- **WSL1 Exec format error:** convert to WSL2 (`wsl --set-version <Distro> 2`) or run via the dynamic linker wrapper function.
- **npm in WSL:** `npm config set os linux`; avoid Windows Node (`/mnt/c/` paths); load nvm in shell rc; don't disable Windows PATH import.
- **Native binary not installed (npm):** binary comes as an optional per-platform dependency placed by postinstall. Causes: npm 12 skips scripts, optional deps disabled, scripts ignored (run `install.cjs` or `cli-wrapper.cjs`), unsupported platform (8 supported targets), mirror missing platform packages.
- **npm 12 fix:** update to 12.1+, add Claude Code to `allow-scripts` (`npm config set "allow-scripts=@anthropic-ai/claude-code" --location=user`, preserving existing entries), reinstall; on EACCES switch to native installer.
- **ENOTEMPTY:** delete the named package dir plus leftover `.claude-code-*` dirs, reinstall.

### Login and authentication
- **Reset:** `/logout`, close, `claude`, re-auth. Press `c` to copy the OAuth URL if the browser doesn't open.
- **Partial code / Invalid code:** copy the whole code; retry quickly; on SSH open URL locally.
- **403 after login:** check subscription (Pro/Max/Ultra), Console role ("Claude Code" or "Developer"), or proxy.
- **Access not granted:** Enterprise Custom role without a Claude Code grant — an Owner must fix it.
- **Organization disabled:** an overriding API key from a disabled org.
- **WSL2/SSH/containers:** use the alternate login URL and paste the code; or `claude auth login` (reads stdin); on WSL2 set `BROWSER`.
- **Token expired:** `/login`; check system clock; don't copy `.credentials.json` between machines; quit other tools using the login. macOS falls back to plaintext `~/.claude/.credentials.json` if Keychain is unwritable — unlock with `security unlock-keychain`, then `/logout` + `/login`.
- **Network home dir:** 401 may mean the filesystem/quota is full.
- **Cloud providers:** Bedrock `aws sts get-caller-identity`; Agent Platform set `ANTHROPIC_VERTEX_PROJECT_ID`, `CLOUD_ML_REGION`, `gcloud auth application-default login`; Foundry `ANTHROPIC_FOUNDRY_API_KEY` or `az login`. IDEs may not inherit shell env.

### Still stuck
Search/open GitHub issues; `claude doctor`; `/feedback`; account issues → Anthropic support via Get help.

> ⚠️ **Source inconsistencies:** several fetched passages are garbled (missing words/punctuation, e.g. "places claude~/.local/bin/claude", missing tab labels like CMD). Some version notes are odd: a fix is attributed to "v2.1.318" while other examples print "2.1.211" as a sample version — plausible but worth verifying. The npm 12 steps are partially cut off in the fetched text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | PATH | Folders the shell searches for commands | The map to find programs |
| 2 | `~/.local/bin/claude` | Native install launcher location | Claude's front door |
| 3 | Setup notes | Installer message saying PATH is missing the folder | A note: "I'm here, but not on the map" |
| 4 | Shell rc file | `~/.zshrc`, `~/.bashrc`, `~/.bash_profile` | Your shell's startup diary |
| 5 | Login shell | macOS Bash reads profile files, not `.bashrc` | The shell that reads a different diary |
| 6 | User PATH (Windows) | Per-user PATH env var | Your own copy of the map |
| 7 | Conflicting installs | Multiple claude binaries causing mismatches | Two toys with the same name fighting |
| 8 | Legacy local npm | `~/.claude/local/` from older versions | An old toy in the attic |
| 9 | Connectivity check | `curl -sI` to downloads.claude.ai | Knocking to see if the store is open |
| 10 | `HTTP(S)_PROXY` | Env vars routing through a corporate proxy | Using the office's mail room |
| 11 | HTML instead of script | Install URL returned a web page | Asking for a recipe, getting a flyer |
| 12 | Region block | "App unavailable in region" | Store closed in your country |
| 13 | curl 23 / 56 | Pipe write failure / interrupted download | The bucket tipped / the hose cut out |
| 14 | Homebrew casks | `claude-code` (stable) vs `claude-code@latest` | Tested toy vs newest toy |
| 15 | CA certificates | Trust roots for TLS | List of trusted ID cards |
| 16 | TLS inspection proxy | Corporate proxy re-signing traffic | Someone opening and resealing letters |
| 17 | `NODE_EXTRA_CA_CERTS` | Extra CA bundle for Claude Code/Node | Adding the office's ID card |
| 18 | `CURL_CA_BUNDLE` | CA bundle for curl downloads | Same card for curl |
| 19 | Revocation check errors | `CRYPT_E_*` when revocation lookup blocked | Can't call to check if the ID is cancelled |
| 20 | `--ssl-revoke-best-effort` | curl flag tolerating unreachable revocation servers | "Check if you can, don't panic if not" |
| 21 | Download retries | Up to 3 attempts; 10-min deadline not retried | Three tries, but no retries for a snail |
| 22 | Release verification | Authenticity check before installing | Checking the toy's seal |
| 23 | Execution policy | PowerShell rule blocking `.ps1` scripts | Windows saying "no scripts allowed" |
| 24 | `claude.exe.old.*` | Backup created during Windows update | The old toy kept in a box |
| 25 | OOM killer / exit 137 | Kernel kills process when memory runs out | Room too full, someone gets kicked out |
| 26 | Swap file | Disk used as extra memory | A spare closet |
| 27 | Raw mode error | Dialog needs a terminal but stdin is a pipe | Asking a question to a hose |
| 28 | `CLAUDE_CODE_GIT_BASH_PATH` | Points to Git's `bash.exe` | Telling Claude where Bash lives |
| 29 | musl vs glibc | Two Linux C libraries needing different binaries | Two plug shapes |
| 30 | AVX | CPU instruction set the binary needs | A trick old CPUs can't do |
| 31 | WSL1 regression | Exec format error; fix by WSL2 | Old adapter doesn't fit the new plug |
| 32 | Optional dependency | npm per-platform package carrying the binary | The real engine shipped separately |
| 33 | `allow-scripts` | npm 12 config allowing postinstall | Permission slip for setup |
| 34 | ENOTEMPTY | npm can't rename old package dir | Old box won't move because it's full |
| 35 | OAuth code | Code pasted back to finish login | The ticket stub |
| 36 | `claude auth login` | Login reading the code from stdin | Handing the ticket through the slot |
| 37 | Keychain fallback | Plaintext `.credentials.json` when Keychain unwritable | Keys under the mat when the safe is locked |

## Frameworks and mental models

**1. Symptom → fix (condensed lookup)**

| You see | Go to |
|---|---|
| `command not found` / not recognized | Verify PATH |
| `<` / HTML / XmlDocument / bare 403 | Install script returned HTML |
| `irm`, `&&`, `fsSL`, `bash` errors on Windows | Wrong install command |
| TLS / certificate / `CRYPT_E_*` | TLS or SSL fixes |
| `Killed`, exit 137 | Memory / swap |
| `Illegal instruction` | Arch or AVX |
| `dyld` errors | macOS ≥ 13 |
| native binary not installed (npm) | Optional deps / npm 12 |
| OAuth / 403 after login | Login section |

**2. Install triage order**
```
Network reachable? → Binary present? → On PATH? → Only one install? → Dirs writable? → Binary runs?
```

**3. Download server status codes**

| Result | Meaning |
|---|---|
| 200 | Reachable |
| 403 | Proxy/filter or region |
| 5xx | Temporary, retry |
| No output | Connection/DNS/TLS failure |

**4. Which Windows installer for which shell**

| Shell | Command |
|---|---|
| PowerShell | `irm https://claude.ai/install.ps1 \| iex` |
| CMD | `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd` |
| Any (no curl) | `winget install Anthropic.ClaudeCode` |

**5. Corporate network checklist**
```
Proxy?          → HTTP_PROXY / HTTPS_PROXY
TLS inspection? → CURL_CA_BUNDLE + NODE_EXTRA_CA_CERTS (Windows: cert store)
Revocation?     → --ssl-revoke-best-effort or PowerShell installer
Big downloads?  → allow downloads.claude.ai fully
```

**6. Login recovery ladder**
```
/logout → restart → login  →  copy URL with "c"  →  paste code / claude auth login
→ check subscription/role  →  check clock & other tools  →  support
```

**7. Cloud provider credential checks**

| Provider | Check |
|---|---|
| Amazon Bedrock | `aws sts get-caller-identity` |
| Google Agent Platform | env vars + `gcloud auth application-default login` |
| Microsoft Foundry | `ANTHROPIC_FOUNDRY_API_KEY` or `az login` |

## Short quotes
1. "It prints the fix with that note but doesn't change PATH itself." — *Verify your PATH*
2. "If you find multiple installations, keep only one." — *Check for conflicting installations*
3. "Any version you already have keeps working." — *Release verification failed*
4. "Claude Code needs roughly 512MB of free memory to install." — *Install killed on low-memory Linux servers*
5. "Alternative install methods download the same native binary and won't resolve either cause." — *Illegal instruction*

## Q&A
1. **Where does the native installer put `claude` on macOS/Linux?** `~/.local/bin/claude`.
2. **Does the installer fix PATH for you?** No; it reports the problem and prints the fix.
3. **Why might VS Code users not have `claude` in a terminal?** The extension bundles a private CLI and doesn't add it to PATH.
4. **Which file should macOS Bash users edit?** `~/.bash_profile` (or an existing `~/.bash_login`/`~/.profile`).
5. **How do you test download server reachability in PowerShell?** `curl.exe -sI https://downloads.claude.ai/claude-code-releases/latest`.
6. **What does a syntax error about `<` during install mean?** The URL returned HTML instead of the script.
7. **What's the difference between curl errors 23 and 56?** 56 = download interrupted; 23 = couldn't write to the pipe.
8. **Which Homebrew cask is newest?** `claude-code@latest`; `claude-code` is about a week behind.
9. **How do you handle a TLS-inspecting proxy?** Point `CURL_CA_BUNDLE` and `NODE_EXTRA_CA_CERTS` at the corporate CA PEM.
10. **What do `CRYPT_E_NO_REVOCATION_CHECK` errors mean?** Revocation lookup is blocked; use `--ssl-revoke-best-effort` or the PowerShell installer.
11. **Which download failures are not retried?** Completed HTTP errors and the 10-minute total timeout.
12. **What does "irm is not recognized" mean?** You're in CMD, not PowerShell.
13. **How much memory is needed?** ~512 MB free to install; at least 4 GB RAM to run.
14. **How do you fix Exec format error on WSL1?** Convert to WSL2 or call via the dynamic linker.
15. **Why does an npm 12 install lack the binary?** npm 12 skips postinstall scripts by default; allow them via `allow-scripts`.
16. **What must `CLAUDE_CODE_GIT_BASH_PATH` point to?** A file named `bash.exe`.
17. **What fixes "Claude Code access has not been granted"?** An org Owner granting a role with Claude Code access.
18. **How do you log in when the localhost redirect fails over SSH?** Use the alternate URL and paste the code, or `claude auth login`.
19. **Where do macOS credentials go if the Keychain is locked?** Plaintext `~/.claude/.credentials.json`.
20. **What command diagnoses an install that runs?** `claude doctor`.

## Flashcards

| Front | Back |
|---|---|
| Native binary path (Win) | `%USERPROFILE%\.local\bin\claude.exe` |
| List all claude binaries (Unix) | `which -a claude` |
| List all claude binaries (Win) | `where.exe claude` |
| Download host | `downloads.claude.ai` |
| macOS zsh rc file | `~/.zshrc` |
| Remove global npm install | `npm uninstall -g @anthropic-ai/claude-code` |
| Remove WinGet install | `winget uninstall Anthropic.ClaudeCode` |
| Refresh Homebrew index | `brew update` |
| Enable TLS 1.2 in PS 5.1 | Set `SecurityProtocol` to `Tls12` |
| Corporate CA for Claude Code | `NODE_EXTRA_CA_CERTS` |
| Exit code 137 | SIGKILL, usually OOM |
| Free memory to install | ~512 MB |
| Minimum RAM to run | 4 GB |
| Minimum macOS | 13.0 |
| Allow npm scripts in PS | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Restore Windows binary | Rename newest `claude.exe.old.*` |
| Docker install hang fix | `WORKDIR /tmp` |
| Check 64-bit Windows | `[Environment]::Is64BitOperatingSystem` |
| Check libc | `ldd --version` |
| AVX check | `grep -m1 -ow avx /proc/cpuinfo` |
| WSL1→WSL2 | `wsl --set-version <Distro> 2` |
| npm 12 allow setting | `allow-scripts` |
| Copy OAuth URL | Press `c` |
| Stdin login | `claude auth login` |
| Console roles needed | "Claude Code" or "Developer" |
| Report from inside a session | `/feedback` |
