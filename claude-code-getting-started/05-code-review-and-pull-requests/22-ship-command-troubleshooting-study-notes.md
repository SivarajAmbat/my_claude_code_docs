# Troubleshoot /ship and /steward — Study Notes

> **Source:** [Troubleshoot /ship and /steward – Claude Code Docs](https://code.claude.com/docs/en/ship-command-troubleshooting)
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

### How the page is organized
A symptom-first lookup page: search for the words Claude Code printed, then jump to the matching section. Eight buckets: command missing, printed-a-message-and-stopped, nothing committed/pushed, no watch started, watch stopped, messages during a watch, unexpected PR results, and custom commands that clash.

### /ship isn't available
Not possible in cloud sessions — use the local CLI. Locally: `claude update` and restart (sometimes twice, since new features can need a second launch); run `/status` and remove `disableBundledSkills` or any `ship-local` override from your own settings (managed settings need an admin); make sure feature-flag fetching isn't disabled (e.g. `DISABLE_TELEMETRY`), noting third-party providers/gateways need v2.1.331+; and unset `CLAUDE_CODE_DISABLE_SHIP`. A "disabled via skillOverrides" message means remove that entry.

### Printed a message and didn't start
Typical causes: the session was spawned by another session; bad arguments (Usage line); it was not typed by you (from `claude -p`, a program, an accepted prompt suggestion, or a queued message); the disable variable is set; a plugin command shares the name (retype to run the built-in); plan mode (Shift+Tab out); or a `/login` is needed.

### GitHub CLI problems
`gh` missing or not signed in → install and `gh auth login`. On native Windows, if it's not found, fully quit the host app and sign in from a fresh terminal. For "couldn't tell me about a PR" check `gh pr view`; for GitHub Enterprise use `gh auth login --hostname HOST`.

### Nothing committed or pushed
- Public repo → commit yourself on a non-default branch.
- File names that suggest secrets (`.env`, `password.txt`) → commit yourself if safe, otherwise stash.
- Empty `.bashrc`/`.gitconfig` you didn't create → Linux/WSL2 sandbox placeholders; leave them until the sandboxed command ends.
- Changes to files that configure git, CI or agents (e.g. `.gitignore`) → commit yourself.
- Nothing to open a PR for, on the default branch (`git switch -c <branch>`), detached HEAD or mid-rebase → fix the branch state.
- Deny rules like `Bash(git push *)` → do the steps yourself; a watch needs commit and push too.
- PR already open but uncommitted work left off (public repo, auto-merge, merge in progress) or unpushed commits held back (e.g. a `password.txt`) → follow the `git push` line in the message.
- GitHub Enterprise and forks → open the PR yourself; forks also need a remote for the target repo.

### No watch started
Fix the cause, then `/steward` (no second review). Causes: no PR on the branch, branch not checked out, PR Steward label present, bypassPermissions mode, Remote Control on (pre-v2.1.333; disconnect via `/rc`), background session, empty/relative PATH entries or a PATH folder inside the checkout (e.g. an activated venv or `npx`), `gh` too old, deny rules, or a project hook (PreToolUse/PermissionRequest) that could approve commands. No watch can ever start if Windows lacks Git for Windows/v2.1.339, someone else opened the PR, or you can't push and others have engaged.

### A watch stopped
Read the "Stopped watching ... because" line. Reasons include cancellation (Esc/Ctrl+C or stopping in `/tasks`), resumed sessions (watches don't survive `claude --continue`), `/clear`/`/resume`/`/branch`, a new `/loop` or command, deny rules, the ~7-day limit, no next check-in set (error or declined prompt), plan mode, background, `/ship stop`, or a changed file the watch relies on — git config (`git push -u`, `git branch -u`, `git remote add`, even an editor like VS Code) or `.claude/settings.local.json` (written by "Yes, and don't ask again").

### Messages during a watch
"Not run · permission denied" = the fence or your rules refused a step. "there's a way around" = some rule/hook/plugin/sandbox lets commands past the fence. Skipped comments = no write access or unnamed bot. "has stalled" = idle watch ends within an hour. "terminal prompts disabled" = git needs a stored credential: `gh auth setup-git` on GitHub, or set a `credential.helper` elsewhere, then `git push --dry-run --no-verify origin HEAD` to save it, and restart with `/steward`.

### Unexpected PR results
Generic titles like "Update greet.py and 1 more" appear when there's no conversation to draw from. Pushes/replies before you saw them are normal in auto mode. Files like `CLAUDE.md` or Actions workflows are left out of the commit ("Not in the commit:"). `/ship` sets no upstream, so name the remote and branch when pushing.

### Custom /ship or /steward
Reserved names (`ship`, `ship-local`, `steward`) stop custom skills loading — rename them, or set `CLAUDE_CODE_DISABLE_SHIP=1` in `env` to keep yours. Don't touch the repo's `.claude/skills/steward/SKILL.md`, which is watch guidance.

**Source inconsistencies flagged:** several sentences in the fetched text are truncated (e.g. "reach GitHub through the GitHub CLI," ends abruptly; "type  at the Claude Code prompt" is missing `/tasks`; the pre-v2.1.331 unpushed-commits note trails off). Message names are sometimes run together ("Nothing committed or pushedNothing pushed..."). Verify exact message text on the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Symptom table | Index from what happened to the fixing section | A "where does it hurt?" chart |
| 2 | `claude update` | Updates the CLI | Getting the newest toy version |
| 3 | Second restart | New features may need two launches | Sometimes you have to knock twice |
| 4 | `/status` Setting sources | Lists which settings files loaded | Showing which rulebooks are open |
| 5 | `disableBundledSkills` | Setting that hides built-in skills | Locking the toy box |
| 6 | `CLAUDE_CODE_DISABLE_SHIP` | Env var turning off both commands | An off switch |
| 7 | Feature-flag fetching | Download of feature switches; `DISABLE_TELEMETRY` can block it | Getting the news about new toys |
| 8 | Typed-by-you rule | Commands only start from your own typed line | Only you can say the magic word |
| 9 | Queued message | Message waiting while Claude works; can't start /ship | Talking while the teacher is busy |
| 10 | Name clash | Plugin with same name; retype to run built-in | Two kids named Sam |
| 11 | `gh auth login --hostname HOST` | Sign in to GitHub Enterprise | A key for a different building |
| 12 | Secret-like filenames | `.env`, `password.txt` stop commits | A box labelled "secret" stays closed |
| 13 | Sandbox placeholder files | Empty dotfiles kept during sandboxed commands | Chairs saved for someone |
| 14 | Config-affecting files | `.gitignore`, CI, agent config — you commit | Rule papers only grown-ups sign |
| 15 | Detached HEAD | Not on a branch | Standing off the path |
| 16 | `git switch -c <branch>` | Make a new branch from here | Starting a new path |
| 17 | Held-back commits | Unpushed commits /ship refuses to push | A parcel stopped at the post office |
| 18 | PR Steward label | Shows the org agent owns the PR | A "taken" sign |
| 19 | Remote Control conflict | Blocked watches before v2.1.333 | Two remotes for one TV |
| 20 | PATH hygiene | No empty/relative/in-checkout entries | A clean map without blank spots |
| 21 | Approving hook | Project hook that could auto-approve; blocks watch | A stranger who says yes to everything |
| 22 | Stopped watching line | States why the watch ended | The note the babysitter leaves |
| 23 | Check-in | One round of Claude checking the PR | The babysitter peeking in |
| 24 | Watched files | git config, `settings.local.json` | Things that, if moved, end the shift |
| 25 | "Not run · permission denied" | Fence or rule refused a step | "Sorry, not allowed" |
| 26 | Way-around warning | A setting lets commands past the fence | A gap in the fence |
| 27 | Stalled | Watch stopped checking; ends within an hour if idle | Babysitter dozed off |
| 28 | `gh auth setup-git` | Lets git use gh's sign-in | Sharing one key ring |
| 29 | `credential.helper` | Git's stored-sign-in mechanism | A key safe |
| 30 | `git push --dry-run --no-verify origin HEAD` | Prompts once to save a sign-in | A practice push |
| 31 | No upstream | /ship doesn't set one; name remote + branch | No default address on the letter |
| 32 | Reserved names | `ship`, `ship-local`, `steward` | Names already taken in class |

## Frameworks and mental models

**1. Triage flow**
```
Command missing? -> update/settings/env var
Printed + stopped? -> read opening words
Ran, nothing pushed? -> repo/branch/filename/rules
No watch? -> fix cause -> /steward
Watch ended? -> read "Stopped watching ... because"
```

**2. "Typed by you" gate**

| Origin | Starts? |
|---|---|
| You type at prompt | Yes |
| `claude -p` / program | No |
| Accepted suggestion | No |
| Queued message | No |
| Spawned session | No |

**3. Watch-blocker categories**

| Category | Examples |
|---|---|
| PR/checkout | no PR, not checked out, Steward label |
| Session | bypassPermissions, background, PATH |
| Tool/rule/hook | old gh, deny rule, approving hook |

**4. Credential fix by message**

| Message | Fix |
|---|---|
| terminal prompts disabled (GitHub) | `gh auth setup-git` |
| terminal prompts disabled (other) | set helper + dry-run push |
| interactivity disabled | dry-run push |

**5. Restart recipe**
```
fix cause -> /steward [+botname] [origin/main]
```

## Short quotes
1. "To find a message that Claude Code printed, search this page for its words." — *Intro*
2. "Claude's messages call those limits 'the fence'" — *Messages during a watch*
3. "/ship sets no upstream." — *Pull request results that you didn't expect*

## Q&A
1. **Can you run /ship in a cloud session?** No, use the local CLI.
2. **Why restart twice?** A new feature can need a second start to appear.
3. **Which settings can hide /ship?** `disableBundledSkills` and a `ship-local` skillOverride.
4. **Why won't /ship run from `claude -p`?** It must be typed by you interactively.
5. **What if a plugin also defines /ship?** Retype the line to run the built-in.
6. **Fix for gh not found on Windows?** Quit the host app, `gh auth login` in a new terminal.
7. **Why did /ship refuse to commit `.env`?** Its name suggests a secret.
8. **What are mystery empty `.bashrc` files?** Linux/WSL2 sandbox placeholders.
9. **How to restart after fixing a cause?** `/steward`, which skips a second review.
10. **Does a watch survive `claude --continue`?** No.
11. **What does "Yes, and don't ask again" do to a watch?** Writes `settings.local.json`, ending it.
12. **Can VS Code end a watch?** Yes, by adding a setting to `.git/config`.
13. **What does "has stalled" mean?** Claude stopped checking; idle watch ends within an hour.
14. **How to fix "terminal prompts disabled" on GitHub?** `gh auth setup-git`.
15. **Why a generic PR title?** No conversation to write it from.
16. **How to keep a custom /ship?** Set `CLAUDE_CODE_DISABLE_SHIP=1` or rename it.

## Flashcards

| Front | Back |
|---|---|
| Update CLI | `claude update` |
| See loaded settings | `/status` |
| Disable ship env var | `CLAUDE_CODE_DISABLE_SHIP` |
| Leave plan mode | Shift+Tab |
| GHE sign-in | `gh auth login --hostname HOST` |
| See gh error | `gh pr view` |
| Move commits off default | `git switch -c <branch>` |
| Restart a watch | `/steward` |
| Disconnect Remote Control | `/rc` |
| Watch time limit | ~7 days |
| Stalled idle timeout | within an hour |
| Fence-refused message | Not run · permission denied |
| Git uses gh sign-in | `gh auth setup-git` |
| Save sign-in | `git push --dry-run --no-verify origin HEAD` |
| See rules | `/permissions` |
| Reserved names | ship, ship-local, steward |
| Push without upstream | `git push origin <branch>` |
| Files left out of commit | e.g. CLAUDE.md, Actions workflows |
