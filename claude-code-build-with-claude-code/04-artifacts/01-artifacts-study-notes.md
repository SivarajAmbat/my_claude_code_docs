# Share session output as artifacts — Study Notes

> **Source:** [Share session output as artifacts – Claude Code Docs](https://code.claude.com/docs/en/artifacts)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.
> **Source caveat:** Some link targets and setting names were missing from the captured text (e.g. the admin settings paths). The page says standalone Claude Design closes by 14 Dec 2026, which is the day after this capture, so that migration section may be out of date soon.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What an artifact is
An artifact is a live, interactive web page that Claude Code publishes from your session to a private claude.ai URL. It updates in place as the session goes on and can be shared. It needs a Pro, Max, Ultra, Team or Enterprise plan and a `/login` claude.ai session.

### When to use one (and not)
Use it when the output is easier to look at than to read: annotated PR walkthroughs, dashboards, side-by-side options, live investigation timelines, a link instead of a Slack paste, or a status board fed by MCP connectors. It's **not** a hosted app: one self-contained page, no backend, no multiple routes.

### Creating and reopening
Claude may publish on its own, or you ask ("make an artifact that…"). After the first publish, the URL is printed and the browser opens. `Ctrl+]` reopens the latest artifact; a ⧉ pill under the prompt lists them; `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` stops the auto-open. Claude picks a title and tab icon (you can ask for specific ones). A local HTML file instead of a link means artifacts aren't available for this session.

### Approval rules
New artifacts from your own prompt usually publish without a prompt. You're asked first in plan mode, when the page declares runtime capabilities (connectors, downloads), for public artifacts (before changes and comment replies), for publishes triggered by a scheduled task, for files Claude can't read without approval, or for small edits to files that need approval in Manual/acceptEdits mode. Use `/add-dir` to let Claude read files outside the working dirs.

### Updating, finding, sharing
- Ask Claude to revise and it republishes to the same URL; from another session, give it the URL. One-step edits can be turned off with `CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS=0` (restart needed).
- `/artifacts` lists yours and shared ones (Enter attach/open, `o` open, `c` copy link, `d` delete permanently).
- New artifacts are private. Share from the page header: specific people/whole org or shared folders (Team/Enterprise), or publicly (Owner must allow it on Team/Enterprise). Public viewers outside your org see an "unverified" label instead of your name.
- Anchors such as `#overview` link to specific tabs.
- Editors (Team/Enterprise) republish via Claude; stale copies are refused and merged onto the newer version.

### Reading and comments
Claude can read artifacts shared with you; extra approvals apply for offline cloud sessions, other orgs' public artifacts, unconfirmed owners, and plan mode. Commenters can leave threads; a thread is "activated" for Claude by ticking Send to Claude or mentioning `@claude`. Claude only replies to activated threads, shown as "Claude · via <you>". Claude watches published artifacts and can answer automatically depending on permission mode. Stop it with `Ctrl+C` at an empty prompt (pause), stopping the task in `/tasks`, or `Ctrl+X Ctrl+K` twice (stops for the session). Other editors are rate-limited to 60 activations per hour.

### Live data and downloads
From v2.1.209, pages can call claude.ai MCP connectors on each view (local `.mcp.json` servers only help during build). Calls run as the **viewer's** account, after the viewer approves; missing connectors just leave sections empty — ask for fallback messages. Anonymous public viewers get no live data. Downloads (CSV, PNG) must use the declared downloads capability; page-initiated `blob:` downloads are blocked; viewers need a role above Viewer.

### What you can build
Annotated change walkthroughs, alternative comparisons, interactive tuning sliders, editors with a "copy as prompt" export back to the session, progress checklists. Design: Claude looks for your design system (tokens in CLAUDE.md or a theme file) — your prompt beats your design system, which beats Claude's defaults. Fonts from Google Fonts or inlined with fallbacks.

### Templates, Design, Docs, design-sync
claude.ai artifact templates (Design, Docs, Sheets, Whiteboards, Data…) work from Claude Code if enabled. `/design <brief>` drafts artboards on a Claude Design canvas (PNG/PDF export). Claude Docs is a connector; shared documents go there, repo docs stay files. `/design-sync` publishes a React design system's components as an artifact; commit `.design-sync/artifact.json`. Limits: 4,080 files and 256 MiB.

### Page constraints and cost
Strict CSP: only Google Fonts and a few CDNs (cdnjs, Tailwind, jQuery, unpkg, Plotly, some jsDelivr paths); no other fetches, so everything is inlined and images become data URIs. Source must be `.html`, `.htm` or `.md` in UTF-8 (or UTF-16LE with BOM); network-share paths refused; max 16 MiB rendered. Styled pages cost more output tokens — prefer SVG/CSS, skip unneeded interactivity, summarise big data.

### Availability and turning off
Needs claude.ai auth (not API key/gateway/cloud-provider creds), Anthropic API (not Bedrock, Agent Platform, Foundry), no CMEK/HIPAA/ZDR, and CLI or desktop app. Off by default in Agent SDK, GitHub Action, `-p` and MCP-server contexts. Disable via `/config`, `"enableArtifact": false`, `CLAUDE_CODE_DISABLE_ARTIFACT=1`, or denying `Artifact`. Admins: org toggle, separate artifact-connectors toggle, external sharing, retention (Enterprise), Compliance API, and allowlist `*.claudeusercontent.com`.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Artifact | Live web page published from a session to claude.ai | A poster Claude draws and pins online |
| 2 | Private by default | Only you see it until shared | Your drawing stays in your folder |
| 3 | Republish | Update the same URL with new content | Redrawing the same poster |
| 4 | `Ctrl+]` | Reopen the latest artifact | The "show me again" button |
| 5 | ⧉ pill | Prompt indicator listing session artifacts | A little badge counting your posters |
| 6 | `/artifacts` | List, open, copy or delete artifacts | Your poster drawer |
| 7 | `CLAUDE_CODE_ARTIFACT_AUTO_OPEN` | `0` stops the browser auto-opening | Don't pop the poster in my face |
| 8 | Publish approval | Prompts in plan mode, capabilities, public, scheduled | Asking "can I hang this up?" |
| 9 | Runtime capabilities | Declared connector calls or downloads | Telling the teacher the poster has moving parts |
| 10 | One-step update | Small file edit + publish together | Fix the drawing and hang it in one go |
| 11 | `CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS` | `0` turns off one-step updates | "Do it in two steps please" |
| 12 | Share control | Page header button to set audience | Choosing who sees your poster |
| 13 | Public link | Anyone can view, no sign-in | Poster in the town square |
| 14 | Unverified label | Shown to outsiders instead of your name | A sticker saying "made by a visitor" |
| 15 | View anchor | `#section` link to a tab | Pointing to one corner of the poster |
| 16 | Editor role | Can republish via Claude | A friend who can draw on it too |
| 17 | Stale-copy refusal | Older copy publishes get merged first | Don't paint over your friend's new bits |
| 18 | Commenter role | Can leave comment threads | Friends who stick notes on it |
| 19 | Activated thread | Comment sent to Claude or `@claude` | Ringing Claude's bell on a note |
| 20 | Comment watch | Session listens for new comments | Claude keeping an ear open |
| 21 | Connector-backed page | Calls claude.ai connectors on each load | A poster that updates itself |
| 22 | Viewer's account | Connector calls run as whoever views | Everyone sees through their own glasses |
| 23 | Fallback message | Text shown when a connector is missing | "Plug in X to see this part" |
| 24 | Downloads capability | Sanctioned way to save generated files | The official "take home a copy" button |
| 25 | Design tokens | Named colours, fonts, spacing | Your favourite crayon set |
| 26 | Precedence of style | Prompt > design system > Claude defaults | Your request beats the house rules |
| 27 | Artifact templates | Design, Docs, Sheets and others | Colouring-book outlines |
| 28 | `/design` | Draft UI artboards on a design canvas | Sketching on a big sheet |
| 29 | Claude Docs | claude.ai connector for shared documents | A shared notebook |
| 30 | `/design-sync` | Publish React components as a design system artifact | Taking photos of your LEGO pieces for others |
| 31 | `.design-sync/artifact.json` | Records which artifact to sync to | The address label |
| 32 | CSP | Content Security Policy limiting requests | A fence around the poster |
| 33 | Allowed CDNs | cdnjs, Tailwind, jQuery, unpkg, Plotly, jsDelivr | The only shops you can buy from |
| 34 | 16 MiB limit | Max rendered page size | The poster can't be too big |
| 35 | `enableArtifact` | Setting to turn artifacts on/off | The poster light switch |
| 36 | `*.claudeusercontent.com` | Sandboxed viewer origin to allowlist | The gallery building's address |
| 37 | Compliance API | Enterprise listing, audit and deletion | The museum's records office |

## Frameworks and mental models

**1. Artifact or not?**

| Output | Medium |
|---|---|
| Short answer, log, code | Terminal text |
| Visual, interactive, shareable page | Artifact |
| Multi-route tool with backend | Deploy your own app |
| Repo doc (README) | File in repo |
| Doc for people to read/edit | Claude Docs |

**2. Sharing ladder**
```
Private (you) → specific people / whole org (Team/Ent) → shared folder → public link
                                                                 (Owner must allow on Team/Ent)
```

**3. Who pays for connector calls?**
```
Viewer opens page → claude.ai asks viewer permission → call runs with VIEWER's connectors
   anonymous/public outsider → no live data
   live sharing on → calls run through YOUR account (check what's exposed!)
```

**4. Stopping comment auto-replies**

| Action | Scope | Undo |
|---|---|---|
| `Ctrl+C` at empty prompt | all watched artifacts | next message resumes |
| Stop task in `/tasks` | one artifact | ask Claude (not guaranteed) |
| `Ctrl+X Ctrl+K` ×2 in 3 s | all, rest of session | none |

**5. Page constraint checklist**
```
□ Only Google Fonts + allowed CDNs   □ Everything else inlined / data URIs
□ .html / .htm / .md, UTF-8          □ ≤ 16 MiB rendered
□ Downloads via capability            □ No backend, no auth
```

**6. Availability gate**

| Check | Must be |
|---|---|
| Plan | Pro / Max / Ultra / Team / Enterprise |
| Auth | claude.ai login |
| Provider | Anthropic API |
| Org policy | No CMEK, HIPAA, ZDR |
| Surface | CLI or desktop (not `-p`, SDK, Action by default) |

**7. Ways to disable (personal)**
`/config` row · `"enableArtifact": false` · `CLAUDE_CODE_DISABLE_ARTIFACT=1` · deny `Artifact`

## Short quotes
1. "An artifact is a capture of work: one self-contained page with no backend" — *What an artifact is not*
2. "the call uses the account of the person viewing the page, not the account of the person who published it" — *How connector calls work for viewers*
3. "Claude treats your design system as higher precedence than its own choices" — *Improve the visual design*
4. "The rendered page must be 16 MiB or smaller." — *Page constraints*

## Q&A
1. **What plans support artifacts?** Pro, Max, Ultra, Team and Enterprise.
2. **Who can see a new artifact?** Only you, until you share it.
3. **How do you reopen the most recent artifact?** Press `Ctrl+]`.
4. **Claude wrote a local HTML file instead of a link — why?** Artifacts aren't available in this session (plan, auth, provider or policy).
5. **When does publishing need approval?** Plan mode, declared capabilities, public artifacts, scheduled-task turns, and files needing approval.
6. **How do you update an artifact from another session?** Give Claude its URL or attach it from `/artifacts`.
7. **What does `d` do in `/artifacts`?** Permanently deletes an artifact you own; the link stops working for everyone.
8. **Whose connectors does a live dashboard use?** The viewer's.
9. **Can a published page call a local `.mcp.json` server?** No, only claude.ai connectors.
10. **Why do download links built with `blob:` fail?** The viewer blocks downloads the page starts; use the downloads capability.
11. **How does Claude know which comments to answer?** Only activated threads (Send to Claude or `@claude`).
12. **How do you keep artifacts on-brand?** Put design tokens in CLAUDE.md or a theme file.
13. **What external resources can a page load?** Google Fonts and a few CDNs; everything else must be inlined.
14. **How do you cut an artifact's token cost?** Use SVG/CSS instead of raster images, drop unneeded interactivity, summarise big data.
15. **Which providers can't publish artifacts?** Amazon Bedrock, Google Cloud's Agent Platform and Microsoft Foundry.
16. **What should teams commit after `/design-sync`?** `.design-sync/artifact.json`.
17. **What domain must restricted networks allowlist?** `*.claudeusercontent.com`.

## Flashcards

| Front | Back |
|---|---|
| Reopen latest artifact | `Ctrl+]` |
| List artifacts | `/artifacts` |
| Stop browser auto-open | `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` |
| Turn off one-step updates | `CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS=0` |
| Disable via env var | `CLAUDE_CODE_DISABLE_ARTIFACT=1` |
| Disable via setting | `"enableArtifact": false` |
| Permission rule to block | deny `Artifact` |
| `/artifacts` copy link key | `c` |
| `/artifacts` open in browser key | `o` |
| Activate a comment for Claude | Send to Claude checkbox or `@claude` |
| Pause auto-replies | `Ctrl+C` at an idle, empty prompt |
| Stop all replies for session | `Ctrl+X Ctrl+K` twice within 3 s |
| Min version for connector calls | v2.1.209 |
| Max rendered size | 16 MiB |
| Allowed source types | `.html`, `.htm`, `.md` |
| Draft a design canvas | `/design <brief>` |
| Sync a design system | `/design-sync` |
| design-sync limits | 4,080 files, 256 MiB |
| Viewer origin to allowlist | `*.claudeusercontent.com` |
| Compliance list endpoint | `GET /v1/compliance/apps/code/artifacts` |
| Style precedence | prompt > design system > Claude defaults |
| Editor-rate limit on comments | 60 per artifact per hour |
