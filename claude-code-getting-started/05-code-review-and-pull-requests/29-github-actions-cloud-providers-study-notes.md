# Use Claude Code GitHub Actions with Cloud Providers — Study Notes

> **Source:** [Use Claude Code GitHub Actions with cloud providers – Claude Code Docs](https://code.claude.com/docs/en/github-actions-cloud-providers)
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

### Purpose
By default, the Claude Code GitHub Action calls the Claude API. This page shows how to send inference through your own **Amazon Bedrock**, **Google Cloud's Agent Platform** (formerly Vertex AI) or **Microsoft Foundry** account instead. You set a provider input, and you configure the cloud to trust the workflow's **OIDC token**, so no long-lived cloud credential is stored in the repo. The page assumes you already know the main GitHub Actions page.

### Choose a provider
Use the provider where your organisation already has Claude access. Each is one input: `use_bedrock`, `use_vertex` or `use_foundry` set to `"true"`.

### Prerequisites
- Admin access to the repo.
- Permission to create identity resources in the cloud: IAM roles and an OIDC provider on AWS, WIF resources and service accounts on GCP, or Entra apps on Azure.
- Model access on the provider:
  - **Bedrock:** cross-region profiles (`us.` IDs) need access granted in every region of the group.
  - **Agent Platform:** the API enabled, plus Claude access.
  - **Foundry:** a resource with a Claude deployment.

### Step 1 — GitHub identity
The Action needs a GitHub identity to push commits and post comments. Three options:
- **Official Claude App.**
- **Custom GitHub App** with only Contents, Issues and PRs (read/write) and webhooks disabled. Generate a `.pem` key, note the App ID, and install the app on the repo.
- **Automatic `GITHUB_TOKEN`:** nothing to set up, but its commits don't trigger CI.

### Step 2 — Cloud trust
- **AWS:** add a GitHub OIDC provider (`https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`). Create an IAM role trusted as a web identity, with a scoped policy: `bedrock:InvokeModel`, `InvokeModelWithResponseStream`, `ListInferenceProfiles`, `GetInferenceProfile` and two aws-marketplace actions. Restrict trust to `repo:your-org/your-repo:*`, and note the role ARN.
- **GCP:** enable the IAM Credentials, STS and `aiplatform.googleapis.com` APIs. Create a Workload Identity Pool with a GitHub OIDC provider and a repo attribute condition. Create a service account that has only `roles/aiplatform.user`, and let the pool impersonate it. Note the provider's resource name and the service account email.
- **Azure:** register an Entra app (or a user-assigned managed identity) with a federated credential for the repo, and give it the Foundry User role. Note the client, tenant and subscription IDs.

### Step 3 — Secrets
| Provider | Secrets (names only) |
|---|---|
| Bedrock | `AWS_ROLE_TO_ASSUME` |
| Agent Platform | `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT` |
| Foundry | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` |
| Custom app | `APP_ID`, `APP_PRIVATE_KEY` |

### Step 4 — Workflow
The examples in `.github/workflows/claude.yml` share one shape:
1. Trigger on comments, review comments and new issues that contain `@claude`.
2. Grant `id-token: write`, which GitHub needs to issue the OIDC token.
3. Check out the repo.
4. Generate an app token with `actions/create-github-app-token@v2`.
5. Run a cloud login step: `aws-actions/configure-aws-credentials@v4`, `google-github-actions/auth@v2` or `azure/login@v2`.
6. Run `claude-code-action@v1` with `github_token`, the `use_*` flag and `--model`.

Per-provider details:
- **Bedrock:** region goes in `aws-region` (exported as `AWS_REGION`). The model ID carries the region-group prefix, for example `us.anthropic.claude-sonnet-4-6`.
- **Vertex:** `ANTHROPIC_VERTEX_PROJECT_ID` comes from the auth step's output, and `CLOUD_ML_REGION` is set, for example to `us-east5`.
- **Foundry:** set `ANTHROPIC_FOUNDRY_RESOURCE`. The endpoint is built from it, and credentials come through Azure's default credential chain.

If you use a different identity: for the official app, drop the token step and the `github_token` line. For the automatic token, use `github_token: ${{ secrets.GITHUB_TOKEN }}`.

**Public repo caveat:** any user's `@claude` comment starts the workflow. The credential steps run *before* the Action checks write access, which creates audit-log entries and uses minutes. Add an earlier step that checks permissions. You can add `--max-turns` to cap cost.

### Step 5 — Test
Comment `@claude`, then watch the run in the Actions tab.

### Troubleshooting
- **Auth errors** usually mean OIDC is misconfigured: `id-token: write` is missing, the repo condition doesn't match, or a secret name is wrong.
- **Trigger and CI problems** behave the same as on the main page.

> ⚠️ **Inconsistency flagged:** The Bedrock example uses a Sonnet **4.6** model ID, while the Vertex and Foundry examples use `claude-sonnet-5`. That may just be ID formats differing by provider, but check the current versions. The Bedrock role is described as needing marketplace actions that the page doesn't name. Some sentences on the page are missing link text.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Cloud provider routing | Sending Claude inference through your cloud account | Buying Claude through your own shop |
| 2 | OIDC token | Short-lived identity token GitHub issues to a job | A day pass with your name on it |
| 3 | `id-token: write` | Permission needed to mint the OIDC token | Permission to print the day pass |
| 4 | Short-lived credentials | Temporary cloud keys for each run | Keys that melt after use |
| 5 | `use_bedrock` | Input that turns on Bedrock | Flip the "AWS" switch |
| 6 | `use_vertex` | Input that turns on Agent Platform | Flip the "Google" switch |
| 7 | `use_foundry` | Input that turns on Foundry | Flip the "Microsoft" switch |
| 8 | GitHub identity | Who pushes commits and posts comments | Whose name is on the homework |
| 9 | Custom GitHub App | App with only the 3 needed permissions | A badge that opens only 3 doors |
| 10 | `.pem` private key | Key file used to sign app tokens | The secret stamp for the badge |
| 11 | `create-github-app-token` | Step that mints an app installation token | Making today's badge |
| 12 | `GITHUB_TOKEN` | Automatic token; its commits don't trigger CI | A quiet badge the alarms ignore |
| 13 | IAM OIDC provider | AWS trust for GitHub's issuer | AWS agreeing to read GitHub's passes |
| 14 | Audience `sts.amazonaws.com` | Expected token audience for AWS | Who the pass is addressed to |
| 15 | IAM role (web identity) | Role assumed with the OIDC token | A costume you can wear with the pass |
| 16 | Trust subject condition | `repo:org/repo:*` restriction | Only kids from this class |
| 17 | Bedrock invoke permissions | Minimal actions needed to call models | Only the "talk to Claude" button |
| 18 | Cross-region inference profile | `us.` model IDs spanning regions | One phone number ringing several offices |
| 19 | Workload Identity Pool | GCP container for external identities | Google's guest list |
| 20 | Attribute condition | Restricts the pool to your repo | Only names from your class |
| 21 | Service account impersonation | Pool acts as a dedicated service account | Borrowing a helper's uniform |
| 22 | `roles/aiplatform.user` | Minimal Vertex AI role | The basic "can use AI" badge |
| 23 | Microsoft Entra app | Azure identity with a federated credential | Microsoft's guest pass |
| 24 | Managed identity | Alternative to an Entra app | A built-in Azure ID |
| 25 | Foundry User role | Azure RBAC role used to call Foundry | Permission to use the AI shop |
| 26 | `ANTHROPIC_VERTEX_PROJECT_ID` | Env var for the GCP project | Which Google room to use |
| 27 | `CLOUD_ML_REGION` | Vertex region env var | Which Google building |
| 28 | `ANTHROPIC_FOUNDRY_RESOURCE` | Foundry resource name used to build the endpoint | The Microsoft shop's name |
| 29 | Pre-auth write check | Extra step to reject non-writers before cloud login | Checking the guest list before opening the gate |
| 30 | Repo secrets table | Provider-specific secret names | Labelled drawers per cloud |

## Frameworks and mental models

**1. Five-step setup**
```
1 GitHub identity → 2 Cloud trust (OIDC) → 3 Repo secrets → 4 Workflow file → 5 Test @claude
```

**2. Identity choice**

| Option | Pros | Cons |
|---|---|---|
| Official app | Easy | Broad permissions |
| Custom app | Minimal permissions | More setup, 2 extra secrets |
| `GITHUB_TOKEN` | Zero setup | Doesn't trigger CI |

**3. Provider at a glance**

| | Login action | Identity | Env |
|---|---|---|---|
| Bedrock | configure-aws-credentials@v4 | IAM role ARN | `AWS_REGION` |
| Agent Platform | google-github-actions/auth@v2 | WIF provider + SA | `ANTHROPIC_VERTEX_PROJECT_ID`, `CLOUD_ML_REGION` |
| Foundry | azure/login@v2 | Entra client/tenant/sub | `ANTHROPIC_FOUNDRY_RESOURCE` |

**4. Token flow**
```
GitHub job ─(id-token: write)→ OIDC token → cloud trust policy (repo match?)
          → short-lived creds → claude-code-action → model
```

**5. Auth error triage**
`id-token: write` present? → repo condition exact? → secret names match? → model access in region?

## Short quotes
1. "The workflow authenticates with that token, so you store no long-lived cloud credential in your repository." — *Introduction*
2. "Use the one where your organization already has Claude model access." — *Choose your provider*
3. "GitHub doesn't trigger your CI workflows on commits made with it." — *Choose a GitHub identity*
4. "Authentication errors: usually an OIDC misconfiguration." — *Troubleshooting*

## Q&A
1. **Why use a cloud provider?** To use your existing cloud's Claude access and billing, with no stored long-lived credentials.
2. **Which inputs select the provider?** `use_bedrock`, `use_vertex` or `use_foundry` set to `"true"`.
3. **What permission does every example need?** `id-token: write`.
4. **What are the three GitHub identity options?** The official app, a custom app, or `GITHUB_TOKEN`.
5. **Which permissions does a custom app need?** Contents, Issues and Pull requests, all read/write.
6. **What are the AWS OIDC provider URL and audience?** `https://token.actions.githubusercontent.com` and `sts.amazonaws.com`.
7. **How do you restrict an AWS role to one repo?** With a trust subject condition like `repo:org/repo:*`.
8. **Which GCP APIs must be enabled?** IAM Credentials, STS and `aiplatform.googleapis.com`.
9. **What role does the GCP service account get?** `roles/aiplatform.user` only.
10. **Which Azure IDs become secrets?** Client ID, tenant ID and subscription ID.
11. **What's special about Bedrock model IDs?** They carry a region-group prefix such as `us.`, and access must be granted in every region of the group.
12. **Why is there a cost and audit risk on public repos?** Cloud login runs before the Action's write-access check, so an outsider's comment still signs in.
13. **How do you mitigate that?** Add a step that verifies the commenter's write access before the credential steps.
14. **What changes if you use the official app?** Remove the token-generation step and the `github_token` line.
15. **First things to check on an auth error?** `id-token: write`, an exact repo match, and the secret names.

## Flashcards

| Front | Back |
|---|---|
| Bedrock flag | `use_bedrock: "true"` |
| Agent Platform flag | `use_vertex: "true"` |
| Foundry flag | `use_foundry: "true"` |
| GitHub OIDC issuer | `https://token.actions.githubusercontent.com` |
| AWS audience | `sts.amazonaws.com` |
| Bedrock secret | `AWS_ROLE_TO_ASSUME` |
| GCP secrets | `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT` |
| Azure secrets | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` |
| Custom app secrets | `APP_ID`, `APP_PRIVATE_KEY` |
| App token action | `actions/create-github-app-token@v2` |
| AWS login action | `aws-actions/configure-aws-credentials@v4` |
| GCP login action | `google-github-actions/auth@v2` |
| Azure login action | `azure/login@v2` |
| Vertex project env var | `ANTHROPIC_VERTEX_PROJECT_ID` |
| Vertex region example | `us-east5` |
| Foundry env var | `ANTHROPIC_FOUNDRY_RESOURCE` |
| GCP minimal role | `roles/aiplatform.user` |
| Azure role | Foundry User |
