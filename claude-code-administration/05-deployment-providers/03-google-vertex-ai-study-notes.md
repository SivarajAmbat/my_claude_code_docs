# Claude Code on Google Cloud's Agent Platform (Vertex AI) — Study Notes

> **Source:** [Claude Code on Google Cloud's Agent Platform – Claude Code Docs](https://code.claude.com/docs/en/google-vertex-ai)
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

### Scope
This page covers the Google-managed route to Claude on GCP: **Agent Platform, formerly Vertex AI**. The Anthropic-managed "Claude Models on Google Cloud" has its own page. For the Desktop Code tab, either your admin configures it or you follow the single-machine setup.

### Prerequisites
A GCP account with billing, a project with the Agent Platform API enabled, access to Claude models, `gcloud` installed, and quota in your region.

### Sign in with the wizard
Enable the API and request models in Model Garden → run `claude` → "3rd-party platform" → **Google Vertex AI** (the old label is still used) → choose ADC from gcloud, a service-account key file or existing environment credentials → set the project and region → check and pin models. The result is saved to the `env` block of user settings. Run `/login` (when signed in) or `/setup-vertex` to change it later.

### Regions
`CLOUD_ML_REGION` accepts `global`, a multi-region (`eu`, `us`, which use the `aiplatform.eu.rep.googleapis.com` / `aiplatform.us.rep.googleapis.com` hosts) or a specific region such as `us-east5`. Not every model is offered on every endpoint type.

### Manual setup
1. **Enable the API:** `gcloud config set project ID`, then `gcloud services enable aiplatform.googleapis.com`.
2. **Request model access** in Model Garden. Approval can take 24–48 hours.
3. **Credentials:** standard Google auth or ADC, including workload identity federation through `GOOGLE_APPLICATION_CREDENTIALS`. Requests always go to `ANTHROPIC_VERTEX_PROJECT_ID`, even if other project variables or the credential file name a different project.
   - **`gcpAuthRefresh`** (for example, `gcloud auth application-default login`): runs when credentials are expired or can't be loaded. Claude Code first tests for a token. If that test takes more than 5 seconds, it skips the refresh until a real credential failure happens (fixed in v2.1.261). Output is shown, but interactive input isn't supported. It times out after 3 minutes. When it's set in project settings, it runs under workspace trust rules, including in untrusted folders in some modes.
4. **Configure:** `CLAUDE_CODE_USE_VERTEX=1`, `CLOUD_ML_REGION=global`, `ANTHROPIC_VERTEX_PROJECT_ID`. Optional: `ANTHROPIC_VERTEX_BASE_URL` and per-model `VERTEX_REGION_CLAUDE_*` overrides for models that don't support global. Fallbacks: `VERTEX_REGION_CLAUDE_*` → `CLOUD_ML_REGION` → `us-east5`. Malformed values are ignored. Prompt caching is on (`DISABLE_PROMPT_CACHING=1` turns it off, and `ENABLE_PROMPT_CACHING_1H=1` costs more). `/logout` doesn't apply. Tool search is on for Opus/Sonnet/Haiku 4.5 and later. Older models load MCP tools upfront, and `ENABLE_TOOL_SEARCH=true` can't change that. `ENABLE_TOOL_SEARCH=false` turns it off everywhere. Contact Google for higher rate limits.
5. **Pin models:** unpinned, opus → Opus 5.5, sonnet → Sonnet 5.5, haiku → Haiku 4.5. The defaults are primary `claude-opus-5-5` and small/fast `claude-sonnet-5-5`. Vertex IDs use `@date` (for example, `claude-haiku-4-5@20251001`). Background tasks use Sonnet unless you choose a primary model or set Haiku. Unpinned sessions bill at the Opus rate.
6. **Verify:** `/status` shows the provider "Google Vertex AI" plus the project, region and model lines. If the provider line is missing, the env vars aren't reaching the process.

### Startup checks and fallbacks
These match Bedrock's: an offer to update older pins (accepting writes to user settings and restarts), managed pins skipped (v2.1.314), a session-only fallback to earlier versions and then to Sonnet, `--model`/`ANTHROPIC_MODEL` versions counted as pins, refusals remembered for up to a day and rechecked after 10 minutes, and `availableModels` + `enforceAvailableModels` (v2.1.287 or later) using plain IDs such as `claude-opus-4-8`. A model disabled mid-session shows "Switched to <fallback>…". Pinned or explicitly chosen models fail instead.

### IAM
`roles/aiplatform.user` covers `aiplatform.endpoints.predict`, which handles invocation and token counting. You can make a custom role with just that permission. A dedicated GCP project makes cost tracking easier.

### 1M context
The 1M window is the default for Fable, Sonnet 5+, Haiku 5.5 and Opus 4.7+. Opus/Sonnet 4.6 need `[1m]`. You can choose to keep 200K instead. Before v2.1.287 the newer models needed the suffix.

### Troubleshooting
- "Could not load the default credentials" → run `gcloud auth application-default login` or set `GOOGLE_APPLICATION_CREDENTIALS`.
- Quota problems → Cloud Console quotas.
- 404 model not found → check that the model is Enabled in Model Garden, check the location (some models are global or multi-region only), and change the model or set a `VERTEX_REGION_CLAUDE_*` override.
- 429 → make sure both the primary and small/fast models exist in that region, or switch to `global`.

> ⚠️ **Source inconsistencies:** the page uses three names (Agent Platform, Vertex AI, "Google Vertex AI" in the UI). It says the sonnet alias and small/fast default are Sonnet 5.5, but then suggests "Sonnet 5" as the primary model and pins `claude-sonnet-5` in the example. Bedrock's sonnet alias is Sonnet 4.5, so the providers differ. The variable that disables remembered refusals and the 200K opt-out variable didn't come through in the fetched text. In "Start a session on a specific model" only the opus alias is named, though Sonnet is clearly meant too.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Agent Platform (Vertex AI) | Google-managed Claude on GCP | Google's kitchen that cooks Claude |
| 2 | Claude Models on Google Cloud | Anthropic-managed alternative on GCP | Anthropic's own stall in Google's mall |
| 3 | `CLAUDE_CODE_USE_VERTEX` | Env flag that routes to Agent Platform | The switch to Google's kitchen |
| 4 | `ANTHROPIC_VERTEX_PROJECT_ID` | The project that receives every request | Which house the mail goes to |
| 5 | `CLOUD_ML_REGION` | Global, multi-region or regional location | Which town to cook in |
| 6 | Global endpoint | Location-agnostic serving, best availability | Any kitchen that's free |
| 7 | Multi-region | `eu`/`us` locations on `rep` hosts | A group of nearby kitchens |
| 8 | `VERTEX_REGION_CLAUDE_*` | Per-model region overrides | This dish comes from that town |
| 9 | Model Garden | GCP catalog where you request Claude access | The menu where you ask for dishes |
| 10 | Access approval | Can take 24–48 hours | Waiting for the shop to say yes |
| 11 | ADC | Application Default Credentials | Your computer's default ID card |
| 12 | Service account key | JSON key file for a robot identity | A badge for a robot worker |
| 13 | Workload identity federation | External identities through credential config | Using another club's badge |
| 14 | `GOOGLE_APPLICATION_CREDENTIALS` | Path to the credential file | Where the badge is kept |
| 15 | `gcpAuthRefresh` | Command run when credentials are expired | Getting a new badge when the old one expires |
| 16 | 5-second check | Token test before refreshing | A quick "does my badge still work?" |
| 17 | 3-minute timeout | Limit on the refresh command | Don't wait forever at the desk |
| 18 | `/setup-vertex` | Reopens the wizard | Calling the helper back |
| 19 | Tool search | Loads MCP tools on demand (4.5+ models) | Fetching toys only when needed |
| 20 | Upfront tool loading | Older models load all MCP tools | Dumping the whole toy box out |
| 21 | Model pinning | `ANTHROPIC_DEFAULT_*_MODEL` | Always the same flavor |
| 22 | `@date` ID | Vertex version format, e.g. `claude-haiku-4-5@20251001` | A flavor with its batch date |
| 23 | Small/fast model | Background-task model (Sonnet here) | The helper for small chores |
| 24 | Startup check | Checks access and offers pin updates | Checking the pantry first |
| 25 | Session fallback | Moves down a version when the default is missing | Plan B for today only |
| 26 | `enforceAvailableModels` | Limits checks to the allowlist | Only the approved menu |
| 27 | `roles/aiplatform.user` | Role that grants invoke permission | The permission slip |
| 28 | `aiplatform.endpoints.predict` | Permission to invoke and count tokens | The exact rule on the slip |
| 29 | 1M context | Large window, default on newer models | A giant notebook |
| 30 | 429 error | Rate or quota limit | Too many orders at once |

## Frameworks and mental models

**1. Which GCP page?**

| You use | Page |
|---|---|
| Google-managed Vertex / Agent Platform | This one |
| Anthropic-managed Claude on Google Cloud | Its own setup page |
| Desktop app, admin-installed | Ask your admin |

**2. Setup pipeline**
```
Enable aiplatform API → Model Garden access (24–48h) → credentials (ADC/SA/WIF)
  → CLAUDE_CODE_USE_VERTEX=1 + CLOUD_ML_REGION + PROJECT_ID → pin → /status
```

**3. Region resolution**
```
Model-specific VERTEX_REGION_CLAUDE_* ──unset──> CLOUD_ML_REGION ──unset──> us-east5
```

**4. Endpoint types:** global (widest availability) · multi-region `eu`/`us` (rep hosts) · regional (e.g. `us-east5`, narrowest model list).

**5. Tool loading by model generation**

| Model | MCP tools |
|---|---|
| 4.5 and later | Tool search (default) |
| Earlier | Upfront, can't be overridden |

**6. Error triage**

| Error | Fix |
|---|---|
| Default credentials missing | `gcloud auth application-default login` |
| 404 model | Enable in Model Garden / change location |
| 429 | Check regional support or use `global` |
| No provider in `/status` | Env vars not exported |

## Short quotes
1. "Model availability varies across specific regions, multi-region locations, and global endpoints." — *Region configuration*
2. "Wait for approval (may take 24-48 hours)" — *Request model access*
3. "if you don't pin a primary model, you're billed at the Opus rate" — *Pin model versions*
4. "Create a dedicated GCP project for Claude Code to simplify cost tracking and access control." — *IAM configuration*

## Q&A
1. **What is Agent Platform's old name?** Vertex AI.
2. **What label does the login prompt show?** "Google Vertex AI".
3. **Which API must be enabled?** `aiplatform.googleapis.com`.
4. **How long can model approval take?** 24–48 hours.
5. **Which project receives requests?** `ANTHROPIC_VERTEX_PROJECT_ID`, always.
6. **What does `gcpAuthRefresh` do?** Runs a login command when credentials expire or fail to load.
7. **What if the expiry check takes longer than 5 seconds?** The refresh is skipped until a real credential error happens.
8. **What is the default region fallback?** `us-east5`.
9. **How do you use a regional-only model with `global`?** Set its `VERTEX_REGION_CLAUDE_*` variable.
10. **Which models use tool search?** Opus/Sonnet/Haiku 4.5 and later.
11. **What are the unpinned defaults?** Primary `claude-opus-5-5`, small/fast `claude-sonnet-5-5`.
12. **How do you verify setup?** `/status` shows "Google Vertex AI", the project, the region and the model.
13. **Which IAM role is needed?** `roles/aiplatform.user` (`aiplatform.endpoints.predict`).
14. **What is the fix for "Could not load the default credentials"?** `gcloud auth application-default login`.
15. **What causes a 404 model error?** The model isn't enabled, or isn't offered in that location.
16. **What helps with 429 errors?** Using supported regions or `CLOUD_ML_REGION=global`.
17. **Does an unpinned fallback persist?** No, it lasts for the current session only.

## Flashcards

| Front | Back |
|---|---|
| Enable provider | `CLAUDE_CODE_USE_VERTEX=1` |
| Project var | `ANTHROPIC_VERTEX_PROJECT_ID` |
| Region var | `CLOUD_ML_REGION` |
| Region fallback | `us-east5` |
| Enable API | `gcloud services enable aiplatform.googleapis.com` |
| Wizard reopen | `/setup-vertex` |
| Refresh setting | `gcpAuthRefresh` |
| Refresh timeout | 3 minutes |
| Expiry-check limit | 5 seconds |
| Credential file var | `GOOGLE_APPLICATION_CREDENTIALS` |
| Endpoint override | `ANTHROPIC_VERTEX_BASE_URL` |
| Per-model region | `VERTEX_REGION_CLAUDE_*` |
| EU multi-region host | `aiplatform.eu.rep.googleapis.com` |
| Disable tool search | `ENABLE_TOOL_SEARCH=false` |
| Default primary | `claude-opus-5-5` |
| Default small/fast | `claude-sonnet-5-5` |
| Haiku pin example | `claude-haiku-4-5@20251001` |
| IAM role | `roles/aiplatform.user` |
| Permission | `aiplatform.endpoints.predict` |
| Allowlist min version | v2.1.287 |
| 1M on older models | Append `[1m]` |
| 429 tip | `CLOUD_ML_REGION=global` |
