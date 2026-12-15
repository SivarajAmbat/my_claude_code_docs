# Computer use (CLI) — Study Notes

> **Source:** [Let Claude use your computer from the CLI – Claude Code Docs](https://code.claude.com/docs/en/computer-use)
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

### What it is
Computer use lets Claude open apps, click, type and see your screen. In the CLI it needs **macOS 14+** and an **interactive session**. Plans: Pro, Max, Ultra; public beta for Team/Enterprise (v2.1.336+ and an Owner must enable it). Example: write Swift, compile, launch, click every button and screenshot — all in one conversation. The Desktop app (macOS and Windows) has its own page.

### What you can do
Build and validate native apps; end-to-end UI testing without Playwright; reproduce and fix visual/layout bugs; drive GUI-only tools (design tools, hardware panels, iOS Simulator, proprietary apps).

### When it's used
Most precise tool first: MCP server → Bash → Claude in Chrome (browser work) → computer use as last resort. It's the broadest and slowest option.

### Enabling
A built-in MCP server named `computer-use`, off by default. If prompted "Turn on computer use?" choose *Turn on* (all projects except ones disabled in `/mcp`); *Not now* may ask again; *Turn off* stops asking. Or `/mcp` → `computer-use` → Enable. Grant macOS **Accessibility** (click/type/scroll) and **Screen Recording** (see screen); a restart may be needed after Screen Recording.

### Per-session app approval
Enabling the server doesn't grant all apps. The first time an app is needed per session, you see which apps, extra permissions (e.g. clipboard) and how many apps will be hidden; choose *Allow for this session* or *Deny*. Extra warnings for terminals/IDEs (can run commands), Finder (any file), System Settings. Control levels by category: view-only (browsers, trading platforms), click-only (terminals, IDEs), full (most others).

### How it behaves
- **One session at a time** via a lock taken at first action and released at session exit.
- **Other apps hidden** while Claude works; your terminal stays visible but excluded from screenshots; restored after the turn.
- **Screenshots downscaled** automatically (e.g. 3456×2234 → ~1372×887); no setting — enlarge in-app text instead.
- **Stop:** `Esc` (restores apps), then `Ctrl+C` if needed.

### Safety
Unlike sandboxed Bash, it runs on your real desktop. Guardrails: per-app approval, sentinel warnings, terminal excluded from screenshots, global Esc, lock file. Claude flags possible prompt injection from screen content.

### Examples
Validate a native build (`xcodebuild`, launch, verify a slider), reproduce a layout bug by resizing, drive the iOS Simulator without XCTest (in Desktop that request opens a different tool instead).

### CLI vs Desktop

| | Desktop | CLI |
|---|---|---|
| Platforms | macOS, Windows | macOS |
| Enable | Settings toggle | `/mcp` |
| Denied apps | Settings list | Uses Desktop's list (v2.1.339+) |
| Auto-unhide | Optional | Always on |

### Troubleshooting
"In use by another Claude session" → exit it (crashed holders release automatically). Repeating permission prompt → fully quit and restart; check System Settings > Privacy & Security > Screen Recording. Not in `/mcp` → check macOS 14+, plan (`/status`), claude.ai auth (not Bedrock/Agent Platform/Foundry), interactive (not `-p`), Team/Enterprise version and Owner enablement.

> ⚠️ **Source inconsistencies:** a few link texts are missing on the captured page (e.g. "This flow applies to the CLI; in the Desktop app, the same request opens the  instead", and "The session keeps the  until it exits" — presumably the lock). The pointer to what each control level allows is also a dropped link.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Computer use | Claude controls apps, mouse, keyboard, screen | Claude using your computer like you do |
| 2 | macOS 14+ | Minimum OS for CLI computer use | Computer must be new enough |
| 3 | Interactive session | Required; not `-p` | You must be there chatting |
| 4 | `computer-use` server | Built-in MCP server, off by default | A toy in the box, not unwrapped yet |
| 5 | `/mcp` | Where you enable it | The toy shelf |
| 6 | Turn on / Not now / Turn off | Prompt answers | Yes, later, never ask |
| 7 | Accessibility permission | Lets Claude click/type/scroll | Giving Claude hands |
| 8 | Screen Recording permission | Lets Claude see the screen | Giving Claude eyes |
| 9 | Tool precedence | MCP → Bash → Chrome → computer use | Use the right tool before the big hammer |
| 10 | Per-session app approval | Approve each app per session | Ask before touching each toy |
| 11 | Sentinel warnings | Extra caution for powerful apps | A red sticker on dangerous toys |
| 12 | Control levels | View-only, click-only, full | Look, poke, or play |
| 13 | View-only apps | Browsers, trading platforms | Look but don't touch |
| 14 | Click-only apps | Terminals, IDEs | Poke but don't type |
| 15 | Finder approval | Needed for desktop/Dock clicks | Permission for the toy room floor |
| 16 | Session lock | One session controls the computer at a time | Only one kid on the swing |
| 17 | Lock released at exit | Not when task ends | You leave the swing when you go home |
| 18 | App hiding | Other apps hidden during work | Clearing the table |
| 19 | Terminal excluded | Claude never sees its own terminal | Claude can't read its own notes off screen |
| 20 | Auto-restore | Hidden apps return after turn | Putting toys back |
| 21 | Downscaling | Screenshots shrunk before sending | Shrinking a big photo |
| 22 | Esc | Stop the turn, restore apps | The stop button |
| 23 | Ctrl+C | Hard stop if Esc isn't enough | Pulling the plug |
| 24 | Trust boundary | Real desktop, not a sandbox | Playing in the real house, not a playpen |
| 25 | Prompt injection | Malicious screen text steering Claude | A sneaky note telling Claude to misbehave |
| 26 | iOS Simulator | Driven without XCTest | A pretend phone Claude taps |
| 27 | `xcodebuild` | Builds Apple targets | Assembling the app |
| 28 | Denied apps list | Apps Claude can't use (Desktop list) | The off-limits list |
| 29 | Team/Enterprise gating | v2.1.336+ and Owner enablement | School must say yes |
| 30 | Third-party providers | Not supported | Only works from the main shop |

## Frameworks and mental models

**1. Which tool does Claude pick?**
```
MCP server for it? ─yes─> MCP
   │no
Shell command? ─yes─> Bash
   │no
Browser + Chrome set up? ─yes─> Claude in Chrome
   │no
   ▼ Computer use
```

**2. Setup steps**

| Step | Action |
|---|---|
| 1 | `/mcp` → computer-use → Enable |
| 2 | Grant Accessibility |
| 3 | Grant Screen Recording (maybe restart) |
| 4 | Approve each app per session |

**3. Control levels**

| Category | Level |
|---|---|
| Browsers, trading platforms | View only |
| Terminals, IDEs | Click only |
| Most other apps | Full |

**4. Guardrail stack**
```
Per-app approval + Sentinel warnings + Terminal hidden from screenshots + Esc + Lock file
```

**5. Lifecycle of a turn**
```
First action → take lock → hide other apps → act/screenshot → turn ends → restore apps
                                                   (lock held until session exits)
```

**6. "Not in /mcp" checklist**

| Check | How |
|---|---|
| macOS 14+ | System info |
| Plan | `/status` |
| claude.ai auth | Not Bedrock/Foundry |
| Interactive | Not `-p` |
| Team/Ent version | `claude --version` ≥ 2.1.336 |
| Owner enabled | Ask Owner |

## Short quotes
1. "Computer use is the broadest and slowest, so Claude tries the most precise tool first" — *When computer use applies*
2. "Only one session at a time can use your computer." — *One session at a time*
3. "Claude never sees its own output." — *Apps are hidden while Claude works*
4. "Unlike the sandboxed Bash tool, computer use runs on your actual desktop" — *Safety and the trust boundary*

## Q&A
1. **CLI requirements?** macOS 14+, interactive session, eligible plan, claude.ai auth.
2. **Which plans?** Pro, Max, Ultra; beta on Team/Enterprise (v2.1.336+, Owner enables).
3. **What's the server name?** `computer-use`, off by default.
4. **Which two macOS permissions?** Accessibility and Screen Recording.
5. **Does enabling grant access to all apps?** No; each app is approved per session.
6. **Which apps get extra warnings?** Terminals/IDEs, Finder, System Settings.
7. **What level for browsers?** View only.
8. **Can two sessions use computer use at once?** No; a lock allows one, released on session exit.
9. **Why is the terminal excluded from screenshots?** So on-screen prompts can't feed back into the model.
10. **Do you need to lower display resolution?** No, screenshots are downscaled automatically.
11. **How stop Claude?** Esc; Ctrl+C if it keeps going.
12. **When is computer use chosen over Chrome?** When the task isn't browser work or Chrome isn't set up and no MCP/Bash route exists.
13. **Can you use it with `-p`?** No.
14. **CLI vs Desktop platform difference?** CLI macOS only; Desktop macOS and Windows.
15. **Fix for repeating permission prompt?** Fully quit and restart; check Screen Recording list.

## Flashcards

| Front | Back |
|---|---|
| Min macOS | 14 |
| Server name | `computer-use` |
| Enable via | `/mcp` |
| Click/type permission | Accessibility |
| See-screen permission | Screen Recording |
| Approval choices | Allow for this session / Deny |
| Browser control level | View only |
| Terminal/IDE level | Click only |
| Concurrency | One session (lock) |
| Lock released | When session exits |
| Stop key | Esc |
| Hard stop | Ctrl+C |
| Screenshot handling | Auto-downscaled |
| Retina example | 3456×2234 → ~1372×887 |
| Tool order | MCP → Bash → Chrome → computer use |
| Team/Ent min version | v2.1.336 |
| Denied apps in CLI | Uses Desktop list (v2.1.339+) |
| Auto-unhide in CLI | Always on |
| Not in non-interactive | `-p` |
| Lock-held error | Computer use is in use by another Claude session |
