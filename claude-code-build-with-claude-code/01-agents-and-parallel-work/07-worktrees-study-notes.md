# Run parallel sessions with worktrees — Study Notes

> **Source:** [Run parallel sessions with worktrees – Claude Code Docs](https://code.claude.com/docs/en/worktrees)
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

### Why worktrees
A git worktree is a second working directory with its own files and branch that shares the repository's history and remote. If each Claude Code session runs in its own worktree, parallel sessions (for example a feature and a bugfix) don't overwrite each other. Worktrees isolate files. Subagents split work inside a session, and cross-session messaging passes findings between sessions. Non-git VCS users need hooks, and the Desktop app has its own worktree guide.

### Starting in a worktree
`claude --worktree <name>` (or `-w`) creates `.claude/worktrees/<name>/` on a branch `worktree-<name>`. If you leave out the name, Claude picks a random one (e.g. bright-running-fox). Interactive runs need the folder to be trusted first; `-p` runs skip that check. Add `.claude/worktrees/` to `.gitignore`. A worktree is a fresh checkout, so install dependencies there, and use `.worktreeinclude` to copy gitignored files such as `.env`.

### Asking Claude mid-session
Say "work in a worktree" and Claude uses `EnterWorktree`. It can hop between worktrees under `.claude/worktrees/`, and the earlier ones stay on disk. Entering a path outside that folder always asks for approval (only bypassPermissions skips it). Hooks keep `${CLAUDE_PROJECT_DIR}` pointing at the start directory, while the hook input's `cwd` follows the worktree. If the worktree tools are missing, `permissions.blockWritesOutsideWorkingDirectories` is probably on. Workarounds: `claude --worktree`, `claude --bg --worktree`, `worktree.bgIsolation: "none"`, or a manual `git worktree add` inside the start directory.

### Cleanup on exit
When you exit, Claude checks for changed or untracked files, dirty submodules and new commits. **Gitignored files don't count, so they can be lost.** What happens next:
- Another session is using the worktree → it is kept.
- Clean and unnamed → removed automatically. Clean and named → you're asked.
- Has work → keep or remove (removing deletes the directory and branch).
- A different branch is checked out → that branch survives either way.
- State can't be verified → you're asked.

`-p` runs don't clean up and leave their locks in place. Remove them with `git worktree remove` (run `unlock` first if needed). On Windows, removal deletes only junctions and symlinks themselves, not their targets.

### Resuming
`claude --worktree <name> --resume <id>` from the main checkout. A plain `--resume`, `--continue` or Agent SDK resume returns an isolated session to its worktree after a safety check. `--fork-session` starts in the launch directory instead. If the worktree was deleted, the session resumes in the launch directory and the binding is cleared. The transcript follows Claude into and out of git-created worktrees. In VS Code the session resumes in the worktree, and a banner button opens it in a new window.

### Isolation enforcement
This applies when started with `--worktree` (without `--tmux`) or after `EnterWorktree`, and it also covers subagents. Claude Code blocks Edit/Write/NotebookEdit to main-checkout paths, Bash/PowerShell/Monitor commands whose working directory is the main checkout, and visible git redirects (`git -C`, `--git-dir`, `GIT_DIR`, `GIT_WORK_TREE`, `cd`). Gaps remain: non-git writes such as `cp` or `>`, and git paths computed inside scripts. PowerShell gets only the working-directory check.

### Subagent worktrees
Ask "use worktrees for your agents", or put `isolation: worktree` in the agent's frontmatter. A clean agent worktree is removed right away. One with work stays until the periodic sweep. Subagents take their instruction files from the main conversation, not from the worktree's CLAUDE.md or rules.

### Sweep and locks
A periodic sweep removes subagent and background-session worktrees, but keeps those that have work, dirty or uninspectable submodules (v2.1.274+), config errors, or that were added manually outside `.claude/worktrees/`. Claude locks the worktrees it creates. The sweep releases locks left by dead processes but never locks you set yourself. Manual removal: `git worktree remove --force`.

### Customizing creation
- `worktree.baseRef`: `"fresh"` (default, remote default branch) or `"head"` (your local HEAD with unpushed work). The fetch is capped at 5 s, runs only if the repo hasn't been fetched in 24 h, never prompts for input, and falls back to local HEAD.
- PR/MR: `claude --worktree "#1234"` or a GitHub/GitLab URL creates `.claude/worktrees/pr-<number>`. The fetch path depends on the remote's host.
- `.worktreeinclude`: gitignore syntax. Only files that are both matched and gitignored are copied. There are rules for patterns reaching into ignored directories (changed in v2.1.239).
- Reusing a name reopens the existing worktree. A name freed with `git worktree remove` can overwrite its branch, so push first; `git fsck --no-reflogs` can help recover. Under strict conditions, a reused worktree is reset to the default branch.
- `WorktreeCreate`/`WorktreeRemove` hooks replace the git logic entirely, and with them `.worktreeinclude` is ignored.

### Shared with the main checkout
The `.git` directory (sandboxed commits work at the worktree root, but a subdirectory gives an index.lock error). Project-scope plugins. "Don't ask again" approvals, saved to the main checkout's `settings.local.json` except on Windows. Untracked skills, agents and commands are read through when the worktree has none (skills need v2.1.277+). Project configuration and hooks come from the main checkout root.

### Manual git and non-git
Plain `git worktree add/list/remove` works too. For SVN, Perforce or Mercurial, a `WorktreeCreate` hook prints the directory path. It also lets `/batch` run outside git (v2.1.281+).

### Troubleshooting highlights
- Exit code 1 when the worktree can't be entered at startup.
- Symlinked worktree paths are refused.
- Replace objects are ignored (`GIT_NO_REPLACE_OBJECTS=1`).
- LFS files appear as pointers with `git lfs install --local`, because repo-local filter drivers are skipped for security. Fix with `git lfs pull`.
- Errors for partial clones, non-git directories and "belongs to a different repository".
- "Refusing to use <path> as an isolation worktree" when the git identity resolves into the main checkout. Each message ending maps to a different fix.
- Resume messages: "no longer exists", "Could not verify", "Did not re-enter", "Could not re-enter". Non-interactive resumes exit with an error instead, and stream-json reports it.

> ⚠️ **Inconsistency flags:** the fetched page drops several pieces of inline text (e.g. the PR prefix character, some setting names, and parts of the stream-json subtype names). The cleanup section says the sweep covers "--worktree session" worktrees, but the sentence is garbled in the source. Version notes (v2.1.212–v2.1.302) are scattered and may be stale.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Git worktree | Extra working directory sharing repo history | A second desk with the same filing cabinet |
| 2 | `--worktree` / `-w` | Start Claude in a new or existing worktree | "Give me my own desk" |
| 3 | `.claude/worktrees/<name>/` | Default worktree location | Where the spare desks are |
| 4 | `worktree-<name>` branch | Auto-created branch | Your desk's name tag |
| 5 | Trust dialog | Needed before interactive `--worktree` | Saying "I trust this room" |
| 6 | `.worktreeinclude` | Copies gitignored files into new worktrees | Packing your secret notes for the new desk |
| 7 | `EnterWorktree` | Tool to move the session into a worktree | Walking to another desk |
| 8 | `ExitWorktree` | Tool to leave the worktree | Going back to your first desk |
| 9 | `${CLAUDE_PROJECT_DIR}` | Hook var fixed at the start dir | Home address doesn't change |
| 10 | Hook `cwd` | Follows the worktree | Where you're standing right now |
| 11 | `blockWritesOutsideWorkingDirectories` | Removes worktree tools when on | A rule that hides the extra desks |
| 12 | `worktree.bgIsolation` | Background session isolation setting | Whether background helpers need their own desk |
| 13 | Exit cleanup check | Changes/commits decide keep or remove | Tidy check before leaving |
| 14 | Gitignored loss risk | Ignored files don't count as work | Notes under the desk get thrown out |
| 15 | Resume binding | Session remembers its worktree | Your chair remembers your desk |
| 16 | `--fork-session` | New copy starting in the launch dir | Photocopy the notebook, sit elsewhere |
| 17 | Isolation enforcement | Blocks edits/commands on main checkout | A fence around the main desk |
| 18 | Git redirect detection | Blocks `git -C`, `GIT_DIR`, etc. | No sneaking through the side door |
| 19 | Enforcement gaps | `cp`, redirects, scripted paths | The fence has small holes |
| 20 | `isolation: worktree` | Subagent frontmatter field | Every helper gets a desk |
| 21 | Periodic sweep | Removes stale agent/background worktrees | The janitor's rounds |
| 22 | Worktree lock | Prevents removal while in use | "Occupied" sign |
| 23 | `worktree.baseRef` | `fresh` vs `head` base | Start clean vs start from your homework |
| 24 | PR worktree | `--worktree "#N"` or a URL | A desk set up with a friend's draft |
| 25 | Name reuse | Reopens; may reset or overwrite branch | Reusing a desk name |
| 26 | `git fsck --no-reflogs` | Finds lost commits | Lost-and-found box |
| 27 | `WorktreeCreate` hook | Replaces git creation logic | Bring your own desk builder |
| 28 | `WorktreeRemove` hook | Custom cleanup | Bring your own janitor |
| 29 | Shared `.git` | Worktrees write to one repo store | One filing cabinet for all desks |
| 30 | Shared approvals | "Don't ask again" saved in main settings.local | Permission slip valid at every desk |
| 31 | Read-through config | Uses main skills/agents/commands if absent | Borrowing the main desk's tools |
| 32 | LFS pointer issue | Repo-local filters skipped | Getting labels instead of the real toys |
| 33 | Isolation refusal | Worktree resolves to main checkout | Fake desk that's really the main one |
| 34 | Resume messages | Gone / verify / did not / could not re-enter | Notes on why you can't sit at your desk |

## Frameworks and mental models

**1. Parallelism toolkit**

| Need | Tool |
|---|---|
| Separate file edits | Worktrees |
| Split work in one session | Subagents |
| Share findings between sessions | Cross-session messaging |
| Coordinated peers | Agent teams |

**2. Exit decision tree**
```
Other session inside? ── yes → keep
   no ↓
Clean? ── yes → unnamed: auto-remove | named: ask
   no ↓
Has work / other branch / unverifiable → ask keep or remove
```

**3. Base ref choice**

| Value | Starts from | Use for |
|---|---|---|
| `fresh` | Remote default branch | Clean new work |
| `head` | Local HEAD | Subagents on in-progress work |

**4. Isolation fence**
```
Blocked: Edit/Write → main path | Bash cwd → main | visible git redirect
Not caught: cp / > redirects | git paths computed at runtime
```

**5. Shared vs separate**

| Shared | Separate |
|---|---|
| .git store, plugins, approvals, fallback config | Files, branch, working directory |

**6. Resume outcomes**: Gone → binding cleared · Could not verify → kept, retry · Did not re-enter → unsafe, cleared · Could not re-enter → launch from main checkout.

## Short quotes
1. "They isolate file edits." — *Intro*
2. "Your gitignored files, such as .env, don't count, so you can lose them at exit." — *Clean up worktrees*
3. "Hook paths don't follow the worktree." — *Ask Claude to create a worktree*
4. "Claude Code leaves the refused directory in place, since it may hold work." — *Claude Code refuses to use a worktree*
5. "Worktrees handle file isolation." — *See also*

## Q&A
1. **What does `claude --worktree feature-auth` create?** `.claude/worktrees/feature-auth/` on a branch `worktree-feature-auth`.
2. **Why add `.claude/worktrees/` to .gitignore?** So the worktree contents don't show as untracked files in the main checkout.
3. **How do you bring `.env` into new worktrees?** List it in `.worktreeinclude`.
4. **What's the risk with gitignored files at exit?** They don't count as work, so the worktree can be removed along with them.
5. **When is a clean worktree removed without asking?** When the session is unnamed.
6. **Why might `EnterWorktree` be missing?** `permissions.blockWritesOutsideWorkingDirectories` is on.
7. **What does `${CLAUDE_PROJECT_DIR}` point to after entering a worktree?** Still the original start directory.
8. **Which commands does isolation block?** Edits to main-checkout paths, commands run in the main checkout, and visible git redirects.
9. **Name one enforcement gap.** `cp` or a shell redirect into the main checkout.
10. **How do you give a subagent its own worktree?** `isolation: worktree` in its frontmatter.
11. **`fresh` vs `head`?** Remote default branch vs your current local HEAD.
12. **How do you start from PR 1234?** `claude --worktree "#1234"` (quoted).
13. **What happens if you reuse a removed worktree's name?** The branch can be overwritten without a check, so push first.
14. **How do you use worktrees with SVN?** A `WorktreeCreate` hook that prints the new directory.
15. **Why are LFS files pointers?** Repo-local filter drivers are skipped for security. Run `git lfs pull`.
16. **Where do "don't ask again" approvals land?** The main checkout's `.claude/settings.local.json` (except on Windows).
17. **How do you remove a locked worktree?** `git worktree unlock`, then `git worktree remove` (add `--force` if it's dirty).
18. **What does "Could not re-enter" usually mean?** You launched from inside the worktree. Launch from the main checkout instead.

## Flashcards

| Front | Back |
|---|---|
| Start in a worktree | `claude --worktree <name>` / `-w` |
| Default location | `.claude/worktrees/<name>/` |
| Default branch name | `worktree-<name>` |
| Copy ignored files | `.worktreeinclude` |
| Move session into worktree | `EnterWorktree` |
| Leave worktree | `ExitWorktree` |
| Hook var that stays put | `${CLAUDE_PROJECT_DIR}` |
| Key that removes worktree tools | `permissions.blockWritesOutsideWorkingDirectories` |
| Subagent field | `isolation: worktree` |
| Base branch setting | `worktree.baseRef` |
| Base values | `fresh` / `head` |
| Fetch cap | 5 seconds |
| PR worktree folder | `.claude/worktrees/pr-<number>` |
| Recover lost commits | `git fsck --no-reflogs` |
| Custom creation hook | `WorktreeCreate` |
| Custom cleanup hook | `WorktreeRemove` |
| LFS fix | `git lfs pull` |
| Replace objects env forced | `GIT_NO_REPLACE_OBJECTS=1` |
| List worktrees | `git worktree list` |
| Startup enter failure exit code | 1 |
| /batch outside git needs | WorktreeCreate hook, v2.1.281+ |
| Resume a kept worktree | `claude --worktree <name> --resume <id>` |
