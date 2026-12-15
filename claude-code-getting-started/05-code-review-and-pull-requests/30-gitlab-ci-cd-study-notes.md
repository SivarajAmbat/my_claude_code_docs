# Claude Code GitLab CI/CD — Study Notes

> **Source:** [Claude Code GitLab CI/CD – Claude Code Docs](https://code.claude.com/docs/en/gitlab-ci-cd)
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

### Status
The GitLab integration is in **beta** and is **maintained by GitLab**, so support goes through a GitLab issue. It is built on the Claude Code CLI and the Agent SDK, so you can use Claude programmatically in CI jobs.

### Why use it
- Describe a task and get a full MR back.
- Turn issues into code with a single mention.
- Claude follows `CLAUDE.md` and your existing code patterns.
- Setup is one job plus one masked variable.
- You can choose between the Claude API, Bedrock and Agent Platform to meet residency and procurement needs.
- It runs on your own runners, under your branch protection and approval rules.

### How it works
GitLab listens for triggers, such as an `@claude` comment. The job then gathers context from the thread and the repo, builds a prompt and runs Claude Code. The results come back through MRs. You choose the provider (Claude API, Bedrock or Agent Platform) and can use regional endpoints for latency and data sovereignty.

### What Claude can do
Create and update MRs, analyse performance regressions, implement features in a branch, fix bugs, and keep iterating in response to follow-up comments.

### Quick setup
1. Add a masked `ANTHROPIC_API_KEY` under Settings → CI/CD → Variables.
2. Add a `claude` job to `.gitlab-ci.yml`:
   - an `ai` stage on a `node:24-alpine` image;
   - `rules` for `web` and `merge_request_event` triggers;
   - install git, curl and bash, then run the native installer;
   - add `~/.local/bin` to PATH, because the installer puts `claude` there and that folder isn't on PATH in the image;
   - optionally start a GitLab MCP server;
   - run `claude -p "..."` with `--permission-mode acceptEdits`, `--allowedTools "Bash Read Edit Write mcp__gitlab"` and `--debug`.
3. Test by running the job manually from CI/CD → Pipelines, or from an MR.

### Manual setup (recommended for production)
1. Set up provider access: an API key variable, AWS OIDC plus an IAM role, or GCP Workload Identity Federation.
2. Set up GitLab API credentials: `CI_JOB_TOKEN` by default, or a Project Access Token with `api` scope stored as `GITLAB_ACCESS_TOKEN`.
3. Add the job.
4. Optionally enable mentions: a "Comments (notes)" webhook sends events to a listener, and the listener calls the pipeline trigger API with `AI_FLOW_INPUT`, `AI_FLOW_CONTEXT` and related variables.

### Example uses
`@claude implement this feature…`, `@claude suggest a concrete approach to cache…` and `@claude fix the TypeError…`. Claude works in a branch and opens or updates an MR.

### Bedrock (OIDC)
- **Prerequisites:** Bedrock model access, GitLab set up as an OIDC provider in IAM, and a role restricted to your project and protected refs. Variables: `AWS_ROLE_TO_ASSUME`, `AWS_REGION`.
- **In the job:** the `id_tokens:` block mints `GITLAB_OIDC_TOKEN`, with `aud` set to match the IAM provider's audience (for example the GitLab URL). The job writes the token to a file, calls `aws sts assume-role-with-web-identity`, and exports the temporary keys with `jq`. It sets `CLAUDE_CODE_USE_BEDROCK=1`.
- Model IDs carry region prefixes, for example `us.anthropic.claude-sonnet-4-6`.

### Agent Platform (WIF)
- **Variables:** `GCP_WORKLOAD_IDENTITY_PROVIDER` (the resource name *without* the `//iam.googleapis.com/` prefix), `GCP_SERVICE_ACCOUNT`, `GCP_PROJECT_ID` and `CLOUD_ML_REGION` (for example `us-east5`).
- **In the job:** it uses the `google-cloud-cli:slim` image and writes the OIDC token to a file. It then writes an `external_account` credential config whose `credential_source` points at that file. It sets `GOOGLE_APPLICATION_CREDENTIALS` (Application Default Credentials), runs `gcloud auth login --cred-file`, and sets `CLAUDE_CODE_USE_VERTEX=1` and `ANTHROPIC_VERTEX_PROJECT_ID`.
- No service account keys are stored.

### Best practices
- Keep `CLAUDE.md` at the repo root.
- Never commit keys. Use masked or protected variables, and use OIDC where you can.
- Limit job permissions and network egress.
- Review Claude's MRs as you would any contributor's.
- For performance, keep `CLAUDE.md` concise, write clear descriptions, and cache package installs.

### Costs
There are two kinds: runner minutes and API tokens. Reduce them with specific commands, `--max-turns`, job timeouts and concurrency limits.

### Troubleshooting
- **No response:** check that the pipeline is actually triggered, the variables exist, and the comment says `@claude` (not `/claude`).
- **Can't comment or open MRs:** check the token's permissions or use a PAT with `api` scope, make sure `mcp__gitlab` is allowed, and make sure the job has the MR context or the `AI_FLOW_*` variables.
- **Auth errors:** check that the key is valid, the OIDC/WIF setup is correct, and the region and model are available.

### Advanced
- Flags and settings: `-p`, `--max-turns`, the GitLab `timeout:` keyword (for example `30m`), `ANTHROPIC_API_KEY` (only for the Claude API) and provider env vars.
- Flags vary by version, so run `claude --help` to check.
- You customise behaviour through `CLAUDE.md` and per-job `-p` prompts (review, implement, refactor).

> ⚠️ **Inconsistencies flagged:**
> - The page says setup is "one job plus a masked variable", but mention-driven triggering needs your own webhook listener. `@claude` comments don't work out of the box.
> - The Advanced section refers to the `@anthropic-ai/claude-code` package version, while the jobs install with the native `install.sh` script.
> - The intro lists only the Claude API, Bedrock and Agent Platform. Unlike the GitHub pages, Foundry isn't covered.
> - The quick-setup image is `node:24-alpine3.21`, even though the native installer doesn't need Node.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | GitLab CI/CD integration | Runs Claude Code in GitLab pipeline jobs | A robot on GitLab's assembly line |
| 2 | Beta, GitLab-maintained | Early feature supported by GitLab | A new toy the other shop looks after |
| 3 | Merge request (MR) | GitLab's version of a pull request | Asking to add your drawing to the class book |
| 4 | `.gitlab-ci.yml` | Pipeline definition file | The factory instruction sheet |
| 5 | Masked CI/CD variable | Secret hidden in job logs | A key you can't see in photos |
| 6 | Protected variable | Only available on protected refs | A key only for the main room |
| 7 | `stage: ai` | Pipeline stage for the Claude job | The robot's station |
| 8 | `rules` | When the job runs (web, MR event) | When the robot wakes up |
| 9 | `CI_PIPELINE_SOURCE` | What started the pipeline | Who pressed the button |
| 10 | Native installer | `curl -fsSL https://claude.ai/install.sh \| bash` | Downloading the robot |
| 11 | PATH fix | Add `~/.local/bin` to PATH | Telling the computer where the robot sleeps |
| 12 | `claude -p` | Run with a one-shot prompt | Giving one instruction note |
| 13 | `--permission-mode acceptEdits` | Auto-accept file edits | "You can change files without asking" |
| 14 | `--allowedTools` | Pre-approved tools, including `mcp__gitlab` | Tools on the robot's belt |
| 15 | GitLab MCP server | Lets Claude talk to the GitLab API | A phone line to GitLab |
| 16 | `AI_FLOW_*` variables | Input, context and event passed via the trigger API | The note explaining the job |
| 17 | Webhook listener | Your service that turns `@claude` notes into pipeline triggers | A doorbell wired to the factory |
| 18 | Pipeline trigger API | Starts a pipeline with variables | The factory start button |
| 19 | `CI_JOB_TOKEN` | Default per-job GitLab token | Today's worker badge |
| 20 | Project Access Token | PAT with `api` scope, stored as `GITLAB_ACCESS_TOKEN` | A stronger badge |
| 21 | `id_tokens:` | GitLab keyword that mints an OIDC JWT | Printing an ID card |
| 22 | `GITLAB_OIDC_TOKEN` | The minted OIDC token | The ID card itself |
| 23 | `aud` | Audience that must match the cloud config | Who the card is for |
| 24 | `assume-role-with-web-identity` | AWS STS call that swaps OIDC for temporary keys | Trading the card for a day key |
| 25 | `CLAUDE_CODE_USE_BEDROCK` | Env flag to use Bedrock | Switch to the AWS shop |
| 26 | Workload Identity Federation | GCP trust for external OIDC | Google accepting GitLab's card |
| 27 | `external_account` config | Credential JSON pointing to the token file | Instructions for using the card |
| 28 | `GOOGLE_APPLICATION_CREDENTIALS` | Path to the ADC config | Where the instructions are kept |
| 29 | `CLAUDE_CODE_USE_VERTEX` | Env flag to use Agent Platform | Switch to the Google shop |
| 30 | `CLOUD_ML_REGION` | Vertex region | Which Google building |
| 31 | `timeout:` | GitLab job time limit | A kitchen timer |
| 32 | `--max-turns` | Caps Claude's iterations | Only so many tries |
| 33 | Egress limits | Restrict the job's network access | Only certain roads allowed |
| 34 | `CLAUDE.md` | Repo rules Claude follows | Classroom rules poster |

## Frameworks and mental models

**1. Event → MR flow**
```
@claude note → webhook listener → trigger API (AI_FLOW_*) → claude job
   → gathers context → claude -p … → branch commits → MR for human review
```

**2. Quick vs manual setup**

| | Quick | Manual (production) |
|---|---|---|
| Provider | Claude API key | API, Bedrock OIDC or GCP WIF |
| GitLab auth | Default | `CI_JOB_TOKEN` or PAT (`api`) |
| Mentions | Not wired | Webhook + trigger API |

**3. Provider env cheat sheet**

| Provider | Flag | Key vars |
|---|---|---|
| Claude API | — | `ANTHROPIC_API_KEY` |
| Bedrock | `CLAUDE_CODE_USE_BEDROCK=1` | `AWS_ROLE_TO_ASSUME`, `AWS_REGION` |
| Agent Platform | `CLAUDE_CODE_USE_VERTEX=1` | `GCP_*`, `CLOUD_ML_REGION`, `ANTHROPIC_VERTEX_PROJECT_ID` |

**4. Keyless OIDC pattern (both clouds)**
```
id_tokens → GITLAB_OIDC_TOKEN → write to file → cloud exchanges it → temporary creds → claude
```

**5. "Can't post" checklist**
token permissions/PAT `api` → `mcp__gitlab` in `--allowedTools` → MR context or `AI_FLOW_*` present

**6. Cost controls**
Specific prompts · `--max-turns` · `timeout:` · concurrency limits · cache installs · concise CLAUDE.md

## Short quotes
1. "This integration is maintained by GitLab." — *Intro note*
2. "Runs in your GitLab runners with your branch protection and approvals" — *Why use Claude Code with GitLab?*
3. "Review Claude's MRs like any other contributor" — *Security considerations*
4. "With Workload Identity Federation, you do not need to store service account keys." — *Agent Platform job example*
5. "Exact flags and parameters may vary by version" — *Common parameters and variables*

## Q&A
1. **Who maintains the GitLab integration?** GitLab. It is in beta.
2. **What's the minimal setup?** A masked `ANTHROPIC_API_KEY` variable and a `claude` job in `.gitlab-ci.yml`.
3. **Why does the job change PATH?** The installer puts `claude` in `~/.local/bin`, which isn't on PATH in the image.
4. **Which flags does the sample `claude` command use?** `-p`, `--permission-mode acceptEdits`, `--allowedTools "Bash Read Edit Write mcp__gitlab"` and `--debug`.
5. **How do `@claude` comments trigger a job?** A notes webhook sends them to your listener, which calls the trigger API with `AI_FLOW_*` variables.
6. **Which GitLab token does it use by default?** `CI_JOB_TOKEN`. Use a PAT with `api` scope if it needs more access.
7. **How does the Bedrock job get AWS credentials?** It mints an OIDC token through `id_tokens`, then calls `aws sts assume-role-with-web-identity`.
8. **What must `aud` match?** The audience configured on the cloud OIDC or WIF provider.
9. **What format does `GCP_WORKLOAD_IDENTITY_PROVIDER` use?** The resource name without the `//iam.googleapis.com/` prefix.
10. **How does Claude Code pick up GCP credentials?** Through `GOOGLE_APPLICATION_CREDENTIALS`, which points to an `external_account` config (ADC).
11. **Which env flags select the cloud provider?** `CLAUDE_CODE_USE_BEDROCK=1` or `CLAUDE_CODE_USE_VERTEX=1`.
12. **What are the two cost categories?** Runner minutes and API tokens.
13. **The job can't open MRs. What do you check?** Token permissions, `mcp__gitlab` in the allowed tools, and that MR context or the `AI_FLOW_*` variables are present.
14. **How do you limit total job time?** With GitLab's `timeout:` keyword, for example `30m`.
15. **What are the two main ways to customise Claude?** `CLAUDE.md` and per-job `-p` prompts.
16. **How do you find out which flags are supported?** Run `claude --help` in the job.

## Flashcards

| Front | Back |
|---|---|
| Pipeline file | `.gitlab-ci.yml` |
| Where to add variables | Settings → CI/CD → Variables |
| API key variable | `ANTHROPIC_API_KEY` (masked) |
| Sample stage name | `ai` |
| Sample rule sources | `web`, `merge_request_event` |
| Installer location | `~/.local/bin` |
| Edit auto-accept flag | `--permission-mode acceptEdits` |
| GitLab MCP tool name | `mcp__gitlab` |
| Trigger payload vars | `AI_FLOW_INPUT`, `AI_FLOW_CONTEXT`, `AI_FLOW_EVENT` |
| PAT variable name | `GITLAB_ACCESS_TOKEN` |
| PAT scope | `api` |
| OIDC keyword | `id_tokens:` |
| Minted token var | `GITLAB_OIDC_TOKEN` |
| Bedrock flag | `CLAUDE_CODE_USE_BEDROCK=1` |
| Vertex flag | `CLAUDE_CODE_USE_VERTEX=1` |
| AWS STS call | `assume-role-with-web-identity` |
| ADC env var | `GOOGLE_APPLICATION_CREDENTIALS` |
| Vertex region example | `us-east5` |
| Job time limit keyword | `timeout:` |
| Status of integration | Beta, maintained by GitLab |
