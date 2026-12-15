# Work with PR Steward on a pull request — Study Notes

> **Source:** [Work with PR Steward on a pull request – Claude Code Docs](https://code.claude.com/docs/en/pr-steward-pull-requests)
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

### What it adds to a PR
On github.com it posts as `claude[bot]`. Artifacts: `claude-pr-steward-watching` label (while watching), `claude-pr-steward-is-working` label (while working), an intro comment headed "Claude PR Steward", progress comments before/after each piece of work, and commits authored by `Claude <noreply@anthropic.com>`.

### Worked example (failing test)
Label + intro comment → test fails → working label + plan comment → possibly waits for other checks → pushes a commit and explains what changed and how to revert → removes working label, keeps watching. Wording varies because Claude writes it.

### Changing behavior — three scopes
- One PR: a comment starting `@claude`.
- All your PRs: personal settings at Settings > Code on claude.ai.
- Whole repo: `.claude/skills/steward/SKILL.md` on the default branch.

### Defaults (paraphrased)
Fix touched-code failures; re-run flaky jobs once under narrow conditions; merge base on conflicts (sometimes when behind); regenerate lockfiles/generated files; small review asks → push + resolve; big asks → reply only unless the change is specified; Code Review optional findings → reply + resolve, no push; chooses its own approach.

### Personal options
Off, Only when tagged, Act on its own, Customize. The page initially *shows* Act on its own, but until you choose, each repo's setting applies. Settings are read at start time.
- **Customize** toggles: Failing CI and merge conflicts; Findings from Code Review and other bots; Reviewer comments (+ Reply and resolve threads); Include your draft PRs. Plus **Update your branch from the base**: When it falls behind / Only on conflicts / Never. Choosing Customize can make Steward start by itself where it didn't before.
- **Instructions for Steward:** up to 1,000 characters.

### Repo file
`.claude/skills/steward/SKILL.md` with frontmatter (`name`, `description`, `user-invocable: false`, `disable-model-invocation: true`) and bullet rules. Also reads `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/`, `AGENTS.md` from the default branch. `/ship` and `/steward` read the same file (from your checkout).

### Priority
Start decision: your option + drafts toggle, before any instructions. After start: repo SKILL.md beats your settings; your PR comments beat your settings; a stop/hold comment beats the repo file too.

### Start/stop commands
`@claude stop` (whole comment), `@claude steward stop`, `@claude unwatch`, `@claude steward`; aliases `@claude babysit`, `@claude watch` and their `stop` forms. Must start a top-level comment. Stopped stays stopped until restarted.

### Undo, opt-out, permissions
Undo: stop first, then revert Claude's commits (else it may redo the fix). Opt out at creation with `<!-- claude-pr-steward-disable -->` in the description. Start via comment/label needs write access; removing the label works for anyone GitHub permits.

> ⚠️ Source note: the settings page "shows Act on its own as selected" yet behaves as repo-default until you pick — a UI/behavior mismatch worth remembering.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `claude[bot]` | Account Steward posts as | The helper's username |
| 2 | Watching label | Shows active watch | "I'm babysitting" sticker |
| 3 | `claude-pr-steward-is-working` | Shows active work | "Busy now" sign |
| 4 | Intro comment | First comment on start | Helper says hello |
| 5 | Progress comment | Before/after each piece of work | Helper's diary note |
| 6 | Claude commits | Author `Claude <noreply@anthropic.com>` | Helper's signature on fixes |
| 7 | Waiting before push | Holds while checks run | Waiting for the paint to dry |
| 8 | `@claude` comment | Per-PR instruction | Whispering a request |
| 9 | Personal settings | Settings > Code on claude.ai | Your own house rules |
| 10 | Repo SKILL.md | `.claude/skills/steward/SKILL.md` | Classroom rules poster |
| 11 | Flaky re-run | One retry under narrow conditions | Trying the jammed door once more |
| 12 | Lockfile regeneration | Rebuilds generated files | Re-printing the list, not hand-editing |
| 13 | Optional findings | Reply + resolve, no push | Noting tiny suggestions |
| 14 | Off option | Starts only when you call it | Helper waits for you |
| 15 | Only when tagged | You or teammates call it | Anyone with a key can call it |
| 16 | Act on its own | Auto, even in Manual repos | Helper comes uninvited |
| 17 | Customize | Repo start rules + chosen work | Pick which chores |
| 18 | Include your draft PRs | Drafts toggle | Help with rough drafts |
| 19 | Update your branch from the base | Behind / conflicts / never | When to catch up with the main road |
| 20 | 1,000-character instructions | Personal standing instructions | A short sticky note |
| 21 | Instruction files | CLAUDE.md, rules, AGENTS.md from default branch | Other posters it reads |
| 22 | Priority rules | File > settings; comments > settings; stop > all | Whose rule wins |
| 23 | Stop commands | `@claude stop`, `unwatch`, etc. | Saying "stop please" |
| 24 | Aliases | `babysit`, `watch` | Nicknames for the same command |
| 25 | Undo order | Stop, then revert | Turn off the tap before mopping |
| 26 | Disable marker | `<!-- claude-pr-steward-disable -->` | "Do not disturb" sign |
| 27 | Write access | Needed to start | Only class members can ring the bell |

## Frameworks and mental models

**1. PR artifacts timeline**
```
start: watching label + intro ─> work: is-working label + plan ─> push commit + progress ─> idle: remove is-working
```

**2. Instruction scopes**

| Scope | Mechanism |
|---|---|
| One PR | `@claude …` comment |
| Your PRs | Settings > Code |
| Repo | `.claude/skills/steward/SKILL.md` |

**3. Personal start options**

| Option | Auto-start? |
|---|---|
| Off | No (only you) |
| Only when tagged | No (anyone w/ write) |
| Act on its own | Yes, even Manual repos |
| Customize | Per repo setting |

**4. Priority ladder (after start)**
```
Stop/hold comment  >  repo SKILL.md  >  your PR comments  >  your settings
```
(Comments beat settings; file beats settings; only a stop/hold comment beats the file.)

**5. Safe undo** — stop → revert → (optional) restart.

## Short quotes
1. "After you revert a fix, PR Steward can make the same fix again." — *Undo a fix*
2. "PR Steward stays stopped when you push or comment later." — *Start or stop on one PR*
3. "PR Steward reads your settings when it starts on a pull request." — *Turn off or limit*
4. "Make the command the whole comment" (for `@claude stop`). — *Start or stop table*

## Q&A
1. **Which account posts Steward's comments on github.com?** `claude[bot]`.
2. **Which two labels does it use?** `claude-pr-steward-watching` and `claude-pr-steward-is-working`.
3. **Who authors its commits?** `Claude <noreply@anthropic.com>`.
4. **Three ways to change its behavior?** PR comment, personal settings, repo SKILL.md.
5. **How does it handle a big design request?** Replies only, unless the reviewer specifies the change.
6. **What is Customize's side effect?** Starts follow repo settings, so it may auto-start.
7. **Max length of personal instructions?** 1,000 characters.
8. **Branch-update choices?** When it falls behind, Only on conflicts, Never.
9. **Where is the repo file and which branch counts?** `.claude/skills/steward/SKILL.md` on the default branch.
10. **Which wins: repo file or personal settings?** The repo file.
11. **What beats the repo file?** A comment asking it to stop or hold off.
12. **How do you undo a fix safely?** Stop Steward, then revert its commits.
13. **How do you prevent it from ever starting on a PR?** Add the disable marker to the description at creation.
14. **Who can stop it by removing the label?** Anyone GitHub lets remove labels.
15. **Other commands that read the same SKILL.md?** `/ship` and `/steward`.

## Flashcards

| Front | Back |
|---|---|
| Bot account | `claude[bot]` |
| Busy label | `claude-pr-steward-is-working` |
| Commit author | `Claude <noreply@anthropic.com>` |
| Repo rules file | `.claude/skills/steward/SKILL.md` |
| Personal settings path | Settings > Code on claude.ai |
| Instruction limit | 1,000 chars |
| Start command | `@claude steward` |
| Stop (whole comment) | `@claude stop` |
| Other stop | `@claude steward stop`, `@claude unwatch` |
| Aliases | `babysit`, `watch` |
| Disable marker | `<!-- claude-pr-steward-disable -->` |
| Undo order | Stop, then revert |
| Flaky check default | Re-run once |
| Optional findings | Reply + resolve, no push |
| File vs settings | File wins |
| Start permission | Write access |
