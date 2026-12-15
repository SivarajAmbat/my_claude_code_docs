# Claude Approvals Classifiers — Study Notes

> **Source:** [Claude Approvals classifiers – Claude Code Docs](https://code.claude.com/docs/en/approvals-classifiers)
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

### Why classifiers
Rules can decide from **paths**, **facts** (PR details) and **classifiers** — model-answered questions about the change (e.g. did Code Review pass, how risky is it). Use classifiers for what paths and facts can't express. Approvals is offered to Team and Enterprise organizations (the source says it is in a stage whose name was dropped — likely a preview).

### How it works
1. Pick a built-in (`claude/code_review`, `claude/diff`) or define a custom one in `.claude/classifiers/<name>/` on the default branch.
2. Name it in a policy condition (`repo/<name>`).
3. Approvals runs it when relevant (e.g. ready-for-review PR touching matching files); model runs bill usage credits.
4. The answer feeds the rule and appears under *Classifier results* in Claude's comment.

### Example definition
A `def.yml` with `version: 1`, a `description`, `model: opus`, a `prompt` that defines low/medium/high risk and says to pick the higher on ties, and an ordinal output `risk` with values low→high. Saved under `change_risk`, it's referenced as `repo/change_risk`.

### Built-ins
- **`claude/code_review`**: `pass` (finished, no Important finding open) or `fail`. `.severity` gives none/minimal/high. People named in `findings` lists can turn fail into pass by closing Important findings.
- **`claude/diff`**: how much changed since an approval/answer — `trivial`, `same_intent`, `different`; used under `reuse`.

### Adding a custom classifier (safe rollout)
Create folder (lower-case, digits, `_`) with `def.yml` → list it under `advisory` on a verdict rule with matching paths in root policy → merge both in one PR (an enforced-rule warning about rules still holding is non-blocking) → observe answers on real PRs → move into an override's `if` once trusted. You can also test on past PRs.

### When the answer appears
Wait ~5 minutes after merge, open a non-draft PR touching matched files. Look in Claude's comment (*Classifier results*) or the check summary (*Advisory classifiers*). Starts as "no result recorded yet"; runs take up to 10 minutes or longer per budget; under an enforced rule the answer shows at the next evaluation (e.g. an approval). No line at all → rule lacks a verdict or paths don't match.

### Reading answers in rules
Keep the strict verdict on the rule and put the classifier in an override (e.g. 2 seats, override to 1 when `repo/change_risk = low`). Forms: name alone (single output), `.output` (named output, needed if several), `.severity` (needs `findings` tool), `(input=value)` (e.g. Code Review `level` quick/standard/deep), `= error` / `= incomplete`.

### def.yml keys
`version` (1), `description` (≤1,000 chars), `model` (family like `opus`/`sonnet` = newest, so behaviour/cost can drift; or exact ID, which breaks on retirement; must support auto mode; org allow-list applies), `prompt` or `prompt.md` (≤512 KiB), `outputs`, `inputs`, `tools`, `budget`. File ≤64 KiB.
- **outputs** types: `criteria` (values; `=`,`!=`), `ordinal` (values least-first; all operators), `numeric` (min/max ints; all operators). Don't name an output `severity`; avoid reserved values like `incomplete`/`complete`; quote `"yes"`/`"no"`.
- **inputs**: default plus values; `merge` resolves conflicting requests — `left`/`right`, `min`/`max`, `list`, or omitted = separate billed run per value.
- **tools**: `findings` (≤16 open threads), `comment` (one, ≤5,000 chars), `code` (read-only files beyond diff), `labels` (≤8, existing only, not `approvals:`/`claude-` prefixed), `reviewers` (≤8). Observe mode keeps only findings and code; forks/non-writer PRs get no writes. Don't grant labels that gate merges/deploys. Reviewers can make the check wait for their approval; use advisory in subdirectory policies.
- **budget**: `time` seconds (default 600, max 3600), `cost` USD (default 10, max 10). Hitting a limit → `incomplete`. Spend is estimated so bills can exceed; under $5 big PRs may not finish.

### Run behaviour
- **Triggers**: named in a matching rule (if, override, reuse, advisory); PR opened ready / marked ready / reopened, diff-changing push, base change, rerun, post-enforcement sweeps. Fork commits wait for vouching.
- **Definition source**: default branch only; the folder is protected. Edits invalidate earlier answers at the next evaluation.
- **Order**: `sequential` waits for earlier overrides; `parallel` may bill unneeded runs.
- **Sandbox**: an Anthropic-hosted Claude Code cloud session (orgs requiring self-hosted compute get `error`). Reads PR metadata, diff, approvals, prior runs, policy and classifier files; `code` adds read-only files minus CLAUDE.md, AGENTS.md, `.claude/`, `.mcp.json`, PDFs. GitHub access is read-only; writes are requested and done afterward. PR text can steer answers — keep a classifier-free floor rule on sensitive paths.
- **No answer**: `incomplete` (ended without usable answer, e.g. budget) vs `error` (failed to start, aborted, or outlasted the check). Overrides fall back to the rule verdict; rule-level `if` fails with *A classifier had no result*.

### Cost
Custom: every run billed, including observe, advisory, no-answer runs and automatic retries. `claude/diff`: each model-calling answer. `claude/code_review`: billed as Code Review. Controls: per-run `budget`, monthly classifier spend limit (Owner, Organization settings > Usage), cheaper model, batching def/prompt edits into one PR.

> **Source quality flag:** several code tokens are missing in the fetched text (e.g. "lets the model answer medium, or high", "claude/code_reviewclaude/diff", "trivialsame_intent"), and the availability stage name is blank.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Classifier | Model-answered question about a PR | A judge who answers one question |
| 2 | Paths / facts / classifiers | Three inputs a rule can use | Where, what, and an opinion |
| 3 | `claude/code_review` | Built-in pass/fail from Code Review | The teacher's grade |
| 4 | `claude/diff` | Built-in change-size since approval | "How much did you change?" |
| 5 | Custom classifier | Folder under `.claude/classifiers/<name>/` | Your own judge |
| 6 | `repo/<name>` | Reference to a repo's custom classifier | Calling your judge by name |
| 7 | `def.yml` | Classifier definition file | The judge's job description |
| 8 | `prompt` / `prompt.md` | The question text | What you ask the judge |
| 9 | `outputs` | Allowed answers and types | Multiple-choice options |
| 10 | criteria type | Unordered words; = and != | Pick a colour |
| 11 | ordinal type | Ordered words, least first | Small, medium, large |
| 12 | numeric type | Integer range | Pick a number 1–10 |
| 13 | `inputs` | Values a rule can set per run | Settings knob |
| 14 | `merge` | How conflicting input requests combine | Deciding when two kids ask differently |
| 15 | `tools` | Extra abilities for a run | Judge's toolbox |
| 16 | findings tool | Read/report/resolve review threads | Writing notes on homework |
| 17 | labels tool | Add existing labels | Putting stickers on |
| 18 | reviewers tool | Add reviewers | Inviting a helper |
| 19 | `budget` | Time/cost caps per run | Time and pocket money limit |
| 20 | `.severity` | Worst open finding level | How bad the worst problem is |
| 21 | `(input=value)` | Read a run with a given input | Ask in "deep mode" |
| 22 | `incomplete` | Run ended without usable answer | Judge ran out of time |
| 23 | `error` | Run failed or timed out vs the check | Judge never showed up |
| 24 | Advisory rollout | Run under advisory before trusting | Practice judging first |
| 25 | Classifier results | Section in Claude's comment | The judge's scorecard |
| 26 | Model family vs exact ID | Moving latest vs pinned model | "Newest teacher" vs "this exact teacher" |
| 27 | Cloud session | Anthropic-hosted, read-only run | Judge works in a locked room |
| 28 | Steering risk | PR text influencing answers | Bribing the judge with notes |
| 29 | `run: sequential/parallel` | Start order for classifiers | One at a time vs all together |
| 30 | Classifier spend limit | Monthly cap under Usage | Monthly allowance |

## Frameworks and mental models

**1. Classifier lifecycle**
```
define def.yml → list under advisory → merge → watch answers
   → trust → move into override if → (optional) cap budget
```

**2. Built-ins**

| Classifier | Answers | Typical use |
|---|---|---|
| `claude/code_review` | pass / fail | Relax seats when clean |
| `claude/diff` | trivial / same_intent / different | `reuse` after push |

**3. Output types**

| Type | Needs | Operators |
|---|---|---|
| criteria | values | = != |
| ordinal | values (least first) | all six |
| numeric | min, max | all six |

**4. Input merge**

| merge | Runs |
|---|---|
| left/right | one, earlier/later word |
| min/max | one, smaller/larger |
| list | one, all words |
| omitted | one billed run per value |

**5. Missing-answer handling**
```
incomplete (budget/self-ended)  ┐
error (failed/aborted/too slow) ┘→ override: fallback to rule verdict
                                  → rule if: check fails
```

**6. Cost controls**

| Lever | Where |
|---|---|
| Per-run cap | `budget: { cost: N }` |
| Monthly cap | Org settings > Usage |
| Cheaper model | `model: sonnet` |
| Fewer reruns | Batch def/prompt edits |

## Short quotes
1. "Under advisory, the classifier runs and is billed, and decides nothing." — *Add a custom classifier*
2. "A pull request's own copy doesn't run." — *When a classifier runs*
3. "the session's GitHub access is read-only." — *What a classifier run can read and change*
4. "Approvals stops a run when its estimated spend reaches cost, and the bill can be higher." — *budget*

## Q&A
1. **What three things can a rule decide from?** Paths, facts, classifiers.
2. **Where does a custom classifier live?** `.claude/classifiers/<name>/def.yml` on the default branch.
3. **How do you reference `change_risk` in a rule?** `repo/change_risk`.
4. **When does `claude/code_review` read pass?** A review finished with no Important finding open.
5. **What is `claude/diff` for?** Deciding what `reuse` keeps after a push.
6. **Why start a new classifier under advisory?** To see answers before they affect approvals.
7. **Where do answers show?** Claude's comment (*Classifier results*) and the check summary.
8. **Why does an answer sometimes not appear right after a run?** Under an enforced rule it shows at the next evaluation.
9. **When must you use `.output` syntax?** When the classifier defines more than one output.
10. **What's the downside of naming a model family?** The newest model is used, so answers and cost can change silently.
11. **What happens when inputs conflict and `merge` is omitted?** A separate billed run per value.
12. **What do runs keep in observe mode?** Only findings and code tools.
13. **Why be careful with the labels tool?** Added labels are real and can trigger merges or deploys.
14. **Default and max budget?** 600s/3600s time; $10/$10 cost.
15. **Difference between incomplete and error?** Incomplete ended itself without an answer; error failed, was aborted or was too slow.
16. **Which files does the code tool exclude?** CLAUDE.md, AGENTS.md, `.claude/`, `.mcp.json`, PDFs (among others).
17. **Are retries after errors billed?** Yes, each one.

## Flashcards

| Front | Back |
|---|---|
| Built-in classifiers | `claude/code_review`, `claude/diff` |
| Custom classifier prefix | `repo/` |
| Org-shared classifier prefix | `org/` |
| Definition file | `def.yml` |
| Max def.yml size | 64 KiB |
| Max prompt.md size | 512 KiB |
| Code Review answers | pass / fail |
| Code Review severity values | none, minimal, high |
| claude/diff answers | trivial, same_intent, different |
| Code Review levels | quick, standard, deep |
| Folder name chars | lower-case, digits, `_` |
| Forbidden output name | `severity` |
| Max labels per run | 8 |
| Max reviewers per run | 8 |
| Comment tool limit | One comment, 5,000 chars |
| Findings tool limit | 16 open threads |
| Default time budget | 600 s |
| Max time budget | 3600 s |
| Default/max cost | $10 |
| Wait after merge | ~5 minutes |
| Typical run time | Up to 10 minutes |
| Missing-answer values | `incomplete`, `error` |
| Rule-if missing title | A classifier had no result |
| Where runs execute | Claude Code cloud session |
