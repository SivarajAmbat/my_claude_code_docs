# Scan Your Codebase for Vulnerabilities (Claude Security Plugin) — Study Notes

> **Source:** [Scan your codebase for vulnerabilities – Claude Code Docs](https://code.claude.com/docs/en/claude-security)
> **Captured:** 2026-12-13
> **Note:** These are my own study notes, paraphrased. They are not a copy of the original page. Check the source for the authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### What the plugin is
Claude Security is a plugin that runs a vulnerability scan inside a Claude Code session, using several agents. For a full scan, the agents map the architecture, look for vulnerabilities, and then check every finding independently before the report is written. It can scan a whole repo or just a set of changes: a branch diff, a PR diff or one commit. You pick which findings become patches, and you review and apply them yourself. You can run it in three places: **in a session**, **from your shell** (`claude-security`) or **in GitHub Actions**. Only scan code you own or have permission to test. The managed **Claude Security** product (Enterprise plan) is a separate offering, and so are the security guidance plugin and Code Review.

### Prerequisites
- A paid plan, Anthropic API access or a third-party provider. The scan relies on *dynamic workflows*, and Pro users turn those on in `/config`.
- `python3` 3.9 or later on PATH. The plugin uses only the standard library.
- Linux, macOS or Windows.
- Git, for change scans and patches. A full scan works without version control.

### Models and providers
The plugin makes no model calls of its own. The main agents use your session's model, which you can change with `/model` before a scan. Some supporting steps use the `sonnet` alias. On Bedrock, Google Cloud's Agent Platform or Foundry, `sonnet` may map to a different version than on the Anthropic API, so you may need to pin it with `ANTHROPIC_DEFAULT_SONNET_MODEL`. When safeguards flag a request, it may be re-run, or on some providers it may end in a refusal.

### Install, update, uninstall
- Install: `/plugin install claude-security@claude-plugins-official`. Choosing user scope makes it available in every project.
- If you see "marketplace not found", run `/plugin marketplace add anthropics/claude-plugins-official`. If you see "plugin not found", run `/plugin marketplace update claude-plugins-official`.
- If the install says so, run `/reload-plugins`. The page asks for version **0.13.1+**.
- Uninstall: use the `/plugin` menu, or run `claude plugin uninstall claude-security`.

### Scan and fix (happy path)
1. Start with a clean tree: commit your work, or run `git stash -u`.
2. Run `/claude-security` and choose **Scan codebase**.
3. Choose the whole repo or a focused area. Answering "I don't know" gets you a size-based default.
4. Confirm. Scans can be long and use a lot of tokens, and Claude Code has to stay open.
5. Read the report. A live view is available in the terminal, and you can also follow progress with `/workflows`.
6. Run `/claude-security` again and choose **Suggest patches**.
7. Apply the patches you accept with `git apply`, one PR per patch. Nothing is applied automatically.

You can also pass arguments (`/claude-security scan my branch`) or just ask in plain language. The plugin works best in auto mode.

### Live view, resuming
- The live view needs v2.1.292+. `Ctrl+X X` shrinks it and then hides it. `/claude-security-view` reopens it. You can disable it through `/plugin configure claude-security`.
- If a scan stops early, leave the checkout and the `CLAUDE-SECURITY-<timestamp>/` folder untouched, then ask to continue the scan. The exception: if safeguards stopped one of the agents, start a fresh scan.

### Change scans, scoping, effort
- Change scans cover the commits on your branch that are not on its base. To scan a PR or a single commit, check it out first (`/claude-security scan commit abc1234`).
- For large repos, scan one area at a time. The coverage section of the report says what was examined.
- Effort levels: **low** (quick, no architecture map), **medium** (default) and **high** (more hunting). All three use the same verification.
- `--change-scan-effort high` puts even more agents on a diff. It costs several times more, and it also reports vulnerabilities that existed before the change.
- Running a second scan or using high effort can find things that one medium scan misses.

### Give context
You can name up to 10 files (for example `docs/arch.md`) or type notes. Use only trusted, current material, because a wrong claim can hide a bug. Keep README and SECURITY.md accurate, since the scan takes them into account.

### Results directory
`CLAUDE-SECURITY-<timestamp>/` contains:
- `CLAUDE-SECURITY-RESULTS.md`: the report. Each finding has an ID (F1…), impact, exploit scenario, severity, confidence and recommendation.
- `.jsonl`: the same findings in machine-readable form.
- `.sarif`: a SARIF 2.1.0 file with CWE categories.
- `CLAUDE-SECURITY-REVISION-<commit>.json`: a stamp recording the commit, effort and verification. It says `UNVERSIONED` when the code has no VCS.

This folder is the only thing a scan adds to your checkout, and it comes with its own `.gitignore`. Move it out before you package or deploy. Delete that `.gitignore` if you want to commit the report for an audit trail. Scans are **nondeterministic**, so run them regularly.

### Fix findings
Each patch is drafted in a scratch copy of the repo. Even so, run `git status` afterwards in case an agent touched your files. A separate reviewer agent runs tests and checks three things: the patch fixes its one finding, adds no new vulnerability, and changes no other behaviour. If any of the three fails, you get a note instead of a patch. Output goes to `patches/F<n>.patch`, with an `F<n>.md` note that includes the exact apply command. An older report still works as long as the commit it scanned is in your current history.

### Triage, threat model, attack surface
- **Triage:** `/claude-security triage results.sarif` checks a SARIF file from another tool, or an earlier report, against your code. Output is `FINDINGS-TRIAGE.md` and `.sarif`. Review the **Not validated** section yourself, because tersely described real bugs can be rejected.
- **Threat model:** `/claude-security:threat-model` drafts `.claude-security/threat-model.md`, and can optionally write `CLAUDE-SECURITY-PRECONDITIONS.md`. If you let it search connectors, those search terms leave your machine. Run `/clear` when it is done.
- **Attack surface analysis:** `/claude-security:attack-surface-analysis` looks for code that is reachable but unused, sensitive code reachable before login, and combinations of options that silently disable security. It does not replace a vulnerability scan.

### Shell command
`claude-security` (installed via `/claude-security:install-cli`) runs inside a sandbox that works only on Linux. It needs kernel 5.19+, Python 3.10+ and a non-root user. Ubuntu 24.04+ users add `--sudo`. On Windows you must pass `--no-sandbox`. macOS and WSL 2 are not supported. The command ignores the repo's `.claude/` settings and hooks. `--provider` takes `anthropic`, `bedrock`, `vertex` or `foundry`, with an optional `--model-base-url`. Other flags: `--changes`, `--tui` (needs Node 18+), `--model` and `--help`. It requires auto mode.

### GitHub Actions
A job that scans PR changes, posts a review with fixes, can block merges, and can also scan on a schedule. Use it only where you trust everyone who can push. PRs from forks fail by default. In public repos, the output may disclose live vulnerabilities. It needs a GitHub-hosted Linux runner and an API or provider credential (a paid-plan login does not work). Draft PRs and Dependabot PRs pass without being scanned.

### Fit with other tools
It is the deep-scan layer in a defence-in-depth setup, and it is meant to complement your SAST and dependency scanners, not replace them. `/claude-security:hosted` shows findings from the managed product.

### Troubleshooting
A Python warning means `python3` is missing or older than 3.9. A "safeguards flagged" notice on a Fable model is expected: the request is re-run on Opus.

> ⚠️ **Inconsistency flagged:** The update section asks for plugin **0.13.1 or later**, but the GitHub Actions section says to pin the commit for **version 0.13.0**. The session plugin needs Python **3.9+**, while the shell sandbox needs **3.10+**. Some sentences on the page also appear to be missing link text, so a few references are incomplete.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Claude Security plugin | Multi-agent vulnerability scanner that runs in Claude Code | A team of detectives searching your code for weak spots |
| 2 | Full scan | Maps the architecture, hunts and verifies across the whole repo | Checking every room in the house |
| 3 | Change scan | Scans only a branch diff, PR or commit | Checking only the new room you built |
| 4 | Dynamic workflows | Orchestration feature the scan uses; Pro users enable it in `/config` | The plan that tells the detectives who does what |
| 5 | `sonnet` alias | Model used for supporting steps; can map differently per provider | A nickname that may point to different kids |
| 6 | `ANTHROPIC_DEFAULT_SONNET_MODEL` | Env var that pins what `sonnet` resolves to | Writing the exact name on the nickname tag |
| 7 | `/claude-security` | Opens the menu of jobs | The front desk |
| 8 | Clean working tree | Nothing uncommitted, so patches apply cleanly | A tidy desk before starting |
| 9 | Live scan view | Terminal pane that shows scan progress | A window to watch the detectives work |
| 10 | Continue a scan | Resume a stopped scan from its folder | Picking up a book at your bookmark |
| 11 | Scope | Limiting a scan to one area of a big repo | Cleaning one room at a time |
| 12 | Scan effort | low, medium or high depth | How hard you look |
| 13 | `--change-scan-effort high` | Extra-thorough diff scan that also reports older bugs | Bringing in extra detectives |
| 14 | Context files | Up to 10 trusted files or notes given to the scan | A map of the house for the detectives |
| 15 | Results directory | `CLAUDE-SECURITY-<timestamp>/` | The detectives' report folder |
| 16 | Finding ID | F1, F2… label for each issue | A number on each clue |
| 17 | SARIF 2.1.0 | Standard format for scanner results | A shared language for bug lists |
| 18 | CWE | Common Weakness Enumeration category | The type of weak spot |
| 19 | Revision stamp | JSON recording the commit, effort and verification | A receipt that says what was checked |
| 20 | Independent verification | Separate agents confirm findings before they are reported | A second detective double-checks |
| 21 | Nondeterminism | Two scans can find different things | Two searches find different toys |
| 22 | Suggest patches | Fix flow that drafts patches for chosen findings | Asking for repair plans |
| 23 | Scratch copy | Separate repo copy where patches are drafted | Practising on a photocopy |
| 24 | Three-part patch review | Fixes the finding, adds no new vuln, keeps behaviour the same | Fix it, don't break it, don't change it |
| 25 | `F<n>.patch` / `F<n>.md` | Patch file plus a note with the apply command | The fix and its instructions |
| 26 | Vulnerability triage | Checks an existing findings list against the code | Checking if old clues are real |
| 27 | Not validated | Findings the triage rejected; review them by hand | The "maybe wrong" pile to double-check |
| 28 | Threat model | `.claude-security/threat-model.md` describing your system's risks | A list of who might break in and how |
| 29 | Preconditions file | Says whether each finding's preconditions are met | "Can this bad thing actually happen here?" |
| 30 | Attack surface analysis | Finds reachable parts you could shrink | Counting doors and windows to lock |
| 31 | `claude-security` CLI | Shell scanner that runs in a Linux sandbox | Running detectives from the command line |
| 32 | `--provider` | anthropic, bedrock, vertex or foundry | Which cloud the code is sent to |
| 33 | `--no-sandbox` | Required on Windows; runs with your user's access | No safety fence |
| 34 | GitHub Actions job | Scans PRs, posts reviews, can block merges | A guard at the merge door |
| 35 | Defence in depth | Layering several security tools | Locks, alarms and a dog together |

## Frameworks and mental models

**1. Where to run it**

| Place | Auth | Notes |
|---|---|---|
| Session | Your session's plan or provider | Any OS; best for private findings |
| Shell `claude-security` | Your login or provider env vars | Linux sandbox; Windows needs `--no-sandbox` |
| GitHub Actions | API or provider credential only | Trusted pushers only; risk of disclosure in public repos |

**2. Scan → Patch → Apply pipeline**
```
clean tree → /claude-security (Scan) → verify findings → report
          → Suggest patches → scratch copy → independent review
          → patches/F<n>.patch + note → YOU git apply → one PR each
```

**3. Effort ladder**

| Level | What's added |
|---|---|
| low | Quick look, no architecture map |
| medium | Default |
| high | Extra hunting |
| `--change-scan-effort high` | Many more agents on a diff, several times the cost, also reports older bugs |

**4. Patch acceptance gate**
```
Fixes its one finding? ─┐
No new vulnerability?  ─┼─ all yes → patch ; any no → note only
Behaviour unchanged?   ─┘
```

**5. Security layers stack (paraphrased)**

| When | Tool |
|---|---|
| While Claude writes | Security guidance plugin |
| On demand | Claude Security plugin |
| On PR | Code Review / plugin in Actions |
| Managed | Claude Security product (Enterprise) |
| CI | Your SAST and dependency scanners |

**6. Report folder anatomy**
```
CLAUDE-SECURITY-<ts>/
 ├─ CLAUDE-SECURITY-RESULTS.md / .jsonl / .sarif
 ├─ CLAUDE-SECURITY-REVISION-<commit>.json
 ├─ .gitignore
 └─ patches/F1.patch, F1.md …
```

## Short quotes
1. "Scan only code that you own or have permission to test." — *Introduction*
2. "Patches aren't applied automatically." — *Scan and fix your codebase*
3. "a wrong statement can hide a vulnerability" — *Tell a scan about your system*
4. "Scans are nondeterministic: two scans of the same code can surface different findings." — *Read the scan results*
5. "The plugin doesn't replace your existing source-code security tools." — *How the plugin fits*

## Q&A
1. **Where can you run a scan?** In a session, from your shell with `claude-security`, or in GitHub Actions.
2. **What is the install command?** `/plugin install claude-security@claude-plugins-official`
3. **Which Python version does the plugin need?** `python3` 3.9 or later on PATH. The shell sandbox needs 3.10+.
4. **Why start from a clean working tree?** So the patches can be applied cleanly later. Commit your work or run `git stash -u`.
5. **Which model do the agents use?** Your session's model, with the `sonnet` alias for some supporting steps.
6. **What do the three effort levels do?** low gives a quick look with no architecture map, medium is the default, and high adds more hunting.
7. **What does `--change-scan-effort high` add?** More agents on the diff and a higher cost, and it also reports vulnerabilities older than the change.
8. **What files does a scan produce?** A report in MD, JSONL and SARIF, plus a revision stamp JSON, all in `CLAUDE-SECURITY-<timestamp>/`.
9. **Why does the results folder have its own `.gitignore`?** So a careless `git add` doesn't commit the report.
10. **What must the patch reviewer confirm?** That the patch fixes one finding, adds no new vulnerability, and leaves other behaviour unchanged.
11. **Are patches applied automatically?** No. You apply them with `git apply`, ideally one PR per patch.
12. **What does triage do?** It checks a SARIF file or an earlier report against the code, and writes `FINDINGS-TRIAGE.md`.
13. **Why should you check "Not validated" findings by hand?** Triage tends to reject real issues that were described only briefly.
14. **What does attack surface analysis look for?** Reachable code no feature uses, sensitive code reachable before login, and option combinations that disable security.
15. **Where does the shell sandbox run?** Only on Linux (kernel 5.19+, non-root user). Windows needs `--no-sandbox`. macOS and WSL 2 are not supported.
16. **What is the main risk with the GitHub Actions job?** Anyone who can push to the PR branch can steer the scan and spend the job's credential. In public repos, findings can leak.
17. **Which PRs pass without a scan in the sample workflow?** Drafts and Dependabot PRs.
18. **What does a "safeguards flagged" notice on Fable mean?** The request was re-run on Opus. This is expected.

## Flashcards

| Front | Back |
|---|---|
| Open the plugin's job menu | `/claude-security` |
| Marketplace not found fix | `/plugin marketplace add anthropics/claude-plugins-official` |
| Plugin not found fix | `/plugin marketplace update claude-plugins-official` |
| Minimum plugin version on page | 0.13.1 |
| Stash including untracked files | `git stash -u` |
| Default scan effort | medium |
| Effort that skips the architecture map | low |
| Max context files | 10 |
| Report file name | `CLAUDE-SECURITY-RESULTS.md` |
| Stamp used with no VCS | `UNVERSIONED` |
| Patch location | `patches/F<n>.patch` |
| Triage command | `/claude-security triage results.sarif` |
| Threat model file | `.claude-security/threat-model.md` |
| Attack surface command | `/claude-security:attack-surface-analysis` |
| Install the CLI on PATH | `/claude-security:install-cli` |
| Shell provider values | anthropic, bedrock, vertex, foundry |
| Windows shell flag | `--no-sandbox` |
| Live view minimum version | Claude Code v2.1.292 |
| Reopen the live view | `/claude-security-view` |
| Show managed product findings | `/claude-security:hosted` |
