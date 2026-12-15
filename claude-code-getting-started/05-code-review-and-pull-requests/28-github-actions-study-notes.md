# Claude Code GitHub Actions — Study Notes

> **Source:** [Claude Code GitHub Actions – Claude Code Docs](https://code.claude.com/docs/en/github-actions)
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

### What it is
`anthropics/claude-code-action` is a GitHub Action that runs Claude Code inside your workflows. You mention `@claude` in an issue or PR comment, and Claude analyses the code, makes changes and pushes commits. You can also give it a prompt so it runs automatically on any GitHub event. Related but separate products: **Code Review** (automatic PR review with no workflow file), **Claude Code in the cloud**, the **Agent SDK** (which the Action is built on) and **GitHub Enterprise Server** support.

### Setup
There are two setup paths, and both need repo admin access.
- **Quick setup:** run `/install-github-app` from Claude Code. It works only for github.com remotes; for GitLab or Bitbucket remotes it exits with a notice. The steps:
  1. Sign in with `gh auth login`.
  2. Run `claude` and then `/install-github-app`.
  3. Install the Claude GitHub App in the browser.
  4. Choose the workflows: the @claude mentions workflow, the PR review workflow, or both. If a `claude.yml` already exists, you can choose to skip the workflow update.
  5. Choose a credential: a subscription token or an API key. It is saved as the `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` secret.
  6. Confirm, then create and merge the PR it prepares.
  
  `Esc` stops setup. Changes already being written are finished, and Claude Code then lists what has been done.
- The review workflow posts inline comments, or one summary comment if it finds nothing. Before v2.1.229, reviews went only to the run log. To update an older file, add `--comment` and the `claude_args` line.
- **Manual setup:** install the app (Contents, Issues and Pull requests, all read/write), add a secret, and copy `examples/claude.yml` into `.github/workflows/`. If you use the OAuth token, change the input to `claude_code_oauth_token`. You generate that token with `claude setup-token`; it is available on Pro, Max, Ultra, Team and Enterprise.

### Organisations
Install the app once for the whole org, use an org-level Actions secret, and add the workflow to each repo (or use a reusable workflow). For shared secrets, prefer an API key, because an OAuth token is tied to one person's subscription. To avoid long-lived secrets altogether, use **workload identity federation**: the Action trades GitHub's OIDC token for API access through a Console service account. The inputs are `anthropic_federation_rule_id` (`fdrl_...`), `anthropic_organization_id`, an optional `anthropic_service_account_id` (`svac_...`) and an optional `anthropic_workspace_id` (`wrkspc_...`). This requires `id-token: write`.

### Uninstall
Delete the workflows that use the action (`claude.yml`, `claude-code-review.yml`). Delete the secrets, then revoke the key in the Console too, because deleting a secret does not invalidate the key. Uninstall the app only if Code Review or web auto-fix don't depend on it. If you used a cloud provider, also remove the provider secrets and the custom app secrets.

### App permissions
The official app is shared by every Claude GitHub feature, so it asks for a broad set of permissions: Actions, Checks, Contents, Discussions, Issues, PRs, Repository creation, Hooks and Workflows (read/write), plus several read-only ones. GitHub does not let you accept only part of that set. When the app adds a new permission, the owner has to approve it, and until then the old set stays in place. If you need minimal permissions, create a **custom app** with only Contents, Issues and PRs. A custom app covers only the Action, not Code Review or auto-fix.

### Modes
- **Interactive:** used when there is no `prompt` input. Claude waits for the trigger phrase (`@claude` by default) in comments, reviews, or the title or body of a new issue, and replies in a comment.
- **Automation:** used when a `prompt` is set. Claude runs straight away, and the output goes to the run log unless the prompt and its tools tell it to post somewhere.

### Who can trigger
- The triggering user needs **write access**. Exceptions are possible with `allowed_non_write_users` plus your own `github_token`. Scheduled runs skip this check.
- **Human actor:** bots are rejected unless they are listed in `allowed_bots`, which prevents trigger loops. Scheduled runs are attributed to whoever last edited the cron, so if that was a bot, list it.

### Examples
- **Mentions workflow:** triggers on `issue_comment` and `pull_request_review_comment`, with an `if:` that checks for `@claude`. The meaningful permissions are `id-token: write` (app auth) and `actions: read` (so Claude can see CI results). It uses `actions/checkout`.
- **Run a skill:** the prompt can be `/skill-name` for a skill in the repo (check out first), or `/plugin:skill` once you've installed the plugin with `plugin_marketplaces` and `plugins` (`name@marketplace`). The code-review example uses `--comment`, and `claude_args` allows `mcp__github_inline_comment__create_inline_comment`. That allowlist is required, because the inline-comment MCP server only starts when the tool is named there. Claude skips draft, closed, trivial and already-commented PRs. Secrets are withheld from runs triggered by fork PRs.
- **Schedule:** a `cron` trigger plus a prompt. Scheduled workflows run only from the default branch, and GitHub disables them in public repos after 60 days without activity. The example uses GitHub MCP tools instead of a checkout.

### Best practices
- Put your standards in `CLAUDE.md`.
- Store keys only as secrets, and use the least permissions you can.
- Watch costs: there are two kinds, Actions minutes and API tokens (or subscription usage). Reduce them with specific requests, issue templates, a short CLAUDE.md, `--max-turns`, workflow timeouts and concurrency limits.

### Cloud providers
Set `use_bedrock`, `use_vertex` or `use_foundry` to `"true"` and authenticate through OIDC (covered on the next page).

### Troubleshooting
- **No response:** check that the app is installed, workflows are enabled, the secret exists, `@claude` is written as a whole word, and the user has write access.
- **CI not running on Claude's commits:** commits made with the default `GITHUB_TOKEN` don't trigger workflows. Remove that input so the app identity is used, or use a custom app token.
- **Auth errors:** test the key locally with `claude` first.

### Advanced
Key inputs: `prompt`, `claude_args`, `anthropic_api_key`, `claude_code_oauth_token`, `github_token`, `plugin_marketplaces`, `plugins`, `settings`, `trigger_phrase` and the `use_*` flags. Useful `claude_args` flags: `--max-turns`, `--model`, `--mcp-config`, `--allowedTools` (alias `--allowed-tools`) and `--debug`. **Upgrading from beta:** change `@beta` to `@v1`, remove `mode`, rename `direct_prompt` to `prompt`, move `max_turns` and `model` into `claude_args`, and replace `custom_instructions` with `--append-system-prompt`.

> ⚠️ **Inconsistency flagged:** The schedule example uses the model `claude-opus-5-5` and the CLI example uses `claude-sonnet-5`, but the cloud-provider page uses `us.anthropic.claude-sonnet-4-6` for Bedrock. Check the model IDs that are current for you. A few sentences on the page also seem to be missing link text, for example "See the ___ for details".

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | claude-code-action | GitHub Action that runs Claude Code in workflows | A robot helper living in your GitHub |
| 2 | `@claude` mention | Default trigger phrase in comments | Calling the helper by name |
| 3 | `/install-github-app` | Quick setup command that only works for github.com | The "set it all up for me" button |
| 4 | Claude GitHub App | Official app identity used by Claude features | Claude's ID badge on GitHub |
| 5 | `ANTHROPIC_API_KEY` | API key secret | A key to Claude's door |
| 6 | `CLAUDE_CODE_OAUTH_TOKEN` | Subscription token from `claude setup-token` | A membership card instead of a key |
| 7 | Repository secret | Encrypted value that workflows can reference | A locked drawer for keys |
| 8 | Org-level secret | Secret shared across an org's repos | One drawer for the whole school |
| 9 | Reusable workflow | Job defined once and called by many repos | One recipe everyone uses |
| 10 | Workload identity federation | Swap the OIDC token for API access with no stored key | Showing your school ID instead of carrying a key |
| 11 | `id-token: write` | Permission that lets a job request an OIDC token | Permission to print your ID card |
| 12 | Federation rule ID | `fdrl_...` identifier for the Console rule | The rule saying which IDs are OK |
| 13 | Interactive mode | No prompt; waits for a mention | Helper waits until you call |
| 14 | Automation mode | Prompt set; runs on events | Helper does chores on a timer |
| 15 | Write-access check | Triggering user must be able to write | Only family can give orders |
| 16 | `allowed_non_write_users` | Exceptions to the write check | A guest pass |
| 17 | `allowed_bots` | Bots allowed to trigger runs | Letting certain robots ring the bell |
| 18 | Human actor check | Rejects bots by default to stop loops | Robots can't keep waking each other up |
| 19 | `prompt` input | Instructions or a skill invocation | The to-do note |
| 20 | `claude_args` | CLI flags passed to Claude Code | Extra settings knobs |
| 21 | `--allowedTools` | Pre-approved tools list | Tools the helper may use without asking |
| 22 | `--comment` | Makes the review skill post on the PR | "Write it on the homework" |
| 23 | Inline comment MCP | Tool that posts line comments; starts only if allowed | A pen that only works if you hand it over |
| 24 | `plugin_marketplaces` / `plugins` | Install plugins before the run | Packing a toolbox before work |
| 25 | Schedule trigger | `cron` event that runs from the default branch | An alarm clock |
| 26 | 60-day disable | Public repo schedules stop after inactivity | The alarm turns off if nobody's home |
| 27 | Custom GitHub App | Minimal-permission app just for the Action | Your own smaller ID badge |
| 28 | All-or-nothing permissions | You can't accept only part of an app's permissions | Take the whole lunchbox or none |
| 29 | `GITHUB_TOKEN` caveat | Commits made with it don't trigger CI | Footprints the alarm can't see |
| 30 | `--max-turns` | Caps the number of iterations | Only so many tries |
| 31 | Concurrency controls | Limit parallel runs | Only one helper in the kitchen |
| 32 | `CLAUDE.md` | Repo guidelines Claude follows | Classroom rules poster |
| 33 | `use_bedrock` / `use_vertex` / `use_foundry` | Route through a cloud provider | Getting Claude through a different shop |
| 34 | Beta → v1 upgrade | Change tag and rename/move inputs | Swapping to the new instruction book |
| 35 | `--append-system-prompt` | Replaces the old `custom_instructions` input | Adding a sticky note to the rules |

## Frameworks and mental models

**1. Setup path chooser**
```
Run Claude Code locally & repo on github.com? ── yes → /install-github-app
                                              └─ no / want control → manual (app + secret + claude.yml)
Many repos? → org app install + org secret + reusable workflow (+ federation)
```

**2. Mode detection**

| `prompt` input? | Mode | Output |
|---|---|---|
| No | Interactive | Comment on the issue or PR |
| Yes | Automation | Run log, unless told to post |

**3. Trigger gate**
```
event → human actor? (else allowed_bots) → write access? (else allowed_non_write_users; schedule skips) → run
```

**4. Credential options**

| Option | Best for |
|---|---|
| API key secret | Shared or org use |
| OAuth token | Personal subscription |
| Workload identity federation | No stored secrets |
| Cloud provider OIDC | Bedrock, Agent Platform, Foundry |

**5. Cost levers**

| Cost | Lever |
|---|---|
| Actions minutes | Timeouts, concurrency |
| Tokens | Specific prompts, short CLAUDE.md, `--max-turns`, issue templates |

**6. Beta → v1 checklist**
`@beta→@v1` · remove `mode` · `direct_prompt→prompt` · `max_turns`/`model` → `claude_args` · `custom_instructions` → `--append-system-prompt`

## Short quotes
1. "Mention @claude in a pull request or issue comment to have Claude analyze code, implement changes, and push commits." — *Introduction*
2. "If you delete a secret, the credential it held stays valid." — *Uninstall*
3. "GitHub doesn't let you accept a subset." — *GitHub App permissions*
4. "Never commit API keys or OAuth tokens directly to your repository." — *Protect your credentials*
5. "GitHub doesn't trigger workflows on commits made with the default GITHUB_TOKEN." — *Troubleshooting*

## Q&A
1. **What are the two setup paths?** Quick setup with `/install-github-app`, or manual setup: install the app, add a secret, copy `claude.yml`.
2. **When does quick setup refuse to run?** When the git remote isn't on github.com, for example GitLab or Bitbucket.
3. **Which secret names are used?** `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN`.
4. **How do you generate an OAuth token?** Run `claude setup-token` locally.
5. **Why prefer an API key for org-wide secrets?** An OAuth token is tied to one person's subscription.
6. **What does workload identity federation avoid?** Storing a long-lived secret.
7. **How does the Action pick a mode?** If a `prompt` input is set, it runs in automation mode. Otherwise it runs in interactive mode.
8. **What two checks run before Claude starts?** That the user has write access and that the actor is human, not a bot.
9. **Why is `actions: read` in the mentions example?** So Claude can read CI results on PRs.
10. **Why must `claude_args` list the inline comment tool?** The MCP server that posts inline comments starts only when the tool is named in `--allowedTools`.
11. **Which PRs does the review skill skip?** Drafts, closed PRs, trivial or automated PRs, and PRs it has already commented on.
12. **What are the limits on scheduled workflows?** They run only from the default branch, and in public repos they are disabled after 60 days of inactivity.
13. **What if your org wants minimal app permissions?** Create a custom app with only Contents, Issues and PRs.
14. **Why might CI not run on Claude's commits?** They were pushed with the default `GITHUB_TOKEN`.
15. **What two costs does a run incur?** GitHub Actions minutes and API tokens (or subscription usage).
16. **What does deleting a secret not do?** It doesn't revoke the key. You also have to delete the key in the Console.
17. **How do you route inference through Bedrock?** Set `use_bedrock: "true"` and use OIDC.
18. **What replaces `custom_instructions` in v1?** `--append-system-prompt` inside `claude_args`.

## Flashcards

| Front | Back |
|---|---|
| Action name | `anthropics/claude-code-action@v1` |
| Default trigger phrase | `@claude` |
| Quick setup command | `/install-github-app` |
| GitHub CLI sign-in | `gh auth login` |
| Workflow file directory | `.github/workflows/` |
| Review workflow file | `claude-code-review.yml` |
| Minimal custom app permissions | Contents, Issues, Pull requests |
| Federation rule prefix | `fdrl_` |
| Service account prefix | `svac_` |
| Permission needed for OIDC | `id-token: write` |
| Allow bots to trigger runs | `allowed_bots` |
| Allow non-writers to trigger | `allowed_non_write_users` + `github_token` |
| Post review on the PR | `--comment` |
| Cap iterations | `--max-turns` |
| Change trigger word | `trigger_phrase` |
| Version that added on-PR reviews | v2.1.229 |
| Schedule auto-disable | 60 days without activity (public repos) |
| Vertex flag | `use_vertex: "true"` |
| Alias of `--allowedTools` | `--allowed-tools` |
| Beta prompt input renamed to | `prompt` (was `direct_prompt`) |
