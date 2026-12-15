# Troubleshoot PR Steward — Study Notes

> **Source:** [Troubleshoot PR Steward – Claude Code Docs](https://code.claude.com/docs/en/pr-steward-troubleshooting)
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

### First step
Look for a Steward comment on the PR. If there is one, match it to the tables; if not, work through the "didn't start" causes.

### Didn't start — silent causes
- **Comment ignored:** no 👀 reaction → it was an edit, or you lack write access. 👀 but no label → command wasn't at the start of a top-level comment; check other causes.
- **Skipped PRs:** draft (mark ready or use drafts toggle); fork/bot/no-write author (handle yourself); disable marker (remove, then `@claude steward`); another Claude session (e.g. auto-fix) already watching (turn auto-fix off, retry).
- **Settings:** repo Manual or your option Off/Only when tagged → comment `@claude steward`; teammate's option Off → ask them; off for repo/author → ask an Owner. The author's settings page shows a banner when the org turned Steward off or their account is excluded.
- **Burst of PRs:** comment `@claude steward`; retry later if still no label (implies rate limiting).

### Comments when it can't start (paraphrased)
Only write-access users can start; no extra usage available (Owner adds credits; auto-starts at next push or on re-ask); billing not set up (Owner toggles a repo's Steward setting away from Off and back); no environment chosen / unusable environment (Owner picks one); self-hosted runners below 2.1.317 (upgrade); generic couldn't start (retry); setup script failed (fix script); repo enabled in multiple Claude workspaces (keep in one org).

### Comments when it stops or pauses
Paused (credits ran out / billing unfinished → resumes on push/comment); spend cap reached (finish yourself or re-add label for a new session); model requests repeatedly declined (finish yourself or restart if allowed); settings no longer cover PR (Owner restores, then restart); N days of no human activity (restart).

### Auto-fix unavailable
In Steward repos the cloud session Auto-fix toggle is disabled; requests fail with "PR Steward is already watching this PR". To use auto-fix: set your own Steward option to Off (all repos) and stop Steward on already-watched PRs.

### Setup messages (Owner)
Connector not enabled → Organization settings > Connectors; repo missing → install the app via Organization settings > Git providers; can't push / needs write access → connect a pushing account; billing temporarily unavailable → retry; not available → check requirements, add a username if Listed users only; on but no repos → enable on a repo.

> ⚠️ Source note: one message refers to a "Claude workspace" while the rest of the docs say "Claude organization" — likely the same thing, inconsistent wording.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Comment-first triage | Check Steward's comments first | Read the note before guessing |
| 2 | 👀 reaction | Acknowledges a start command | Helper nods "I heard you" |
| 3 | Edited comment | Doesn't trigger | Changing your words doesn't ring the bell |
| 4 | Top-level comment | Command must start it | Shout at the front, not in a whisper thread |
| 5 | Draft skip | Drafts ignored by default | Rough drafts aren't checked |
| 6 | Fork/bot skip | Not served | Strangers' work isn't touched |
| 7 | Disable marker | Blocks start | "Do not disturb" sign |
| 8 | Competing session | Auto-fix already watching | Two babysitters can't share |
| 9 | Manual repo | Needs explicit call | Helper waits to be called |
| 10 | Teammate's Off | Their choice blocks you | Their toy, their rules |
| 11 | Settings banner | Shows org-off or excluded | A warning sign on the door |
| 12 | Burst limiting | Many PRs at once delays starts | Too many kids, wait your turn |
| 13 | No extra usage | Credits exhausted | Piggy bank empty |
| 14 | Billing not set up | Fixed by toggling a repo setting | Flip the switch to wake billing |
| 15 | Environment not picked | Owner must choose | No workshop chosen |
| 16 | Runner version | 2.1.317+ needed | Tools too old |
| 17 | Setup script failure | Environment script broken | Workshop door jammed |
| 18 | Multi-org conflict | Repo in more than one Claude org | Two schools claiming one kid |
| 19 | Paused | Resumes on next push/comment | Snack break |
| 20 | Spend cap stop | Session budget reached | Chore money used up |
| 21 | Declined requests stop | Model kept refusing | Helper stops knocking on a closed door |
| 22 | Settings no longer cover | Owner removed coverage | Name taken off the list |
| 23 | Inactivity stop | N days no human activity | Nobody's around, helper goes home |
| 24 | Auto-fix unavailable | Disabled where Steward works | Only one fixer allowed |
| 25 | Git providers | Where to install the app | The app shop in settings |

## Frameworks and mental models

**1. Triage flow**
```
Steward comment on PR? ── yes ─> look up comment table
        └─ no ─> 👀? ─ no ─> new comment + write access
                    └ yes ─> top-level? skipped PR? settings? burst?
```

**2. Start-failure owner**

| Fix needs | Who |
|---|---|
| Write access / re-comment | Developer |
| Credits, billing, environment, coverage | Owner |
| Runner upgrade | Self-hosted admin |
| Setup script | Environment editor |

**3. Pause vs stop**

| State | Resume |
|---|---|
| Paused | Automatic on next push/comment |
| Stopped (cap, declines, coverage, inactivity) | Re-label or `@claude steward` |

**4. Auto-fix vs Steward** — mutually exclusive per PR; turn yourself Off + stop Steward to use auto-fix.

**5. Setup message map** — connector → Connectors; missing repo → Git providers; push denied → better account.

## Short quotes
1. "Some causes leave nothing on the pull request, so check each of these sections." — *Didn't start*
2. "PR Steward is already watching this PR." — *Auto-fix is unavailable*
3. "A new session is billed as usual" — *Stops or pauses table*

## Q&A
1. **First thing to check?** Whether Steward posted a comment.
2. **No 👀 on your command means?** It was an edit or you lack write access.
3. **👀 but no label?** Command not at start of a top-level comment, or another cause.
4. **Why won't it start on a fork?** Fork PRs are skipped; handle them yourself.
5. **Auto-fix session already watching?** Turn off auto-fix, then `@claude steward`.
6. **Teammate's PR, they set Off?** Ask them to comment `@claude steward`.
7. **"Billing isn't set up" fix?** Owner switches a Steward-on repo to another mode and back.
8. **Self-hosted runner message?** Upgrade to Claude Code 2.1.317+.
9. **Repo in two Claude orgs?** Keep it in one.
10. **Paused — what next?** Owner adds credits; resumes on next push/comment.
11. **Cap reached — options?** Finish yourself or re-add the label for a new session.
12. **Inactivity stop?** Restart with label or comment.
13. **How to use auto-fix in a Steward repo?** Set your option Off and stop Steward on watched PRs.
14. **Repo missing in Add list?** Install the Claude GitHub App via Organization settings > Git providers and include it.
15. **"Not available for your organization"?** Check requirements; add a username if Listed users only.

## Flashcards

| Front | Back |
|---|---|
| Ack reaction | 👀 |
| Edits trigger? | No |
| Command placement | Start of top-level comment |
| Disable marker fix | Remove, then `@claude steward` |
| Competing watcher | Auto-fix session |
| Burst of PRs | Retry later |
| No credits | Owner adds credits / raises limit |
| Billing not set up | Toggle a repo's Steward setting |
| Runner min version | 2.1.317 |
| Multi-org | Keep repo in one org |
| Paused resume | Next push/comment |
| Cap stop | New session via label |
| Auto-fix error | "PR Steward is already watching this PR" |
| Connector off | Organization settings > Connectors |
| Missing repo | Organization settings > Git providers |
| On but idle | Enable on a repository |
