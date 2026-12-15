# Test iOS Apps in the Simulator — Study Notes

> **Source:** [Test iOS apps in the simulator – Claude Code Docs](https://code.claude.com/docs/en/desktop-ios-simulator)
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
The **iOS Simulator pane** (public beta, macOS Desktop) streams Apple's iOS Simulator next to your chat. It opens automatically when Claude builds, installs, launches or checks your app. It drives the simulator directly — no computer use, no screen takeover. Available on Pro, Max, Ultra, Team, Enterprise (not HIPAA-configured Enterprise orgs, not third-party providers). In the CLI, Claude uses computer use instead.

### Requirements
Desktop v1.24012.0+, a Mac, Xcode with the iOS platform (26.x or 27 recommended). iPhone Duo needs Xcode 27.1+; tvOS/visionOS have extra needs. "Device" means a simulated device. Local sessions only — not cloud/SSH.

### Choosing Xcode
The pane follows `xcode-select`. Switch with `sudo xcode-select -s /Applications/Xcode-26.4.app`, then restart Desktop; check with `xcode-select -p`.

### Running your app
Open the project in a Code session and ask Claude to build/run/verify (e.g. check the onboarding flow). The pane opens on launch; first use asks for device consent. For visual questions Claude boots a simulator up front. Name a device ("iPhone SE") to target it. Booted devices also show in Simulator.app / Device Hub.

### Opening and controlling the pane yourself
Select iOS Simulator in the title bar when available; Attach simulator (or pick a device, which boots it). Missing Xcode → setup checklist. You can tap/swipe, use hardware shortcuts (Cmd+Shift+H home, Cmd+L lock, Cmd+Up/Down volume), rotate (Cmd+Right), switch device, screenshot (Cmd+S) / record (Cmd+R) to Desktop, Detach simulator. View menu may offer Frame rate / Resolution. You and Claude share the device — wait for the "Claude is using this device" badge to clear before tapping.

### Minimize / close
Either way the device keeps running and Claude can still use it.

### How sessions manage devices
Without a named simulator, Claude reuses a running one (even from another session) — name different devices per session for isolation. Desktop shuts down simulators it booted when you quit, archive the session, or 10 min after detaching — unless Device Hub or Simulator.app is running (nuanced rules). Devices you boot elsewhere aren't auto-shut. Manual "Shut down <device>" exists.

### Consent and permissions
First use per device asks consent (control + screenshots). Screenshots go to Anthropic under normal retention — don't sign in to real accounts. After consent, taps/typing/screenshots run without prompts; but **opening URLs, building (xcodebuild runs build scripts), installing/launching apps** still follow your permission mode. You can attach a device for yourself only (Cancel at consent) and later click "Let Claude use it". Off switches: app settings, `disableMobileSimulatorTools` (pane usable for you), `requireCoworkFullVmSandbox` (disables the pane entirely).

### iPhone Duo
Needs Desktop v4.29.0+ and Xcode 27.1+ (iOS 27.1 runtime). Poses: Closed, Half open, Open, or slider/hinge angle 1–179°. Claude may offer to export Xcode's agent skills (including one for Duo layouts), which then load in other projects too.

### tvOS / visionOS
Desktop v18.35363.0+, matching runtime, and an Apple TV / Vision Pro simulator created in Device Hub or Devices and Simulators (the pane's Add simulator… makes only iOS ones). Apple TV: on-screen remote or arrows/Return/Esc; no swipe/long-press. Vision Pro: click = tap, click-hold = pinch; look (right-drag / Option+arrows) and move (scroll / Option+Shift+arrows) — Claude can tap/type but can't look or move.

### Limitations and troubleshooting
Simulated devices only — no physical iPhone/iPad. Pane not opening: say the goal explicitly, check Xcode, policy, plan/HIPAA/3P, version. "No simulators found": follow checklist or `xcodebuild -downloadPlatform iOS`.

> ⚠️ **Source oddity:** version requirements jump unusually (pane v1.24012.0, Duo v4.29.0, tvOS/visionOS v18.35363.0). The Duo version (v4.29.0) has a different shape from the others and may be a typo in the source. "Xcode 27" / "iPhone Duo" are as described on the page at capture time.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | iOS Simulator pane | Live stream of a simulator inside Desktop | A tiny pretend iPhone in the window |
| 2 | Public beta | Released but still being refined | Try-it-out version |
| 3 | Direct driving | Controls simulator without screen control | Remote control, not grabbing your mouse |
| 4 | Computer use (CLI path) | CLI reaches the simulator via screen control | Claude using the mouse like you |
| 5 | Xcode | Apple's IDE providing simulators | The toy factory |
| 6 | Simulator runtime | OS image for a device type | The pretend phone's brain |
| 7 | `xcode-select` | Chooses which Xcode is active | Picking which factory to use |
| 8 | Device | A simulated iPhone/iPad | A pretend phone |
| 9 | Device Hub | Xcode 27's device manager | The pretend-phone shelf |
| 10 | Local-only | Not available in cloud/SSH sessions | Only works at home |
| 11 | Auto-open | Pane appears when the app launches | The TV turns on by itself |
| 12 | Target device | Naming a device in the prompt | "Use the small phone" |
| 13 | Attach / Detach | Connect or stop streaming a device | Plug in / unplug the TV |
| 14 | Shared control | You and Claude drive the same device | Two hands on one toy |
| 15 | "Claude is using this device" badge | Signals Claude is acting | "Wait your turn" sign |
| 16 | Hardware shortcuts | Cmd+Shift+H, Cmd+L, etc. | Pretend buttons |
| 17 | Capture | Screenshot Cmd+S, record Cmd+R | Taking photos and videos |
| 18 | Frame rate / Resolution | Stream quality settings | TV picture quality |
| 19 | Auto-shutdown | Desktop stops simulators it booted | Turning off toys you got out |
| 20 | Device consent | First-use approval per device | Asking before borrowing |
| 21 | Screenshot retention | Images sent to Anthropic | Photos kept like your chats |
| 22 | Permission-mode actions | URL open, build, install/launch | Still need a permission slip |
| 23 | `disableMobileSimulatorTools` | Managed key blocking Claude's simulator tools | Claude may watch you, not touch |
| 24 | `requireCoworkFullVmSandbox` | Policy that disables the pane entirely | The whole room is locked |
| 25 | iPhone Duo | Foldable simulator with poses | A phone that folds like a book |
| 26 | Hinge angle | 1–179° half-open setting | How wide the book is open |
| 27 | Xcode agent skills | Xcode-bundled skills Claude can export | Tips from the factory |
| 28 | tvOS simulator | Apple TV device in the pane | A pretend TV box |
| 29 | visionOS simulator | Apple Vision Pro device | Pretend goggles |
| 30 | Look / Move pads | Navigate the visionOS room | Turning your head and walking |
| 31 | Physical device limit | Claude can't drive real hardware | Can't play with the real phone |

## Frameworks and mental models

**1. Readiness checklist**
```
[ ] Mac  [ ] Desktop ≥ v1.24012.0  [ ] Xcode + iOS platform  [ ] Local session  [ ] Eligible plan (not HIPAA/3P)
```

**2. What prompts vs what doesn't (after device consent)**

| Action | Prompts? |
|---|---|
| Tap, type, screenshot | No |
| Open URL | Per permission mode |
| Build (xcodebuild) | Per permission mode |
| Install / launch app | Per permission mode |

**3. Device isolation across sessions**
```
No device named → reuse any running simulator (shared!)
Name a different device per session → isolated
```

**4. Auto-shutdown triggers**

| Trigger | Shuts down Claude-booted devices? |
|---|---|
| Quit Desktop | Yes (unless Device Hub/Simulator.app running) |
| Archive session | Yes (same caveat) |
| 10 min after detach | Yes (same caveat) |
| Device you booted elsewhere | Never automatically |

**5. Off-switch strength**
```
App setting (you) < disableMobileSimulatorTools (org; pane still usable by you) < requireCoworkFullVmSandbox (pane disabled)
```

**6. Platform extras**

| Platform | Needs |
|---|---|
| iPhone Duo | Desktop v4.29.0+, Xcode 27.1+ |
| tvOS / visionOS | Desktop v18.35363.0+, runtime, sim created in Xcode |

## Short quotes
1. The pane "never takes over your screen or hides your other windows." — *Intro*
2. "Don't sign in to real accounts on a device Claude uses." — *Allow a device the first time*
3. "Claude drives simulated devices only and can't control a physical iPhone or iPad." — *Limitations*

## Q&A
1. **How does the pane differ from computer use?** It drives the simulator directly without controlling your screen.
2. **Which plans can't use it?** HIPAA-configured Enterprise orgs and third-party provider users.
3. **Can you use it over SSH?** No, local sessions only.
4. **How do you pick a different Xcode?** `sudo xcode-select -s <path>`, then restart Desktop.
5. **How do you open the pane?** Ask Claude to run/test the app; or select iOS Simulator and Attach simulator.
6. **How do you target an iPhone SE?** Name it in the prompt.
7. **Why wait for the badge to clear?** Your taps change what Claude sees.
8. **Does closing the pane stop the device?** No, it stays attached and running.
9. **How do you isolate sessions' devices?** Name a different simulator in each.
10. **When are Claude-booted devices shut down?** On quit, archive, or 10 min after detach — unless Device Hub/Simulator.app is running.
11. **Why avoid real accounts?** Screenshots are sent to Anthropic and retained.
12. **Which actions still follow permission mode?** Opening URLs, building, installing/launching apps.
13. **How do you use a device without giving Claude access?** Cancel at the consent screen; later "Let Claude use it".
14. **What does `disableMobileSimulatorTools` leave working?** Your own taps in the pane.
15. **What poses does iPhone Duo support?** Closed, Half open, Open, plus hinge angles 1–179°.
16. **Can Claude look around in visionOS?** No, only tap and type.
17. **How do you fix "no simulators found"?** `xcodebuild -downloadPlatform iOS` or follow the pane's checklist.

## Flashcards

| Front | Back |
|---|---|
| Pane min Desktop version | v1.24012.0 |
| Recommended Xcode | 26.x or 27 |
| Check active Xcode | `xcode-select -p` |
| Home button | Cmd+Shift+H |
| Lock | Cmd+L |
| Rotate | Cmd+Right Arrow |
| Screenshot | Cmd+S (saved to Desktop) |
| Record | Cmd+R |
| Detach auto-shutdown delay | 10 minutes |
| Xcode 27 device manager | Device Hub |
| Xcode 26 device manager | Window > Devices and Simulators |
| iPhone Duo Xcode | 27.1+ |
| Duo hinge range | 1–179° |
| tvOS/visionOS Desktop | v18.35363.0+ |
| Apple TV back key | Esc |
| Vision Pro pinch | Click and hold |
| Vision Pro look (keyboard) | Option + arrow |
| Block Claude's simulator tools | `disableMobileSimulatorTools: true` |
| Download iOS platform | `xcodebuild -downloadPlatform iOS` |
| Physical iPhone support | None |
