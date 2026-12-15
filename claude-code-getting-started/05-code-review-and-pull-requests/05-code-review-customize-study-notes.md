# Customize Code Review — Study Notes

> **Source:** [Customize Code Review – Claude Code Docs](https://code.claude.com/docs/en/code-review-customize)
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

### Two instruction files
- **CLAUDE.md** holds project-wide instructions used by every Claude Code task. Reviews flag changes that clearly violate them.
- **REVIEW.md** holds review-only instructions: what to flag, at what severity, and what to skip.
The review level and timing aren't set here. Those belong to an Owner.

### CLAUDE.md in reviews
The review reads the root CLAUDE.md plus the CLAUDE.md files in the parent directories of each changed file. A subdirectory's file applies only when the PR touches something under it.

### REVIEW.md
Sits at the repo root. The finder and verifier agents receive it alongside the default guidance, and the final writing step checks it before settling severity and the summary. On a protected branch you can add **subdirectory REVIEW.md** files with extra checks for that path. The local `/code-review` command also honours the root file, from Claude Code v2.1.333.

> ⚠️ **Flag:** the version "v2.1.333" looks unusually high or possibly a typo. Check it against the changelog.

### Skipped subdirectory files
A subdirectory REVIEW.md is ignored if it sits in or below a folder named after tests (`tests`, `__tests__`, `fixtures`, `snapshots`…), examples (`examples`, `demo`…), `generated`, or third-party code (`vendor`, `node_modules`, `third_party`, `site-packages`…). Matching is on whole folder names and ignores case. Subdirectory files for the changed paths must total 150,000 bytes or less, not counting the root file.

### Example REVIEW.md (paraphrased)
It narrows what counts as Important (broken behaviour, data leaks, unsafe migrations), caps nits at five, skips CI-enforced issues, generated files and lockfiles, and always checks that new API routes have tests, that logs contain no PII, and that queries are tenant-scoped.

### What to write (problem → fix)
- Wrong things marked Important → redefine 🔴 Important, or escalate (for example, CLAUDE.md violations become Important).
- Too many nits → cap 🟡 Nit comments.
- Noise on generated or CI-checked code → list paths or categories to skip, or set a higher bar ("only if near-certain and severe").
- A team rule isn't checked → add an always-check rule.
- Wrong findings → require evidence, such as a `file:line` citation.
Keep general context in CLAUDE.md. REVIEW.md changes what the review finds, not its format.

### Includes (`@file`)
A line in the root REVIEW.md that holds only `@name.md` is replaced by that file's contents. Rules:
- Files must sit at the root, beside REVIEW.md (except skill files).
- Names must match exactly with no spaces. A non-matching name stays as plain text and isn't reported.
- One level only: no nested includes, and Markdown links aren't includes.
- At most 8 files and 150,000 bytes combined. An oversize file is skipped whole.
- At most 64 Markdown links (http/https/mailto/# links excluded). Going over that skips the *entire* root REVIEW.md.
- Included files are read from the same commit as REVIEW.md, never from the PR.
Includes only expand from a **protected** branch. Otherwise the `@` line stays as text.

### Including a skill
Use `@.claude/skills/<folder>/SKILL.md`. It needs a protected branch, no spaces in the path, a regular file (no symlinks), a size of 30,000 bytes or less, at most 8 skill lines (repeats count again), and the line must sit outside code fences and unclosed HTML or pre blocks. Only the **body** reaches the review. Frontmatter is dropped, `!` commands become placeholders, and `$ARGUMENTS` stays literal. Supporting files aren't followed, and exclusions or nit caps in a skill aren't honoured. Some characters get swapped (brackets, `<`, `|`, `@`), so state character-dependent rules in words too.

### Which branch is read
REVIEW.md comes from the base or default branch, never from the PR. Merge changes first. Exclusions, severity lowering and nit caps are honoured from a protected default branch.
- Protection on the default branch means a classic rule or a ruleset. On other branches only a ruleset counts. The ruleset must restrict updates, or require PRs with at least one approval plus stale-approval dismissal or approval after the last push.
- Outcomes: protected default → root + includes + most subdirectory files. Protected other base (ruleset) → read from that base. Unprotected → root only. Protection can't be confirmed → nothing is read.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | CLAUDE.md | Project-wide instructions for all Claude tasks | House rules on the fridge |
| 2 | REVIEW.md | Review-only instructions at the repo root | The teacher's grading sheet |
| 3 | Parent-dir CLAUDE.md | Read for each changed file's ancestors | Rules from every room you walk through |
| 4 | Subdirectory REVIEW.md | Extra checks for one path, needs a protected branch | Special rules for the kitchen |
| 5 | Skipped dir names | tests/examples/generated/vendor-style folders | Toy boxes the teacher doesn't grade |
| 6 | 150,000-byte budget | Size cap for subdirectory files / includes | Only so much fits in the backpack |
| 7 | Severity recalibration | Redefine what Important means | Deciding what counts as a big oops |
| 8 | Escalation | Raise certain classes to Important | "Breaking a house rule is serious" |
| 9 | Nit cap | Limit Nit comments per review | Only five tiny notes, please |
| 10 | Skip list | Paths or categories not to report | "Don't grade the scribble page" |
| 11 | Higher bar | Report only near-certain, severe issues on some paths | Only speak up for real danger |
| 12 | Always-check rule | Team rule enforced on every PR | Always check you washed your hands |
| 13 | Evidence requirement | Demand a `file:line` citation | "Show me where" |
| 14 | `@file` include | Line replaced by a root file's contents | A pointer that pastes in another page |
| 15 | One-level include | No nested includes | No Russian dolls |
| 16 | 8-file limit | Max included files | Eight guests maximum |
| 17 | 64-link limit | Exceeding it skips the whole root file | Too many arrows and the map is thrown out |
| 18 | Same-commit read | Includes read alongside REVIEW.md, not from the PR | Pages from the same book edition |
| 19 | Skill include | `@.claude/skills/<folder>/SKILL.md` | Borrowing a how-to card |
| 20 | 30,000-byte skill cap | Size limit for SKILL.md | The card must be small |
| 21 | Body-only skill | Frontmatter not delivered | Only the card's middle is read |
| 22 | `!` command placeholder | Injected commands aren't run | Magic words don't work here |
| 23 | `$ARGUMENTS` literal | Substitutions left as written | Blanks stay blank |
| 24 | Character changes | Some symbols rewritten in skill text | Some letters get swapped by the printer |
| 25 | Base/default branch source | REVIEW.md never read from the PR | Rules come from the teacher, not the student |
| 26 | Branch protection | Classic rule (default only) or ruleset | A lock on the rulebook |
| 27 | Qualifying ruleset | Restrict updates or require fresh approvals | The lock must really lock |
| 28 | Unconfirmed protection | No REVIEW.md is read at all | Can't check the lock, so ignore the note |
| 29 | `/eval-builder` | Scores local `/code-review` on past bugs | A practice test for the checker |

## Frameworks and mental models

**1. Which file?**

| Content | File |
|---|---|
| General project context | CLAUDE.md |
| Severity, skips, nit caps, review checks | REVIEW.md |
| Path-specific review checks | Subdirectory REVIEW.md |
| Long rule sets | `@included.md` at root |

**2. Problem → instruction**

| Symptom | Add to REVIEW.md |
|---|---|
| Wrong Important | Redefine Important |
| Nit flood | Cap nits |
| Generated-file noise | Skip list |
| Missing rule | Always-check |
| False findings | Require evidence |

**3. Branch protection decision tree**
```
Can protection be confirmed? ─no─> read nothing
   │yes
Default protected (or base protected by a ruleset)? ─yes─> root + includes + subdirs
   │no
Root REVIEW.md only (includes stay as text)
```

**4. Include limits at a glance**
```
files ≤ 8 | bytes ≤ 150,000 | links ≤ 64 | depth = 1 | root only
skill: ≤ 30,000 bytes, ≤ 8 lines, no symlinks, no spaces
```

**5. Skill translation checklist**

| Skill feature | What to do |
|---|---|
| Frontmatter | Repeat in the body |
| `!` commands | Write out the output |
| `$ARGUMENTS` | Use fixed text |
| Supporting files | Copy into SKILL.md |
| Exclusions / nit caps | Put in REVIEW.md |

## Short quotes
1. "REVIEW.md: instructions for reviews alone." — *Intro*
2. "It doesn't change the format of the review." — *Choose what to write*
3. "Past that limit, the review skips your whole root REVIEW.md, not only the included files." — *Include other files*
4. "a review gets only the body of SKILL.md from an included skill." — *Check what a review gets from a skill*
5. "never from the pull request's own changes." — *Which branch REVIEW.md is read from*

## Q&A
1. **CLAUDE.md vs REVIEW.md?** CLAUDE.md is project-wide context. REVIEW.md is for reviews only.
2. **Which CLAUDE.md files does a review read?** The root file and those in each changed file's parent directories.
3. **When is a subdirectory REVIEW.md ignored?** When it sits in or below a tests, examples, generated or vendor-type folder, or the branch isn't protected.
4. **Does REVIEW.md change the comment format?** No, only what gets found and reported.
5. **How do you cut nits?** Cap them, for example at five per review.
6. **How do you reduce false findings?** Require evidence such as a `file:line` citation.
7. **How do you include another file?** Put `@file.md` alone on a line in the root REVIEW.md, with the file at the root.
8. **What if a file name doesn't match?** The line stays as plain text and isn't reported.
9. **What happens with more than 64 links?** The whole root REVIEW.md is skipped.
10. **Max size of a skill file?** 30,000 bytes, frontmatter included.
11. **Does a review run `!` commands in a skill?** No, they become placeholders.
12. **Can a skill cap nits?** No, put that in REVIEW.md.
13. **Where must REVIEW.md changes live to take effect?** Merged into the base or default branch.
14. **What counts as protection on a non-default branch?** A ruleset only.
15. **What if protection can't be confirmed?** No REVIEW.md is applied.
16. **Does local `/code-review` use REVIEW.md?** Yes, the root file (v2.1.333+ per the page).

## Flashcards

| Front | Back |
|---|---|
| Review-only file | REVIEW.md |
| Project-wide file | CLAUDE.md |
| Include syntax | `@file.md` alone on a line |
| Include location | Repo root beside REVIEW.md |
| Max included files | 8 |
| Combined byte cap | 150,000 |
| Link cap | 64 Markdown links |
| Over link cap | Whole root REVIEW.md skipped |
| Nested includes? | Not supported |
| Skill include path | `@.claude/skills/<folder>/SKILL.md` |
| Skill size cap | 30,000 bytes |
| Skill part used | Body only |
| `$ARGUMENTS` in review | Left literal |
| Includes need | Protected branch |
| Non-default protection | Ruleset only |
| Unprotected default reads | Root REVIEW.md only |
| Protection unconfirmed | Nothing read |
| Skipped folder example | `vendor`, `tests`, `generated` |
| Evidence rule example | Require `file:line` citation |
| Scoring tool | `/eval-builder` |
