# Bash sandboxing overview — Study Notes

> **Source:** [Bash sandboxing overview – Claude Code Docs](https://code.claude.com/docs/en/sandboxing)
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

### What Bash sandboxing is
Claude runs shell commands (installs, tests, builds). Without a sandbox, those commands can touch any file you can edit and reach any host you can reach. Bash sandboxing asks the operating system to put limits on those commands. It is **off by default**. When on, the defaults are:
- **Writes:** allowed in the folder where you launched Claude Code plus a Claude Code temp folder; elsewhere (e.g. your home folder) writes can fail.
- **Network:** Claude Code can ask before a command connects to a host you haven't allowed (e.g. a package registry).
- **Reads:** most files remain readable, including many credentials — you have to deny specific files yourself.

### When to use it
It catches accidents: deleting files in the wrong place, or fetching a script from an unknown site. Limits apply whether you approve commands manually or let a mode approve them. **It is not a security boundary**: whoever controls which commands Claude runs (e.g. a malicious repo) can escape, for instance by getting Claude to rerun a command unsandboxed. For real isolation, run Claude Code in a container or VM. Supported on macOS, Linux and WSL2; native Windows users need WSL.

### Commands it covers
Three tools that run shell commands: **Bash**, **PowerShell** (if enabled) and **Monitor** (background command with streamed output). Child programs they start are sandboxed too.

### What runs outside the sandbox
Built-in file tools (read/edit tools) are run by Claude Code itself, so the sandbox doesn't apply; permission rules govern them. A file change made via a shell command is sandboxed. Hooks-style commands and excluded commands run with your full access (the source's link labels were missing here — see the reference page for the full list).

### Permissions + sandboxing
Two layers in order:
1. **Permissions** decide *whether* a command runs (rules + mode; Manual mode can prompt, auto mode can approve).
2. **Sandbox** limits *what it can do* while running (OS blocks out-of-bounds writes; Claude Code checks network destinations).

Worked example in `~/my-app`: `touch notes.txt` succeeds either way; `touch ~/notes.txt` succeeds without sandbox but fails with sandbox on (`Read-only file system` on Linux/WSL2, `Operation not permitted` on macOS). In auto mode, Claude may then retry unsandboxed without asking.

Escaping the sandbox: Claude can request an unsandboxed run (prompt title contains "unsandboxed" in Manual mode; auto, `bypassPermissions` or a matching allow rule can approve silently). New network hosts: prompt in Manual mode, no prompt in `bypassPermissions`. An auto-allow sandbox mode reduces prompts for sandboxed Bash commands.

### Getting started
Run `/sandbox` and pick a mode. Linux/WSL2 need two packages installed first (elsewhere in the docs these are bubblewrap and socat — implied by `sandbox.bwrapPath`/`sandbox.socatPath`, not named on this page). Troubleshooting and reference pages cover errors and per-mode behavior.

### Source inconsistencies flagged
- Several link labels were blank in the fetched text (e.g. "Sandboxing is off until you .", "On Windows, run Claude Code in  to use it"), so some referents had to be inferred.
- Takeaway tension worth noting: it is pitched as protection, but explicitly not a security boundary, and auto mode can bypass it on retry.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Sandbox | OS-enforced limits on a running program | A playpen for commands |
| 2 | Bash sandboxing | Sandboxing applied to Claude's shell commands | Claude's commands play inside the playpen |
| 3 | Off by default | Must be turned on explicitly | The playpen is folded until you set it up |
| 4 | Writable folders | Launch folder + Claude temp folder | Only your own sandbox and a scratch box |
| 5 | Network prompts | Ask before contacting unallowed hosts | Asking before calling a stranger |
| 6 | Read access | Most files readable unless denied | Claude can still look at most toys |
| 7 | Credential exposure | Credentials readable by default | Your house key is visible unless you hide it |
| 8 | Deny rules for reads | Block specific files from being read | Putting a lock on one drawer |
| 9 | Not a security boundary | Can be bypassed by whoever controls commands | A baby gate, not a bank vault |
| 10 | Malicious repository | Repo that steers Claude into harmful commands | A trick note telling you to climb out |
| 11 | Container / VM | Stronger isolation for Claude Code itself | Putting the whole room in a box |
| 12 | Supported platforms | macOS, Linux, WSL2 | Works in these three houses |
| 13 | Bash tool | Runs shell commands | Claude's command typer |
| 14 | PowerShell tool | Runs PowerShell commands when enabled | Windows' command typer |
| 15 | Monitor tool | Background command streaming output | A walkie-talkie left running |
| 16 | Child processes | Programs started by sandboxed commands, also sandboxed | Kids of playpen kids stay in the playpen |
| 17 | Built-in file tools | Read/edit tools outside the sandbox | Claude's own hands, not the commands |
| 18 | Permission rules | Govern built-in tools and whether commands run | The permission slip |
| 19 | Permission layer | Decides if a command runs | The guard at the door |
| 20 | Sandbox layer | Limits a running command | The fence inside the yard |
| 21 | Manual mode | Prompts you to approve | Asking mom each time |
| 22 | Auto mode | Approves without asking; can retry unsandboxed | A helper who decides for you |
| 23 | `bypassPermissions` | Skips prompts, including network | No grown-up watching |
| 24 | Unsandboxed run | Command rerun outside the sandbox | Stepping out of the playpen |
| 25 | `Read-only file system` | Linux/WSL2 blocked-write error | "You can't write here" (Linux) |
| 26 | `Operation not permitted` | macOS blocked-write error | "You can't write here" (Mac) |
| 27 | `/sandbox` | Command to enable and pick a sandbox mode | The switch that sets up the playpen |
| 28 | Auto-allow mode | Sandbox mode that pre-approves most sandboxed Bash | Fewer "may I?" questions inside the playpen |
| 29 | Excluded commands | Commands set to run outside sandbox | Kids allowed out of the playpen by name |
| 30 | Linux prerequisites | Two packages needed on Linux/WSL2 | Batteries needed before the toy works |

