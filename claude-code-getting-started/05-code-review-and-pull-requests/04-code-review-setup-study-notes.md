# Set up Code Review — Study Notes

> **Source:** [Set up Code Review – Claude Code Docs](https://code.claude.com/docs/en/code-review-setup)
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

### Overview
A Claude org Owner turns Code Review on from the claude.ai admin page. You add no workflow files, because reviews run on Anthropic's side. After that the Owner picks how thorough reviews are and when they run. Both choices drive spend.

### What you need
- **Owner role in the Claude org**, for every admin step.
- **GitHub org owner**, to install the Claude GitHub App and link it. If that's someone else, have them do it first.
- **Write access** to each repo you add, from the connected GitHub account.

### Turn on Code Review (steps)
1. Go to **Organization settings > Claude Ship** and switch on the toggle under **Review**, then confirm **Turn on**. If the app is already linked or repos already added, Code Review is on right away.
2. **Connect GitHub** if asked. Pick your GHES instance first if you use one.
3. **Install the Claude GitHub App** if your repos don't appear. Choose the org and repos, then approve the permissions. These are broader than a review needs and are shared with features like GitHub Actions. Click **Finish connecting GitHub** if it's shown.
4. **Choose repositories** and add them.
5. In **Choose what Claude does on these repositories**, keep **Code review** ticked. Clear **Steward** unless you want PR Steward too. Click **Turn on**. New repos default to *After every push*, which runs the most reviews.
6. **Verify** with a test PR that's ready for review. A Claude Code Review check run should appear within minutes. On Manual repos, comment `@claude review`.

### Org defaults
- **Review level**: Quick / Standard (default) / Deep. Set the org default under *Review level* and confirm with *Change level*. For a per-repo override, click **Edit** on the row; *Default* follows the org. Changes apply only to reviews that start after the change.
- **Review runs**: *Once after PR creation* (open, reopen, ready-for-review), *After every push* (each push, and fixed threads auto-resolve), or *Manual* (`@claude review`, or `@claude review always` to subscribe). The table shows these as Once per PR / Every push / Manual. Drafts and forks are always skipped by automatic reviews. A Claude Approvals policy can start or stop reviews outside this setting.

### Tip comments
**Show tips on pull requests** is on by default. When no review starts, Claude posts a short tip saying why: the repo is Manual, the PR comes from a fork, the commenter is a bot or lacks write access, or the GitHub org isn't linked.

### What developers can change without the Owner role
They can request a review (`@claude review`, which also works on drafts and forks), subscribe a PR (`@claude review always`, not on drafts or forks), and commit REVIEW.md / CLAUDE.md. The level, the Review runs setting and the repo list all need an Owner.

### Manage repositories
- **Add** more repos from the button above the Repositories table.
- **Cover a whole GitHub org** by setting Review runs on the org row. This includes repos added later and can raise spend a lot. It needs a connected account that owns the GitHub org, a github.com org (personal accounts don't qualify), and a monthly spend limit. Setting the org row overwrites individual repo settings, except repos turned off. Repos changed later show as **Custom**.
- **Turn off / remove**: turn one repo off (shows Off), remove a repo (another Claude org can then claim it; not possible while its org is covered), set an org row to Off, or turn off the main switch (the list is kept). A Claude Approvals policy can still start billed reviews while Code Review is switched off.

> ⚠️ **Possible inconsistency:** the page says Review switches off stop reviews, yet a Claude Approvals policy can still start *billed* reviews. "Off" therefore doesn't fully guarantee zero spend unless the policy is changed too.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Owner role | Claude org admin role needed for setup | The grown-up with the keys |
| 2 | GitHub org owner | Installs and links the Claude GitHub App | The landlord who lets Claude in |
| 3 | Write access | Needed to add a repo | You can only invite Claude to rooms you can enter |
| 4 | Claude Ship | Admin settings section holding the Review switch | The control room |
| 5 | Review switch | Master toggle for Code Review | The big on/off button |
| 6 | Connect GitHub | OAuth step authorizing Claude | Shaking hands with GitHub |
| 7 | Claude GitHub App | App giving Claude repo access | Claude's visitor badge |
| 8 | Shared permissions | App permissions also used by other Claude features | One badge opens several doors |
| 9 | Finish connecting GitHub | Links the app install to the Claude org | Signing the guest book |
| 10 | Add a repository dialog | Lists only repos the app can see | You can only pick toys in the box |
| 11 | Steward checkbox | Optionally enables PR Steward | An extra helper you can tick on |
| 12 | Test PR | Confirms setup via the check run | Testing the doorbell |
| 13 | Review level | Quick / Standard / Deep | How hard to look |
| 14 | Default option | Repo follows the org level | "Do what the family does" |
| 15 | Forward-only change | New level affects later reviews only | New rules start tomorrow |
| 16 | Review runs | When a repo's PRs get reviewed | The review timetable |
| 17 | Once after PR creation | Review on open, reopen or ready | Check once when handed in |
| 18 | After every push | Review on each push; auto-resolves fixes | Check every time you change it |
| 19 | Manual | Review only on request | Check only when asked |
| 20 | `@claude review always` | Subscribe one PR to push reviews | "Check me every time" sticker |
| 21 | Tip comment | Explains why no review started | A note saying why the teacher skipped you |
| 22 | Draft/fork skip | Automatic reviews never cover these | Unfinished and visitor work wait |
| 23 | Cover a GitHub org | One row setting for all its repos | One switch for the whole school |
| 24 | Spend-limit prerequisite | Needed before covering an org | A piggy-bank limit before a big party |
| 25 | Custom marker | Repo differs from its org row | The kid wearing a different hat |
| 26 | Remove repository | Frees it for another Claude org | Giving the room back |
| 27 | Turn off everything | Main switch off, list kept | Lights off, furniture stays |
| 28 | Approvals-policy reviews | Can still start billed reviews | A side door that still rings the till |

## Frameworks and mental models

**1. Setup flow**
```
Review switch ON ─> Connect GitHub ─> Install App ─> Pick repos
   ─> "Choose what Claude does" (Code review ✔, Steward ?) ─> Turn on ─> Test PR
```

**2. Who does what**

| Role | Can do |
|---|---|
| Claude Owner | All admin steps, levels, triggers, repos |
| GitHub org owner | Install and link the app, cover the org |
| Developer (write) | `@claude review`, `always`, REVIEW.md/CLAUDE.md |

**3. Trigger vs volume**

| Review runs | Reviews per PR |
|---|---|
| Manual | Only on request |
| Once after PR creation | About 1 |
| After every push | One per push (most) |

**4. Org-coverage rules**
```
Set org row ─> every repo takes it (overrides individual)
        except repos switched Off
Later per-repo change ─> "Custom"
```

**5. Off switches**

| Scope | Action |
|---|---|
| One repo (kept) | Edit → Code review off |
| One repo (gone) | Edit → Remove repository |
| GitHub org | Org row → Off |
| Everything | Main Review switch off |

## Short quotes
1. "Reviews run on Anthropic infrastructure, so you don't add workflow files to your repositories." — *Intro*
2. "Each repository starts set to review after every push, which runs the most reviews." — *Turn on Code Review*
3. "A new level applies to reviews that start after the change." — *Set the default review level*
4. "This can raise spend significantly." — *Cover a whole GitHub organization*

## Q&A
1. **Who turns Code Review on?** A Claude org Owner, on claude.ai.
2. **Where is the switch?** Organization settings > Claude Ship, under Review.
3. **Do you add workflow files?** No.
4. **Why might a repo be missing from the dialog?** The Claude GitHub App can't access it yet.
5. **Why are the app's permissions broad?** Other Claude features, such as GitHub Actions, share them.
6. **Default Review runs for a new repo?** After every push.
7. **Should Steward stay ticked?** Only if you want PR Steward as well.
8. **How do you verify setup?** Open a test PR and watch for the check run, or comment `@claude review` on a Manual repo.
9. **Does a level change affect running reviews?** No, only reviews that start afterwards.
10. **What does a tip comment do?** It explains why no review started.
11. **What can developers do without the Owner role?** Request or subscribe reviews and commit REVIEW.md / CLAUDE.md.
12. **Requirements to cover a whole GitHub org?** The connected account owns the org, the org is on github.com, and a spend limit is set.
13. **What happens to individually set repos when you set the org row?** They take the new value, unless they're switched off.
14. **Can you remove a repo while its org is covered?** No. Switch its Code review off instead.
15. **Does turning off the main switch delete the repo list?** No, the list is kept.

## Flashcards

| Front | Back |
|---|---|
| Admin location | Organization settings > Claude Ship |
| Required Claude role | Owner |
| Who installs the GitHub App | GitHub org owner |
| Repo add permission | Write access |
| New repo default trigger | After every push |
| Three triggers | Once after PR creation / After every push / Manual |
| Table short labels | Once per PR, Every push, Manual |
| Subscribe command | `@claude review always` |
| Default level | Standard |
| Per-repo follow org | Select "Default" |
| Tip setting | Show tips on pull requests (on by default) |
| Personal accounts for org coverage | Not eligible |
| Org coverage needs | Spend limit set |
| Differs from org row | Marked Custom |
| Remove repo effect | Another Claude org can claim it |
| Main switch off | Repo list kept |
| GHES step | Select instance in Connect GitHub dialog |
| Optional extra feature | PR Steward |
