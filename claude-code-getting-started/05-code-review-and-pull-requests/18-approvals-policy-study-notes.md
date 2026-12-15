# Claude Approvals Policy File Reference — Study Notes

> **Source:** [Claude Approvals policy file reference – Claude Code Docs](https://code.claude.com/docs/en/approvals-policy)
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

### How a policy works
`.claude/approvals.yml` is a list of **rules**. Each rule has `paths` and says what PRs touching them need: `seats` (approvers), `claude` (approves / comments / blocks) and optional `override`s that swap the verdict while their `if` holds. The starter policy: 2 seats everywhere, dropping to 1 with Claude approving when Code Review passes; a second rule keeps 2 seats for `**/.claude/**` with `nested: inherit`. A `.claude/` file matches both rules and the strictest wins.

### Location and timing
Root `.claude/approvals.yml` (or `.yaml` if `.yml` is absent), merged to the default branch. Changes in an open PR are only validated, not applied; once merged, new PRs use them and open PRs pick them up at their next evaluation (an old copy may linger a few minutes).

### Subdirectory policies
Put `.claude/approvals.yml` in a directory (e.g. `services/billing/`). For each changed file, Approvals walks upward and uses the first enforcing policy that covers it with an applicable verdict rule. The nearest file can be looser than root; parent rules marked `inherit` still count; a parent can `bypass`. Paths are relative to that directory; locals flow down; each file has its own mode. Classifiers with `reviewers`/`labels` tools or merge-less inputs must stay under `advisory` there.

### Whole-file syntax rules
Lower-case keys and fixed values; unknown keys are refused. Double-quote every purpose, pattern and condition; quote `!` items (single quotes inside conditions). One YAML document, spaces only; anchors/aliases/`!!` tags warn.

### Top-level keys
`version: 1` (required), `rules` (required, order irrelevant), `mode` (`enforce` default / `observe`), `nested` (`overwrite` default / `inherit` / `bypass`), `run` (`sequential` default / `parallel`), `locals`.

### Rule keys
Required `purpose`, `paths`; plus at least one of verdict/override/advisory/findings (inferred — source list is partly blank). Others: `if`, `reuse`, `use`, and per-rule `mode`, `nested`, `run`.

### paths
Glob syntax: `*`, `**` (whole segment, includes dot folders), `{a,b}`, `[ab]`, `?`. `infra/**` matches a folder's files; bare `infra` matches nothing in it and `infra/` is refused. `*.md` is shallow; use `**/*.md` for depth. `"!docs/**"` excludes, and a rule needs at least one positive pattern. Renames count at both old and new paths.

### if and facts
Conditions: `true`/`false` or a quoted string with operators `= != < <= > >=`, `AND`/`OR` (caps, parentheses to mix), no NOT. Lists need `ANY`/`ALL`: use ALL when leading to a lighter verdict, ANY for stricter. Facts include `pr/files_changed|added|removed`, `pr/diff_lines`, `rule/files_*`, `pr/authors`, `pr/opened_by`, `pr/approved_by` (supports `= empty`), `pr/base`, `settings/repo_visibility`. Keep a no-`if` rule on the same paths, or files can end up with no applicable rule.

### verdict
`claude`: `approves` (only if every applicable rule says so and all files covered), `comments`, `blocks` (fails). `seats`: 0–16 or up to 8 sets; `N` means `[{count: N, from: humans}]`; not allowed with `blocks`. `max_age`: 1m–83d, after which the check fails as too old.

### People lists
`humans` (includes authors and machine users, not the `claude` cloud account), `bots`, `everyone` (alone), `nobody` (findings only), a login, `org/team`, `bot:name` (`bot:claude` = Claude's apps), `pr/authors`, `pr/opened_by`, and `"!…"` removals. Only write-access accounts count. If Claude is admitted and every verdict approves, the check can pass with no human.

### override
Evaluated top-down; first true wins. Needs `if` plus verdict/reuse/findings; fields replace the rule's (seats wholesale). If the classifier is still running the check waits (can finish early when already satisfied, unless reviewer tools are involved); if it ended with no answer, evaluation stops and the rule's own verdict applies — so keep the strict verdict on the rule. Catch missing answers with `= error`/`= incomplete` overrides placed first. In a rule's own `if`, a missing answer fails the check.

### advisory, reuse, findings
- **advisory**: classifiers that run (billed) but decide nothing; listing `claude/code_review` triggers reviews even if Code Review is otherwise off.
- **reuse**: what survives a diff-changing push — `seats: <cond>`, `<classifier>: <cond>`, `reuse: <cond>` (both) or `false`; `unset` in overrides. Pitfalls: write it on every matching rule; missing `claude/diff` answer keeps nothing; dismissals/force-pushes drop approvals unless the condition only uses `claude/diff`; earlier authors can keep filling seats (exclude authors); approvals survive pushes to files where they couldn't count anyway.
- **findings**: `resolution` says who can close classifier findings — a people list, a per-classifier map, a list of `{if, from}` sets reading `finding/severity`, or `nobody`. Every applicable list for the file must admit the resolver. Closing findings changes no code, so keep lists short.

### locals and use
Define named values under `locals`; reference as `"@name"` (unquoted inside conditions) or copy maps via `use: ["@name"]`. `use` copies verdict, override, if, paths, reuse, advisory, findings; rule values override key-by-key inside maps.

### Combining rules
Strictest wins: blocks > comments > approves; all seats must be filled; shortest `max_age`. Terms: **matches** (paths), **applies** (matches + enforce + if true), **covers** (matches + enforce + has verdict). Selection: policy file → applicable rules (incl. inherited; bypass trumps) → verdict/first true override → strictest across files. Edge cases: uncovered files get no requirements; nothing covered → no check or neutral *Nothing ran*; covered but none applies → fails *No rule applies to…*; moving a file across the covered boundary → Approvals doesn't run (bypass needed if required).

### Counting approvals
Write-access approvals via review or `@claude approve` on the latest commit (or reused). The author can fill one seat without approving (opener at first; later the person who both wrote and pushed the head commit). Exclude with `"!pr/authors"` — based on GitHub's recorded authors/pushers/opener, not `Co-authored-by`. Name more people than `count` in named sets. Bots fill seats only if admitted and they opened and pushed. Machine users act as persons. Identical diff text after push keeps approvals; changed text drops them unless `reuse`.

### Protected files
Built-in: all policy files, `.claude/classifiers/**`, root `REVIEW.md`, `.gitmodules`, `.gitattributes`, symlinks, submodule pointers, any `CODEOWNERS`. Changes need at least one write-access human (author allowed). Write explicit rules for `.github/`, `.mcp.json`, the rest of `.claude/`. Claude never approves `.gitattributes`, symlink or submodule changes.

### Organization policy
Repo `claude-config` with the GitHub App installed org-wide; protect its default branch; patterns prefixed `org:` (e.g. `"org:*/src/**"`, `"!org:sandbox/**"`); classifiers there are `repo/<name>` locally and `org/<name>` elsewhere. On by default — an invalid file fails checks everywhere, even in observe. Org rule `nested`: overwrite (repo wins), inherit (both apply), bypass (org wins). Share locals and classifiers via the config repo. Changing/turning off: remove references, unrequire checks, switch in Claude Ship, dismiss Claude's reviews.

### Multi-host and limits
Prefix names with `github:` or a hostname (`acme.ghe.com:`). Limits include 448 KiB per file, 1,024 files / 8 MiB per repo, 512 rules, 16 overrides per rule (128 per file), 16 seats max, 8 sets, 10 teams, 16 custom classifiers, 32 runs. PRs with 2,000+ files or >250 commits (with `!pr/authors`) can't be evaluated.

> **Source quality flags:** the fetched text has gaps where code-formatted words were dropped (e.g. "give the rule the purposepaths keys, and at least one of the , and findings keys", "blockscomments", "seats: 1seats: 2"). The required rule-key list is therefore partly inferred.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Rule | Paths + what PRs touching them need | One line in the rulebook |
| 2 | `purpose` | Required one-line reason for a rule | Why the rule exists |
| 3 | `paths` | Glob patterns of matched files | Which rooms the rule is about |
| 4 | `verdict` | Claude behaviour + seats + max_age | The decision |
| 5 | `claude: approves/comments/blocks` | Whether Claude approves, comments or fails the check | Claude says yes, maybe, or no |
| 6 | `seats` | Approver count or sets | Chairs to fill |
| 7 | Seat set | `{count, from}` group | "One chair for a grown-up" |
| 8 | `max_age` | How long results stay valid | Milk expiry date |
| 9 | `if` | Condition for a rule to apply | "Only when..." |
| 10 | Fact | PR/repo property like `pr/diff_lines` | Things you can measure about the homework |
| 11 | ANY / ALL | Quantifiers for list facts | "Any kid" vs "every kid" |
| 12 | `override` | Conditional replacement verdict; first true wins | Exceptions list read top to bottom |
| 13 | `advisory` | Classifiers that run without deciding | Opinions, no votes |
| 14 | `reuse` | What survives a diff-changing push | Keeping old stamps |
| 15 | `claude/diff` | Classifier for how much changed | "How different is it now?" |
| 16 | `findings.resolution` | Who may close findings | Who can cross issues off |
| 17 | `locals` | Named reusable values | Stickers you can reuse |
| 18 | `use` | Copy a local map into a rule | Paste a sticker sheet |
| 19 | `mode` | observe vs enforce, per file or rule | Practice vs real |
| 20 | `nested` | overwrite / inherit / bypass between files | How parent and child rulebooks mix |
| 21 | `run` | sequential vs parallel classifier starts | Take turns or all at once |
| 22 | Matches / applies / covers | Three levels of rule relevance | Looks at it / acts on it / has a say |
| 23 | Strictest wins | blocks > comments > approves; all seats needed | The pickiest rule decides |
| 24 | People list | Accounts like humans, bots, teams | Guest list |
| 25 | `"!pr/authors"` | Exclude authors | No grading yourself |
| 26 | Author seat | Author fills one seat without approving | Your own vote counts |
| 27 | Machine user | Automation-driven user account; counts as human | Robot in a person costume |
| 28 | Protected file | File that controls reviewing | The rulebook is guarded |
| 29 | Subdirectory policy | Policy inside a folder; nearest decides | Room-specific rules |
| 30 | Organization policy | Rules in `claude-config` with `org:` paths | Head office rules |
| 31 | `org/<name>` | Reference to a shared org classifier | Borrowing head office's tool |
| 32 | Host prefix | `github:` or hostname before names | Which school the kid is from |
| 33 | Limits | Size/count caps on files and PRs | Backpack weight limit |

## Frameworks and mental models

**1. Rule anatomy**
```
rule = purpose + paths + [if] + verdict{claude, seats, max_age}
       + [override...] + [advisory] + [reuse] + [findings] + [use]
```

**2. Matches → applies → covers**

| Level | Needs |
|---|---|
| Matches | paths include file, not excluded |
| Applies | matches + enforce + if true/absent |
| Covers | matches + enforce + has verdict |

**3. Decision pipeline**
```
per file: nearest enforcing covering policy → applicable rules (+inherit, bypass)
 → each rule's verdict or first true override → strictest across all files
```

**4. `nested` cheat table**

| Value | Effect |
|---|---|
| overwrite | Child rule replaces parent |
| inherit | Both must be met |
| bypass | Parent replaces child |

**5. ANY vs ALL safety rule**

| Condition leads to | Use |
|---|---|
| Lighter verdict | ALL |
| Stricter verdict | ANY |

**6. Missing classifier answer**

| Where it's read | Result |
|---|---|
| Override `if` | Fall back to rule's verdict |
| Rule's own `if` | Check fails |
| `= error`/`= incomplete` override first | Custom handling |

**7. Edge cases under enforcement**

| Case | Outcome |
|---|---|
| Some files uncovered | Requirements only for covered |
| Nothing covered | No check / neutral |
| Covered, none applies | Fails *No rule applies to* |
| File moves across boundary | Approvals doesn't run |

## Short quotes
1. "Rule order doesn't matter" — *Top-level keys*
2. "Approvals refuses a file that has an unknown key" — *Rules for the whole file*
3. "Put the strict verdict on the rule for this reason." — *override*
4. "Closing a finding changes no code" — *findings*
5. "Don't rely on other files being protected." — *Protected files*

## Q&A
1. **Alternate policy filename?** `.claude/approvals.yaml`, read if `.yml` is absent.
2. **Do changes in an open PR apply to it?** No; only validated. Default branch rules decide.
3. **What is the default `mode`?** `enforce`.
4. **What does `seats: 2` expand to?** Two from `humans`, author possibly one of them.
5. **Can you use `seats` with `claude: blocks`?** No, it's refused.
6. **How are overrides evaluated?** Top-down; first true override applies.
7. **Why keep the strict verdict on the rule?** A missing classifier answer falls back to it.
8. **When to use ALL with `pr/authors`?** When the condition relaxes requirements.
9. **How do you exclude a directory from a rule?** Add a quoted `"!dir/**"` pattern.
10. **Does `infra` match files in the infra folder?** No; use `infra/**`.
11. **How do rules combine?** Strictest verdict wins and all seats must be filled.
12. **What does `"!pr/authors"` look at?** GitHub's recorded commit authors, pushers and opener — not Co-authored-by.
13. **What happens to approvals if diff text is unchanged after a push?** They can still count.
14. **List three protected files.** Policy files, `REVIEW.md`, `CODEOWNERS` (also classifiers, git files).
15. **Which changes will Claude never approve?** `.gitattributes`, symlinks, submodule pointers.
16. **What's the org config repo called?** `claude-config`.
17. **What does `nested: inherit` on an org rule mean?** PRs must satisfy both org and repo rules.
18. **Risk of an invalid org policy?** Checks fail in every repo, even in observe mode.
19. **Max PR size Approvals evaluates?** Fewer than 2,000 changed files.

## Flashcards

| Front | Back |
|---|---|
| Required top-level keys | `version: 1`, `rules` |
| `nested` default | `overwrite` |
| `run` default | `sequential` |
| Max seats number | 16 |
| Max seat sets | 8 |
| `max_age` range | 1m to 83d |
| Condition joiners | `AND`, `OR` (caps) |
| NOT supported? | No — use opposite operator |
| Quotes for login in condition | Single quotes |
| Bot syntax | `bot:dependabot` |
| Claude's apps in lists | `bot:claude` |
| `everyone` = | humans + bots |
| `nobody` allowed in | findings only |
| Empty approvals test | `"pr/approved_by = empty"` |
| Local reference | `"@name"` |
| Copy local map | `use: ["@name"]` |
| Strictness order | blocks > comments > approves |
| Org path prefix | `org:` |
| Org classifier from other repos | `org/<name>` |
| Max policy file size | 448 KiB |
| Max rules per file | 512 |
| Overrides limit | 16/rule, 128/file |
| Commit limit with `!pr/authors` | 250 |
| GitHub.com host prefix | `github:` |
| Protected classifier folder | `.claude/classifiers/` |
