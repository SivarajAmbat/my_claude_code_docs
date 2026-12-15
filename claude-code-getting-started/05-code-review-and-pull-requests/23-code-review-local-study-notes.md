# Review locally with /code-review — Study Notes

> **Source:** [Review locally with /code-review – Claude Code Docs](https://code.claude.com/docs/en/code-review-local)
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
`/code-review` (alias `/review`) reviews your branch's changes for correctness bugs and reports findings in the conversation. Works on every plan and bills like the rest of your session. The managed, every-PR-on-GitHub product is a separate thing called Code Review.

### Basic flow
Run `/code-review`; in a terminal it runs as a background subagent with its own context, so your conversation stays clean. Findings arrive when done. Flags: `--fix` applies findings to your working tree (via your permission mode); `--comment` posts inline comments on a GitHub PR or one note on a GitLab MR.

### Choosing a target
Type it after effort and flags: nothing (branch + uncommitted), `HEAD~15..HEAD`, `main...my-feature`, `abc1234^..abc1234`, a PR number, or a path such as `src/auth`. With no target it compares against the upstream, else `main`, else the previous commit.

### What it reads and edits
Without `--fix`, report only. A background `--fix` edits outside session checkpoints, so `/rewind` won't undo them — use git. It follows `CLAUDE.md` (even in `-p`), the root `REVIEW.md` from origin's default branch as of last fetch (v2.1.333+), and subdirectory `REVIEW.md` files for changed folders (v2.1.334+).

### Reporting
Text in terminal and `-p` runs; host apps can request a structured findings list (file, one-line summary, category tag). Later fixes are re-reported and marked fixed / skipped / no change needed.

### Tuning
`--post` (ultra cloud review of a github.com PR; preselects posting), `--max-findings <n|all|default>` (sticky across reviews except in `-p`; ReportFindings caps at 32). Effort: `low` = fewest, most confident findings; `medium`…`max` = broader. Last typed level is remembered across sessions; `-p` and `ultra` don't update it; never-typed means session effort.

### GitLab
`--comment` uses the `glab` CLI (v2.1.257+); without it findings print locally. Use a URL or `!123`; bare numbers only work when origin is gitlab.com.

### Argument parsing
With `ultra`, a single word = base branch/PR, longer text = a note. Without `ultra`, everything left is the target — even something like `/fix-issue 123`, which is not loaded as a second skill.

### Foreground runs
`-p`/Agent SDK (except ultra), `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`, or running it again while one is in progress.

### Claude-initiated reviews
Claude may run it when you ask in plain words or from a session-scoped scheduled task (never ultra). Restrict to manual use with `skillOverrides` → `"code-review": "user-invocable-only"`.

### Ultrareview escalation
`/code-review ultra --fix` runs the cloud multi-agent review, then applies findings. Compares to default branch (or a named base); needs claude.ai auth; unavailable on Bedrock, Google's Agent Platform, Foundry, ZDR or HIPAA orgs (falls back to local) and CMEK orgs. Scripts use `claude ultrareview`.

### Extending
It's a bundled skill (no SKILL.md to edit). Add rules in `CLAUDE.md`, replace with your own `code-review` skill, write a reviewer subagent, or use `/simplify` (cleanup, applies fixes) and `/verify` (runs the app). `/simplify` was the old name before v2.1.147; scripts should switch to `/code-review --fix`.

**Source inconsistency flagged:** the old-name note says the command "was named /simplify before v2.1.147", yet `/simplify` is also listed as a current separate command — likely meaning bug-finding moved out of `/simplify`. Some link text is missing in the fetched page (e.g. "see ." for targets).

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `/code-review` | Local bug-focused review of your changes | A friend checking your homework |
| 2 | `/review` | Alias | Same friend, nickname |
| 3 | Code Review (managed) | Org service reviewing every GitHub PR | The school's official checker |
| 4 | Background subagent | Review runs in its own context | A helper in another room |
| 5 | `--fix` | Apply findings to working tree | Friend fixes mistakes too |
| 6 | `--comment` | Post findings to PR/MR | Writing notes on the paper |
| 7 | Review target | PR, branch, path or revision range | Which page to check |
| 8 | Revision range | e.g. `HEAD~15..HEAD` | Pages 1 to 15 |
| 9 | Three-dot compare | `main...my-feature` | What's new in your copy |
| 10 | Default target | Commits ahead of upstream + uncommitted | Everything you changed |
| 11 | Fallback base | main or previous commit | If no teacher copy, use the last page |
| 12 | Checkpoint gap | Background `--fix` edits skip `/rewind` | Undo button can't reach it |
| 13 | CLAUDE.md | Project rules the review follows | The class rules poster |
| 14 | Root REVIEW.md | Review rules from origin default branch | The checker's own rulebook |
| 15 | Subdirectory REVIEW.md | Per-folder review rules | Rules for each room |
| 16 | Findings list | Structured entries for host apps | A neat checklist |
| 17 | Category tag | e.g. correctness | Colour sticker on each mistake |
| 18 | Fixed/skipped/no change | Status after follow-up | Ticks next to each item |
| 19 | `--max-findings` | Cap or lift finding count | How many mistakes to list |
| 20 | ReportFindings cap | At most 32 | Checklist only has 32 lines |
| 21 | Effort level | low…max coverage vs confidence | How carefully to look |
| 22 | Remembered effort | Last typed level reused | It remembers how picky you like it |
| 23 | `--post` | Preselect posting for ultra PR reviews | Ticking "send it" in advance |
| 24 | `glab` | GitLab CLI used for MR notes | GitLab's mailman |
| 25 | `!123` | GitLab MR reference | GitLab's ticket number |
| 26 | Note text (ultra) | Multi-word text becomes context | A sticky note for the checker |
| 27 | Foreground mode | `-p`, env var, or re-run | Doing it while you wait |
| 28 | `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | Forces foreground | No helpers in other rooms |
| 29 | `user-invocable-only` | Only you can start it | Only you ring the bell |
| 30 | `/code-review ultra` | Cloud multi-agent review | Calling in the expert team |
| 31 | Bundled skill | Built-in, no SKILL.md on disk | A toy glued shut |
| 32 | `/simplify`, `/verify` | Cleanup-with-fixes; run app to confirm | Tidy up; try it out |

## Frameworks and mental models

**1. Command shape**
```
/code-review [effort] [flags] [target]
```

**2. Target cheat table**

| Want | Type |
|---|---|
| Current branch | (nothing) |
| Last N commits | `HEAD~N..HEAD` |
| Branch vs branch | `a...b` |
| One commit | `sha^..sha` |
| PR | number |
| Folder | path |

**3. Effort dial**
```
low  ---- medium ---- high ---- xhigh ---- max
fewer, surer          ->          broader coverage
```

**4. Background vs foreground**

| Mode | `/rewind` undoes `--fix`? |
|---|---|
| Background (default terminal) | No — use git |
| Foreground | Yes |

**5. Local vs ultra**

| | `/code-review` | `ultra` |
|---|---|---|
| Where | Your session | Cloud |
| Auth | Any | claude.ai |
| Scripted | `-p` | `claude ultrareview` |

## Short quotes
1. "/review is an alias of /code-review" — *Intro*
2. "the review follows your CLAUDE.md, including in a non-interactive -p run." — *What the review reads and edits*
3. "At low, the review reports the findings it's most confident in" — *Tune effort and arguments*

## Q&A
1. **Does /code-review need a special plan?** No, any plan.
2. **Why doesn't it fill your conversation?** It runs as a background subagent.
3. **Review one commit?** `/code-review abc1234^..abc1234`.
4. **Default base without an upstream?** main, else previous commit.
5. **Can `/rewind` undo a background --fix?** Only files Claude already edited in conversation; use git for the rest.
6. **Which REVIEW.md is used?** Origin default branch's root file as of last fetch, plus subdirectory ones.
7. **What does `low` effort trade?** Coverage for confidence (fewer false positives).
8. **Is effort remembered?** Yes, last typed level, except `-p` and ultra.
9. **Posting to GitLab requires?** `glab` and v2.1.257+.
10. **How is `/code-review /fix-issue 123` parsed?** As target text, not a second skill.
11. **Force foreground?** `-p`, `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`, or re-run while one is running.
12. **Stop Claude auto-starting reviews?** `skillOverrides` code-review → user-invocable-only.
13. **Can a scheduled task run ultra?** No.
14. **Where is ultrareview unavailable?** Bedrock, Agent Platform, Foundry, ZDR, HIPAA, CMEK.
15. **Can you edit /code-review's SKILL.md?** No, it's bundled; use CLAUDE.md or replace the skill.

## Flashcards

| Front | Back |
|---|---|
| Alias | `/review` |
| Apply findings | `--fix` |
| Post findings | `--comment` |
| Last 15 commits | `HEAD~15..HEAD` |
| Review folder | `/code-review src/auth` |
| Lift finding limit | `--max-findings all` |
| Reset limit | `--max-findings default` |
| ReportFindings max | 32 |
| GitLab CLI | `glab` |
| GitLab MR ref | `!123` |
| Foreground env var | `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` |
| Manual-only override | `user-invocable-only` |
| Deep cloud review | `/code-review ultra` |
| Script ultra | `claude ultrareview` |
| Root REVIEW.md version | v2.1.333+ |
| Subdir REVIEW.md version | v2.1.334+ |
| Cleanup command | `/simplify` |
| Run app check | `/verify` |
| Measure reviews | `/eval-builder` |