## Frameworks and mental models

**1. Two-layer gate**
```
Claude wants a command
   │
   ▼
[Permissions] ── no ──> doesn't run
   │ yes
   ▼
[Sandbox] ── write outside? ──> fails (error)
          ── new host? ──> prompt / allowed per mode
```

**2. Default access with sandbox on**

| Action | Default |
|---|---|
| Write in launch folder/temp | Allowed |
| Write elsewhere | Blocked |
| Read files | Mostly allowed |
| Network to new host | Asks |

**3. Inside vs outside the sandbox**

| Inside | Outside |
|---|---|
| Bash, PowerShell, Monitor commands | Built-in read/edit tools |
| Their child processes | Hook-type and excluded commands |
| Shell-based file edits | Approved unsandboxed reruns |

**4. Mode × escape behavior**

| Mode | Unsandboxed rerun | New host |
|---|---|---|
| Manual | Prompt ("unsandboxed") | Prompt |
| Auto | May approve silently | (per reference) |
| bypassPermissions | Silent | Silent |

**5. Threat model ladder**
```
Accidents  ──> Bash sandbox is enough
Hostile input (malicious repo) ──> container / VM
```

## Short quotes
1. "Bash sandboxing isn't a security boundary." — *When to use Bash sandboxing*
2. "To limit what Claude Code itself can reach, run it in a container or virtual machine." — *When to use Bash sandboxing*
3. "Permissions decide whether the command runs." — *How permissions and sandboxing work together*
4. "Sandboxing limits the command while it runs." — *How permissions and sandboxing work together*
5. "commands can read most of your files, including many credentials." — *Intro*

## Q&A
1. **Is sandboxing on by default?** No.
2. **Where can sandboxed commands write?** The launch folder and a Claude Code temp folder.
3. **Are reads restricted by default?** Mostly not; deny specific files yourself.
4. **What happens on new network hosts?** Claude Code can ask before connecting.
5. **Is it a security boundary?** No — someone steering Claude's commands can bypass it.
6. **What gives stronger isolation?** Running Claude Code in a container or VM.
7. **Which platforms support it?** macOS, Linux, WSL2 (Windows via WSL).
8. **Which tools are covered?** Bash, PowerShell, Monitor, plus their child programs.
9. **Are built-in edit tools sandboxed?** No; permission rules control them.
10. **Which layer runs first?** Permissions, then sandbox.
11. **What error does `touch ~/notes.txt` give on macOS?** `Operation not permitted`.
12. **What does auto mode do after a sandbox block?** May rerun the command unsandboxed without asking.
13. **How do you spot an unsandboxed request in Manual mode?** The prompt title includes "unsandboxed".
14. **How do you enable it?** Run `/sandbox` and choose a mode.
15. **What's needed first on Linux?** Install two prerequisite packages.

## Flashcards

| Front | Back |
|---|---|
| Default state | Off |
| Enable command | `/sandbox` |
| Writable by default | Launch folder + temp folder |
| Reads by default | Mostly allowed |
| Network default | Ask for unallowed hosts |
| Security boundary? | No |
| Stronger isolation | Container or VM |
| Platforms | macOS, Linux, WSL2 |
| Native Windows | Use WSL |
| Covered tools | Bash, PowerShell, Monitor |
| Child processes | Also sandboxed |
| Built-in edit tools | Outside sandbox |
| Layer 1 | Permissions |
| Layer 2 | Sandbox |
| Linux blocked-write error | `Read-only file system` |
| macOS blocked-write error | `Operation not permitted` |
| Prompt keyword for escape | unsandboxed |
| Silent escape approvers | Auto, bypassPermissions, allow rule |
| Fewer prompts option | Auto-allow sandbox mode |
| Linux setup step | Install two packages |
