# Voice Dictation — Study Notes

> **Source:** [Voice dictation – Claude Code Docs](https://code.claude.com/docs/en/voice-dictation)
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

### Overview
You can speak prompts in the CLI. Speech is transcribed live into the prompt, so typing and talking can be mixed. Turn it on with `/voice`, then hold a key (hold mode) or tap to start/stop (tap mode). It also works for dictating to background sessions in agent view.

### Requirements
- Audio is streamed to Anthropic for transcription — nothing is processed locally.
- Needs a **Claude.ai account** sign-in; not available with a direct API key, Bedrock, Google's Agent Platform or Microsoft Foundry.
- Needs a **local microphone** — no cloud or SSH sessions.
- On WSL, needs **WSLg** (WSL2 from the Microsoft Store); otherwise use native Windows.
- Transcription doesn't use tokens or count toward `/usage`.
- Recording uses a native module; Linux falls back to `arecord` or SoX.
- The VS Code extension supports it too, but not in Remote/SSH/Dev Containers/Codespaces.

### Enabling
`/voice` toggles (runs a mic check; macOS may ask permission). `/voice hold`, `/voice tap`, `/voice off`. Persist via settings: `"voice": { "enabled": true, "mode": "tap" }`. A footer hint appears for the first three sessions. Recognition is tuned for coding terms and gets your project and branch name as hints.

### Hold mode (default)
Push-to-talk on Space. Detection relies on key-repeat, so there's a short warmup ("keep holding…" → "listening…"); stray spaces typed during warmup are removed. A single tap still types a space. Text shows dimmed while you speak and is inserted at the cursor on release. Optional `"autoSubmit": true` sends on release if ≥3 words. To skip warmup use tap mode or bind a modifier combo like `meta+k`.

### Tap mode
Tap to start (only when prompt is empty), tap again to stop and send. ≥3 words auto-submits; shorter transcripts are inserted but not sent. Footer shows "● REC · tap to send". Recording also stops on send/edit, after 60 s of no recognized words, or after 10 minutes. A stopped recording leaves words unsent: press Enter, or put the cursor at the end and tap again to add more. Footer "dictation stopped…" messages explain why (no words, 10 m limit, lost connection, lost mic, lost focus, terminal detached, prompt changed).

### Cancel
Ctrl+C (with nothing else open) cancels, discards the transcript and restores the previous prompt, without interrupting Claude or clearing the prompt.

### Language
Uses the same `language` setting as Claude's responses (e.g. `"language": "japanese"`); empty means English. VS Code falls back to `accessibility.voice.speechLanguage`. Unsupported languages fall back to English for dictation only.

### Rebinding
`voice:pushToTalk` in the `Chat` context (default Space). One key only — a custom key replaces Space. Avoid bare letters in hold mode (they type during warmup). Caps Lock can't be bound.

### Troubleshooting (grouped)
- **Auth:** needs a claude.ai sign-in; `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `apiKeyHelper` or third-party providers take precedence — remove and restart, or `/login`. Org policy may disable it.
- **Mic/permissions:** grant mic access in macOS/Windows privacy settings; if the terminal isn't listed on macOS, `tccutil reset Microphone <bundle-id>`, fully quit (Cmd+Q) and relaunch.
- **Linux/WSL:** install SoX; on WSL use `sudo apt install sox libsox-fmt-pulse` (PulseAudio backend).
- **Repeated failures:** three failures in 10 s pause voice for 10 s.
- **Hold not detected:** OS key-repeat may be off — switch to tap mode.
- **Silence vs network:** "No audio detected" = input device; "Voice connection failed" = network; HTTP 4xx rejection = stale login or proxy; TLS-inspecting proxies cause certificate errors.
- **No speech detected / wrong language:** speak closer, cut noise, set the right language.
- **VS Code panel:** limits shrink to 15 s / 2 min when the panel is hidden.

**Flag:** some sentences in the captured page are truncated (e.g. "To dictate outside INSERT, or in hold mode from the transcript viewer," ends abruptly; the cancel section names "both keys" but only Ctrl+C survives in the capture). Also, older limits (15 s / 2 min) still apply to the hidden VS Code panel, which can be confused with the pre-v2.1.332 CLI limits.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Voice dictation | Speak prompts; transcribed live | Talking instead of typing |
| 2 | `/voice` | Toggle dictation on/off | The microphone switch |
| 3 | Hold mode | Record while key held (default) | Walkie-talkie: hold to talk |
| 4 | Tap mode | Tap to start, tap to send | Press once to start, once to stop |
| 5 | `voice:pushToTalk` | Action bound to the dictation key | The talk button's name |
| 6 | Space default | Default dictation key | The big bar is the talk button |
| 7 | Warmup | Delay while hold is detected via key-repeat | Making sure you really mean to hold |
| 8 | Key-repeat | Terminal sends repeated key events when held | The key saying "still pressed!" |
| 9 | Live transcript | Dimmed text while speaking | Words appearing as you talk |
| 10 | Insert at cursor | Transcript goes where the cursor is | Words land where your finger points |
| 11 | `autoSubmit` | Send on release if ≥3 words | Auto-mailing the letter when done |
| 12 | Three-word threshold | Minimum words to auto-send | Too short? Don't send |
| 13 | 60 s silence stop | Stops after a minute with no words | Mic naps if nobody talks |
| 14 | 10-minute cap | Maximum recording length | Story time has a limit |
| 15 | Resume recording | Tap again at end of unsent words | Keep telling the story |
| 16 | Ctrl+C cancel | Discard and restore prompt | Erase what you just said |
| 17 | Claude.ai account requirement | Only works with claude.ai sign-in | Need the right membership card |
| 18 | Cloud transcription | Audio sent to Anthropic servers | Your voice goes to a helper far away |
| 19 | No token cost | Doesn't count toward usage | Talking is free |
| 20 | Local mic only | No SSH/cloud sessions | The mic must be on your own computer |
| 21 | WSLg | GUI/audio layer for WSL2 | A bridge so Linux can hear Windows' mic |
| 22 | SoX / arecord | Linux fallback recorders | Backup tape recorders |
| 23 | `libsox-fmt-pulse` | SoX PulseAudio backend for WSL | The right plug for WSL's speaker system |
| 24 | `language` setting | Sets dictation & response language | Telling Claude which language you speak |
| 25 | Coding vocabulary hints | Project and branch names aid recognition | Claude knows your project words |
| 26 | Auth precedence | API keys/providers override claude.ai login | The other card gets used first |
| 27 | `tccutil reset Microphone` | Reset macOS mic permission | Asking the Mac to ask again |
| 28 | Failure pause | 3 failures in 10 s → pause | Taking a breather after tripping |
| 29 | Modifier binding | e.g. `meta+k` starts instantly | A special button with no wait |
| 30 | Settings `voice` object | `enabled`, `mode`, `autoSubmit` | The saved mic preferences |

## Frameworks and mental models

**1. Hold vs tap**

| | Hold | Tap |
|---|---|---|
| Start | Hold Space (warmup) | Tap Space on empty prompt |
| Stop | Release | Tap again / auto-stop |
| Auto-send | Only with `autoSubmit` (≥3 words) | Yes if ≥3 words |
| Needs key-repeat | Yes | No |

**2. Requirements checklist**
```
claude.ai sign-in? ── no → /login, remove API key/provider
local mic? ── no → not in SSH/cloud
WSL? ── needs WSLg + sox libsox-fmt-pulse
mic permission? ── grant in OS settings
```

**3. Tap-mode recording lifecycle**
```
tap → ● REC → tap → transcript → ≥3 words? send : keep in prompt
            ↘ auto-stop (60 s silence / 10 min / focus lost / prompt edited)
                → words kept unsent → Enter or tap to resume
```

**4. Error triage**

| Message | Likely cause |
|---|---|
| No audio detected | Wrong/muted input device |
| Voice connection failed | Network |
| WebSocket rejected HTTP 4xx | Stale login, proxy |
| No speech detected | Noise, distance, wrong language |
| Failing repeatedly, paused | No capture device / permission |

**5. Picking a dictation key**

| Key type | Hold mode | Tap mode |
|---|---|---|
| Space | ✔ (warmup) | ✔ |
| Modifier combo (`meta+k`) | ✔ no warmup | ✔ |
| Bare letter | ✘ types during warmup | ✔ |
| Caps Lock | ✘ unbindable | ✘ |

## Short quotes
1. "Audio is not processed locally." — *Requirements*
2. "Transcription does not consume Claude messages or tokens" — *Requirements*
3. "Hold mode is push-to-talk" — *Hold to record*
4. "tap once to start, speak, then tap again to send the prompt." — *Tap to record and send*
5. "voice:pushToTalk action uses one key at a time." — *Rebind the dictation key*

## Q&A
1. **How do you turn dictation on?** `/voice` (or `/voice hold` / `/voice tap`).
2. **Is audio processed locally?** No, it's streamed to Anthropic.
3. **Which auth works?** Only a claude.ai account sign-in.
4. **Does it work over SSH?** No, it needs a local mic.
5. **Does dictation cost tokens?** No.
6. **What's the default mode and key?** Hold mode, Space.
7. **Why is there a delay in hold mode?** Hold is detected via key-repeat, causing warmup.
8. **How do you avoid warmup?** Tap mode or a modifier binding like `meta+k`.
9. **When does tap mode auto-submit?** When the transcript has three or more words.
10. **When does a tap recording stop by itself?** 60 s without words, 10 minutes total, or on send/edit/focus loss.
11. **How do you cancel a dictation?** Ctrl+C with no dialog open.
12. **How do you change the dictation language?** Set `language` in `/config` or settings.
13. **How do you make it persist in settings?** `"voice": {"enabled": true, "mode": "tap"}`.
14. **Why might `/voice` say it needs a subscription while signed in?** An API key, auth token, `apiKeyHelper` or provider overrides the claude.ai login.
15. **Fix for WSL "no working audio recorder"?** `sudo apt install sox libsox-fmt-pulse`.
16. **Terminal missing from macOS mic settings?** `tccutil reset Microphone <bundle-id>`, quit with Cmd+Q, relaunch, run `/voice`.

## Flashcards

| Front | Back |
|---|---|
| Toggle voice | `/voice` |
| Disable voice | `/voice off` |
| Default mode | Hold |
| Default key | Space |
| Action name | `voice:pushToTalk` |
| Context of binding | `Chat` |
| Auto-send threshold | 3 words |
| Silence auto-stop | 60 seconds |
| Max recording | 10 minutes |
| Cancel key | Ctrl+C |
| Auto-send in hold mode | `"autoSubmit": true` |
| Required account | Claude.ai |
| WSL requirement | WSLg |
| WSL SoX package | `libsox-fmt-pulse` |
| Language setting key | `language` |
| Default language | English |
| Failure pause trigger | 3 failures in 10 s |
| macOS permission reset | `tccutil reset Microphone <bundle-id>` |
| Unbindable key | Caps Lock |
| Token cost | None |
