# Claude Code Desktop in WSL — Study Notes

> **Source:** [Claude Code Desktop in WSL – Claude Code Docs](https://code.claude.com/docs/en/desktop-wsl)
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

### Why WSL sessions
On Windows, a Code-tab session can run *inside* a WSL 2 distribution. Claude Code, its tools and git all run on the Linux side with native Linux paths. This matters when the repo lives in the distro's filesystem: editing it from Windows goes over a network filesystem that is slow and breaks file watching.

### Requirements
Windows 10/11 with **WSL 2** (WSL 1 unsupported), at least one distro (e.g. Ubuntu), and `git` installed inside the distro.

### Starting a WSL session
1. **Pick a distro** under *WSL* in the environment selector.
2. **Choose a folder** — the picker browses Linux paths (starts in home, e.g. `/home/you/project`).
3. **Trust the folder** — trust is per distro + folder; trusting it in one distro or on the Windows side doesn't carry over.
The first session in a distro is slower (setup). Opening a `\\wsl.localhost\...` path from the normal picker reopens inside that distro.

### What works
Parallel sessions, side chats, diff review, branch/PR status, worktrees; "Open in editor" launches VS Code connected to the distro. Limits:
- Terminal and/or connectors may be missing.
- **Plugins** not available.
- File pane is **view-only** — ask Claude to edit.
- Attachments may be **images only** (if + shows "Add image").

### If terminal or connectors are missing
No settings toggle. Claude-account users: the features roll out separately — update via Help > Check for Updates…; if still missing, wait. Third-party provider users: Connectors becomes usable from Desktop **v7.37095.0**; the terminal remains unavailable.

### Managed devices
Organizations may disable WSL sessions; a "device is managed" error means it's an admin decision.

> ⚠️ **Source oddity:** the page says the selector is "under the prompt box, or above it in the earlier layout", while other pages describe the earlier layout as lacking the environment row — minor layout-wording inconsistency across pages.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | WSL | Windows Subsystem for Linux | A Linux room inside your Windows house |
| 2 | WSL 2 | VM-based WSL; required version | The newer, sturdier Linux room |
| 3 | WSL 1 | Older translation-layer WSL; unsupported | The old room that's closed |
| 4 | Distribution | An installed Linux flavor (Ubuntu…) | Which Linux room you pick |
| 5 | WSL session | Code-tab session running inside a distro | Claude working in the Linux room |
| 6 | Linux-side execution | Claude, tools, git run in the distro | Everyone works in the same room |
| 7 | Native Linux paths | Paths like `/home/you/project` | Linux street addresses |
| 8 | Network filesystem penalty | Windows accessing distro files is slow | Shouting through a wall |
| 9 | File watching | Detecting file changes; breaks across the boundary | A doorbell that doesn't ring |
| 10 | git in distro | Required for WSL sessions | Every room needs its own toolbox |
| 11 | Environment selector WSL group | Where distros are listed | The list of rooms |
| 12 | Folder picker | Browses inside the distro | A map of the Linux room |
| 13 | Workspace trust | Per-distro, per-folder approval | A pass that works for one room only |
| 14 | First-run setup | Slower first session per distro | Unpacking on the first visit |
| 15 | `\\wsl.localhost\` path | Windows view of distro files; reopens in WSL | A side door into the Linux room |
| 16 | VS Code Remote | "Open in editor" connects to the distro | Your notebook opened in the right room |
| 17 | Worktrees in WSL | Supported via distro git | Separate sandboxes still work |
| 18 | Plugins unavailable | Not supported in WSL sessions | Some toys stay outside |
| 19 | View-only file pane | Can't edit in the pane | Look, don't touch |
| 20 | Images-only attachments | "Add image" variant of + menu | Only photos allowed |
| 21 | @mention fallback | Reference other files via @ | Point at it instead of carrying it |
| 22 | Staged rollout | Terminal/connectors arrive separately | Gifts arriving on different days |
| 23 | 3P provider | Non-Anthropic model provider | A different power company |
| 24 | v7.37095.0 | Version enabling connectors for 3P in WSL | The update that unlocks a door |
| 25 | Managed device block | Admin can disable WSL sessions | The principal locked that room |

## Frameworks and mental models

**1. Should I use a WSL session?**
```
Repo lives in distro filesystem? ── yes ──> WSL session (fast, file watching works)
                │ no
                └──> Regular Windows local session
```

**2. Setup steps**
```
Install WSL 2 + distro → install git in distro → pick distro → pick Linux folder → trust it
```

**3. Feature support matrix**

| Feature | WSL session |
|---|---|
| Parallel sessions, side chats | ✅ |
| Diff review, PR status, worktrees | ✅ |
| Open in VS Code | ✅ (remote to distro) |
| Plugins | ❌ |
| File pane editing | ❌ view-only |
| Terminal / connectors | ⚠️ may be missing |
| Attachments | ⚠️ maybe images only |

**4. Missing terminal/connectors triage**

| Account | Action |
|---|---|
| Claude account | Update; if still missing, wait for rollout |
| 3P provider | Update to ≥ v7.37095.0 for connectors; terminal stays off |

## Short quotes
1. "WSL 1 isn't supported." — *Requirements*
2. Working on distro files from Windows "is slow and breaks file watching". — *Intro*
3. "Plugins: not available in WSL sessions" — *What works in a WSL session*

## Q&A
1. **What runs inside the distro in a WSL session?** Claude Code, its tools and git.
2. **Why not just open distro files from Windows?** It's a slow network filesystem and breaks file watching.
3. **Which WSL version is required?** WSL 2.
4. **What must be installed inside the distro?** git.
5. **Where do distros appear?** Under WSL in the environment selector.
6. **Where does the folder picker start?** The distro's home directory.
7. **Does trust carry across distros?** No — it's per distro and folder.
8. **Why is the first session slower?** Claude sets itself up inside the distro.
9. **What happens if you open a `\\wsl.localhost\` folder normally?** It reopens inside that distro.
10. **What does "Open in editor" do?** Opens VS Code connected to the distro.
11. **Can you install plugins in WSL sessions?** No.
12. **How do you edit a file in a WSL session?** Ask Claude; the pane is view-only.
13. **Can you enable the terminal in settings?** No — there is no toggle.
14. **What does a "device is managed" error mean?** Your admin controls WSL session availability.

## Flashcards

| Front | Back |
|---|---|
| Required WSL version | WSL 2 |
| Supported Windows | 10 or 11 |
| Required tool in distro | git |
| Example distro | Ubuntu |
| Path style | Linux (`/home/you/...`) |
| Trust scope | Per distro + folder |
| Side-door path | `\\wsl.localhost\...` |
| Editor integration | VS Code connected to distro |
| Plugins in WSL | Not available |
| File pane in WSL | View-only |
| "Add image" in + menu | Images-only attachments |
| Non-image files | Use @mention |
| Terminal toggle? | None |
| 3P connectors version | v7.37095.0+ |
| 3P terminal | Still unavailable |
| Update menu | Help > Check for Updates… |
| Managed-device error | Admin decision |
