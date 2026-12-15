# Claude Code on Microsoft Foundry — Study Notes

> **Source:** [Claude Code on Microsoft Foundry – Claude Code Docs](https://code.claude.com/docs/en/microsoft-foundry)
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
The page is about pointing the Claude Code **CLI** at Claude models hosted in Microsoft Foundry (Azure). For the Desktop app's Code tab, either an admin configures it (org-managed install) or you enter the Foundry connection and model values during single-machine setup.

### Prerequisites
- An Azure subscription with Foundry access.
- RBAC rights to create Foundry resources and deployments.
- Azure CLI — optional, only if you have no other way to get credentials.
- For multi-user rollouts: pin model versions first.

### Step 1 — Provision a resource
In the Foundry portal, create a resource (note its name) and create deployments for Opus, Sonnet and Haiku (note each deployment name). Each deployment also has a setting that decides whether inference runs on Azure or on Anthropic infrastructure.

### Step 2 — Credentials (three options)
- **API key** — copy from the portal's *Endpoints and keys* section into `ANTHROPIC_FOUNDRY_API_KEY`.
- **Microsoft Entra ID** — leave both key and token unset; Claude Code uses the Azure SDK default credential chain (e.g. `az login`).
- **Bearer token** — another process fetches an Entra token; you pass it in `ANTHROPIC_FOUNDRY_AUTH_TOKEN`, sent as `Authorization: Bearer`.
- Precedence: auth token > API key > default chain. `/logout` is unavailable because Azure handles auth.

### Step 3 — Enable Foundry
Set `CLAUDE_CODE_USE_FOUNDRY=1` and either `ANTHROPIC_FOUNDRY_RESOURCE` (just the name, e.g. `my-resource`) or the full `ANTHROPIC_FOUNDRY_BASE_URL` (`https://{resource}.services.ai.azure.com/anthropic`).

### Step 4 — Pin model versions
Without pinning, aliases like `opus`/`sonnet` map to Claude Code's built-in Foundry default, which may lag or not be deployed in your account. If missing, Claude Code falls back to an older model (message starts "Switched to …") or fails. Choose a specific version in Azure, not auto-update. Set `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL` to deployment names.
- Background tasks (e.g. session titles) normally use a small/fast Haiku-class model; on Foundry this defaults to the primary model since not every account has Haiku. Set the Haiku variable to use one.
- Prompt caching is automatic; `ENABLE_PROMPT_CACHING_1H=1` requests a 1-hour TTL (billed higher) instead of 5 minutes.

### Step 5 — Run
Run `claude`. There is no interactive setup wizard (unlike Bedrock and Google's Agent Platform). Check with `/status` — the API provider line should say Microsoft Foundry plus the resource/base URL.

### Azure RBAC
For Entra ID or Entra-issued bearer tokens, give the identity the Foundry User (formerly Azure AI User) or Cognitive Services User role on the resource; custom roles if needed.

### 1M token context window
Newer models (Fable models, Sonnet 5+, Haiku 5.5, Opus 4.7+) get 1M context by default on Foundry. Claude Code infers the model from the deployment name — name deployments by model ID, or map with `modelOverrides` in `settings.json`. `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` keeps 200K. Unmatched names are assumed 1M (since v2.1.323; earlier assumed 200K). Opus 4.6 / Sonnet 4.6 need a `[1m]` suffix.

### Troubleshooting
- "ChainedTokenCredential authentication failed" → configure Entra ID or set the API key.
- Repeated connection errors on first prompt → `ANTHROPIC_FOUNDRY_RESOURCE` is probably a placeholder/wrong name.

> ⚠️ **Source inconsistencies flagged:** The page says the `opus` alias defaults to Opus 5.5, yet its pinning example uses `claude-opus-4-8`. The RBAC role names appear run together in the fetched text ("Foundry UserCognitive Services User"), and several version thresholds (v2.1.287, v2.1.323, v2.1.332) are hard to reconcile. Some link text was missing from the capture.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Microsoft Foundry | Azure's platform for hosting AI models, including Claude | Microsoft's shop that rents out Claude |
| 2 | Foundry resource | The Azure container you create to host Claude deployments | Your own locker at the shop |
| 3 | Deployment | A named instance of a specific Claude model in your resource | A toy you've taken off the shelf and named |
| 4 | Deployment name | The label Claude Code uses as the model value | The name tag on the toy |
| 5 | Inference location setting | Per-deployment choice of Azure vs Anthropic infrastructure | Deciding which kitchen cooks your meal |
| 6 | `CLAUDE_CODE_USE_FOUNDRY` | Env var (`1`) switching Claude Code to Foundry | Flipping the switch to the Azure road |
| 7 | `ANTHROPIC_FOUNDRY_RESOURCE` | Resource name used to build the endpoint URL | Your house number |
| 8 | `ANTHROPIC_FOUNDRY_BASE_URL` | Full endpoint URL alternative to resource name | The whole address written out |
| 9 | `ANTHROPIC_FOUNDRY_API_KEY` | Static key copied from the portal | A house key |
| 10 | Microsoft Entra ID | Azure identity service; tokens via credential chain | Showing your ID badge instead of a key |
| 11 | Default credential chain | Azure SDK's ordered list of ways to find credentials | Checking every pocket for your badge |
| 12 | `az login` | Azure CLI sign-in that feeds the chain locally | Signing in at the front desk |
| 13 | `ANTHROPIC_FOUNDRY_AUTH_TOKEN` | Pre-fetched Entra bearer token; highest precedence | A visitor pass someone got for you |
| 14 | Auth precedence | Token > API key > default chain | Which pass the guard looks at first |
| 15 | `/logout` unavailable | Azure owns auth, so no Claude logout | You can't hand back a badge you don't hold |
| 16 | Model pinning | Fixing exact model versions per deployment | Always ordering the same exact flavor |
| 17 | Model aliases | `opus`, `sonnet`, `haiku` shortcuts | Nicknames for models |
| 18 | Fallback switch | Auto-downgrade when default isn't deployed ("Switched to …") | Getting vanilla when chocolate's sold out |
| 19 | `ANTHROPIC_DEFAULT_*_MODEL` | Map each alias to your deployment | Telling the nickname which real toy it means |
| 20 | Small/fast model | Model for background tasks; defaults to primary on Foundry | The helper that names your sessions |
| 21 | Prompt caching | Reuse of repeated prompt parts; on by default | Remembering what you already said |
| 22 | `ENABLE_PROMPT_CACHING_1H` | Requests 1-hour cache TTL at higher cost | Paying more to remember longer |
| 23 | No setup wizard | Foundry is configured only via env vars | No guided tour; follow the map yourself |
| 24 | `/status` | Shows active provider and resource | Asking "which road am I on?" |
| 25 | Foundry User role | RBAC role (formerly Azure AI User) for Entra access | Permission slip to use the locker |
| 26 | Cognitive Services User | Alternative RBAC role | A second kind of permission slip |
| 27 | 1M context window | Large context default for newer models | A giant notebook instead of a small one |
| 28 | `modelOverrides` | Settings map from model ID to custom deployment name | A dictionary for odd toy names |
| 29 | `CLAUDE_CODE_DISABLE_1M_CONTEXT` | Forces 200K window | Choosing the smaller notebook |
| 30 | `[1m]` suffix | Name suffix enabling 1M on older models | A sticker that says "big notebook please" |
| 31 | ChainedTokenCredential error | No credential found in the chain | Guard found no badge in any pocket |

## Frameworks and mental models

**1. Five-step setup**
```
Provision resource+deployments → Credentials → Enable env vars → Pin models → claude + /status
```

**2. Credential chooser**

| Situation | Method | Variable |
|---|---|---|
| Simple, personal | API key | `ANTHROPIC_FOUNDRY_API_KEY` |
| No stored secrets, Azure identity | Entra ID | none (use `az login`) |
| Host app already has token | Bearer token | `ANTHROPIC_FOUNDRY_AUTH_TOKEN` |

**3. Auth precedence ladder**
```
AUTH_TOKEN  (wins)
   ↓ if unset
API_KEY
   ↓ if unset
Azure default credential chain
```

**4. Model resolution**
```
alias "opus" → ANTHROPIC_DEFAULT_OPUS_MODEL set? ──yes──> your deployment
                         │ no
                         └─> built-in default → deployed? ─no─> fallback or failure
```

**5. Context window decision**

| Model / setup | Window |
|---|---|
| Newer models, name matches | 1M default |
| Name unmatched (≥ v2.1.323) | assumed 1M |
| Opus/Sonnet 4.6 | 1M only with `[1m]` |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` | 200K |

**6. Troubleshooting map**

| Symptom | Likely fix |
|---|---|
| ChainedTokenCredential failed | Set up Entra or API key |
| Connection errors on first prompt | Correct resource name |
| "Switched to …" message | Pin and deploy the model |

## Short quotes
1. "authentication is handled through Azure credentials" — *Configure Azure credentials* (why `/logout` is unavailable)
2. "select a specific model version rather than 'auto-update to latest.'" — *Pin model versions*
3. "Microsoft Foundry has no interactive setup wizard." — *Run Claude Code*
4. "cache writes with a 1-hour TTL are billed at a higher rate" — *Pin model versions*

## Q&A
1. **What turns on Foundry mode?** `CLAUDE_CODE_USE_FOUNDRY=1`.
2. **What are the two ways to point at your endpoint?** `ANTHROPIC_FOUNDRY_RESOURCE` (name only) or `ANTHROPIC_FOUNDRY_BASE_URL` (full URL).
3. **Name the three auth methods.** API key, Microsoft Entra ID via default credential chain, Entra bearer token.
4. **Which credential wins if several are set?** The auth token, then the API key, then the chain.
5. **How do you use Entra ID locally?** Leave key/token unset and run `az login`.
6. **Why can't you run `/logout`?** Azure credentials manage authentication.
7. **Why pin model versions?** Built-in defaults can lag or be undeployed, causing fallbacks or failures.
8. **What message signals a fallback?** One starting "Switched to <fallback> because <model> is not available".
9. **What model does Foundry use for background tasks by default?** The primary model, since Haiku may not be deployed.
10. **How do you get a 1-hour cache?** `ENABLE_PROMPT_CACHING_1H=1` (costs more).
11. **How do you verify setup?** `/status` shows Microsoft Foundry and your resource/base URL.
12. **What RBAC role is needed for Entra auth?** Foundry User (ex-Azure AI User) or Cognitive Services User.
13. **How does Claude Code know which model a deployment is?** From the deployment name, or via `modelOverrides`.
14. **How to keep 200K context?** `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`.
15. **Which models need `[1m]`?** Opus 4.6 and Sonnet 4.6.
16. **First-prompt connection errors usually mean?** A wrong or placeholder resource name.
17. **How do Desktop users get Foundry?** Admin config, or entering values in single-machine setup.

## Flashcards

| Front | Back |
|---|---|
| Enable Foundry | `CLAUDE_CODE_USE_FOUNDRY=1` |
| Resource var | `ANTHROPIC_FOUNDRY_RESOURCE` |
| Full URL var | `ANTHROPIC_FOUNDRY_BASE_URL` |
| URL shape | `https://{resource}.services.ai.azure.com/anthropic` |
| API key var | `ANTHROPIC_FOUNDRY_API_KEY` |
| Bearer token var | `ANTHROPIC_FOUNDRY_AUTH_TOKEN` |
| Top auth precedence | Auth token |
| Local Entra sign-in | `az login` |
| Unavailable command | `/logout` |
| Opus pin var | `ANTHROPIC_DEFAULT_OPUS_MODEL` |
| Haiku pin var purpose | Enables Haiku for background tasks |
| Fallback message prefix | "Switched to …" |
| 1h cache | `ENABLE_PROMPT_CACHING_1H=1` |
| Setup wizard? | None for Foundry |
| Verify provider | `/status` |
| RBAC role | Foundry User / Cognitive Services User |
| Old role name | Azure AI User |
| Map custom deployment names | `modelOverrides` in settings.json |
| Force 200K | `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` |
| Older models' 1M | `[1m]` suffix |
| ChainedTokenCredential error | Fix Entra or set API key |
| Azure CLI required? | Optional |
