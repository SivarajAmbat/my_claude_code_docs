# Claude Code on Amazon Bedrock — Study Notes

> **Source:** [Claude Code on Amazon Bedrock – Claude Code Docs](https://code.claude.com/docs/en/amazon-bedrock)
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

### Scope and prerequisites
This page covers the CLI and IDE extensions. For the Desktop Code tab, either your admin configures the app or you follow the single-machine setup. Prerequisites: an AWS account with Bedrock enabled, access to Claude models, IAM permissions, and optionally the AWS CLI.

### Sign in with the wizard
1. In the Bedrock console Model catalog, pick an Anthropic model and submit the use-case form. Access is granted right away.
2. Run `claude` → "3rd-party platform" → Amazon Bedrock. If you're already signed in, type `/setup-bedrock` in full. It stays hidden in the menu until `CLAUDE_CODE_USE_BEDROCK=1` is set.
3. Pick an auth method (a `~/.aws` profile, a Bedrock API key, an access key and secret, or existing environment credentials), then a region. The wizard checks which models you can invoke and lets you pin them.
4. The wizard saves to the `env` block of `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`). Run `/setup-bedrock` again any time to make changes.

### Manual setup (CI or scripted rollouts)
**1. Use-case details:** once per AWS account. With AWS Organizations, the management account can call `PutUseCaseForModelAccess` (needs `bedrock:PutUseCaseForModelAccess`), and child accounts inherit the approval.

**2. Credentials:** Claude Code uses the default AWS SDK credential chain, so EC2 instance profiles and ECS task roles just work. AWS discourages long-lived IAM user keys. The options are:
- `aws configure` → stores a key in `~/.aws/credentials`
- Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and, for temporary credentials only, `AWS_SESSION_TOKEN`
- SSO: `aws sso login --profile=…` plus `AWS_PROFILE`. The profile's `sso_region` can differ from the Bedrock region.
- `aws login` (AWS CLI 2.32.0 or later): console credentials, valid up to 12 hours
- Bedrock API key in `AWS_BEARER_TOKEN_BEDROCK`. Short-term keys last up to 12 hours and suit production. Long-term keys are for exploration only.

**Caching:** resolved credentials are kept in memory until 5 minutes before they expire, or for 1 hour if they have no expiry. A credential error clears the cache. Bedrock API keys are not cached. `CLAUDE_CODE_SKIP_AWS_CRED_CACHE=1` resolves credentials on every request. Resolution times out after 60 seconds, and a separate setting can raise that limit for slow MFA or SSO wrappers.

**Advanced refresh:**
- `awsAuthRefresh`: runs only when credentials look expired. Claude Code first confirms with STS `GetCallerIdentity`, sent through the proxy since v2.1.239. You see its output, but it can't take interactive input. Use it for commands that change `.aws`, such as `aws sso login`.
- `awsCredentialExport`: runs at session start and on every reload. Its output is hidden. It must print credentials as JSON (`Credentials.AccessKeyId/SecretAccessKey/SessionToken/Expiration`), or the flat output of `aws configure export-credentials --format process`. Use it for cross-account credentials when you can't touch `.aws`.

**3. Configure:** `CLAUDE_CODE_USE_BEDROCK=1`, plus `AWS_REGION` if needed. Optional: `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` and `ANTHROPIC_BEDROCK_BASE_URL`. Region lookup order: `AWS_REGION` → `AWS_DEFAULT_REGION` → the profile region (credentials file, then config file) → `us-east-1`. Values that don't look like a region name are ignored. `/logout` doesn't apply, and WebSearch isn't available.

**4. Pin model versions:** without pins, aliases use the built-in defaults (opus → Opus 5.5, sonnet → Sonnet 4.5, haiku → Haiku 4.5). Pin them with `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU}_MODEL` using IDs such as `us.anthropic.claude-sonnet-4-6`. GovCloud uses `us-gov.`. `ANTHROPIC_BEDROCK_REGION_PREFIX` keeps the defaults but changes the preferred prefix. Background tasks normally use the small/fast model, but on the Invoke API that's Sonnet, because Haiku may not be enabled. Unpinned sessions are billed at the Opus rate. Other options: `ANTHROPIC_MODEL` (an inference profile ID or an application profile ARN), `DISABLE_PROMPT_CACHING=1`, and `ENABLE_PROMPT_CACHING_1H=1` (costs more).

### modelOverrides
This setting maps each Anthropic model version to its own application inference profile ARN, so users can switch versions in `/model` and still go through org profiles. Since v2.1.200 it also applies to `--model` and `ANTHROPIC_MODEL`.

### Startup checks and fallbacks
- At startup, Claude Code checks that the models are accessible. If you pinned an older model and a newer one is available, it offers to update the pin. If you decline, it remembers until the next default change. Managed-settings pins and ARN pins are skipped (fully fixed in v2.1.314).
- If the default isn't available and nothing is pinned, it falls back to earlier versions, then from Opus to Sonnet, for this session only.
- Starting on a specific version with `--model` counts as a pin. Aliases and ARNs don't.
- Refusals are remembered for up to a day and rechecked after 10 minutes. `CLAUDE_CODE_SKIP_MODEL_ACCESS_MEMORY=1` turns this off.
- `availableModels` + `enforceAvailableModels: true` (v2.1.287 or later) limits the checks to your allowlist. Write the entries as prefixed profile IDs.
- If a model is disabled mid-session, Claude Code shows "Switched to <fallback>…". Pinned, ARN, or explicitly chosen models fail instead.

### Cross-region prefixes
`us-gov-*`→`us-gov.`, `us-*`→`us.`, `eu-*`→`eu.`, `ap-*`→`apac.`, everything else→`global.`. With profile discovery, the order is: a profile with your preferred prefix → any matching profile → the built-in ID with the prefix. Without discovery, a wrong prefix gives a 400 error. In GovCloud the prefix is always `us-gov.`, and invalid values fall back to the region default.

### IAM
Allow `bedrock:InvokeModel`, `InvokeModelWithResponseStream`, `ListInferenceProfiles` and `GetInferenceProfile` on inference-profile, application-inference-profile and foundation-model resources. Also allow `aws-marketplace:ViewSubscriptions`/`Subscribe` with the condition that they're called via Bedrock. If `GetInferenceProfile` is missing, each new model costs an extra retry round-trip. A dedicated AWS account makes cost tracking easier.

### 1M context, service tiers, Guardrails
- The 1M window is the default for Fable, Sonnet 5+ and Opus 4.7+, and for Haiku 5.5 on Invoke. Opus/Sonnet 4.6 need the `[1m]` variant. You can choose to keep 200K instead.
- `ANTHROPIC_BEDROCK_SERVICE_TIER=priority` (or another tier) is sent as the `X-Amzn-Bedrock-Service-Tier` header.
- Guardrails: publish a guardrail version (enable cross-region if you use it), then pass headers through `ANTHROPIC_CUSTOM_HEADERS` (`X-Amzn-Bedrock-GuardrailIdentifier`, `…GuardrailVersion`). If a response is blocked, the partial text stays and the guardrail's blocked message is added at the end.

### Mantle endpoint
Mantle is a Bedrock endpoint that speaks the native Anthropic API. It has its own IAM actions: `bedrock-mantle:CreateInference` and `bedrock-mantle:CountTokens`. Turn it on with `CLAUDE_CODE_USE_MANTLE=1` plus a region. Override the URL with `ANTHROPIC_BEDROCK_MANTLE_BASE_URL`. `/status` shows "Amazon Bedrock (Mantle)". Model IDs look like `anthropic.claude-haiku-4-5`, with no version suffix. Set both `USE_BEDROCK` and `USE_MANTLE` to route by ID format, and list Mantle IDs in `availableModels` so they show in the picker. Listing them hides bare aliases unless you list those too. Behind a gateway that adds credentials, set `CLAUDE_CODE_SKIP_MANTLE_AUTH=1`.

### Troubleshooting
- **SSO tabs keep opening:** remove `awsAuthRefresh` and run `aws sso login` manually. VPNs and TLS inspection can break the browser flow.
- **TLS-inspecting proxy certificates:** the OS trust store and `NODE_EXTRA_CA_CERTS` are honored for AWS calls. Upgrade to v2.1.261 or later.
- **Region issues:** run `aws bedrock list-inference-profiles --region …` and switch region. "On-demand throughput isn't supported" means you need an inference profile ID.
- **Streaming errors:** the gateway must keep `Content-Type: application/vnd.amazon.eventstream`. Rewriting it to `text/event-stream` causes an error. Better: connect as an Anthropic-format gateway with `ANTHROPIC_BASE_URL`.
- **`/context` shows 0 tokens:** upgrade to v2.1.196 or later.
- **Mantle 403:** if an action is named, grant it. If not, your account lacks model access. A 400 naming the model means the ID isn't served on Mantle.

> ⚠️ **Source inconsistencies:** the defaults look odd. The opus alias goes to Opus 5.5 but the sonnet alias goes to Sonnet 4.5, while the example pins use the *older* Opus 4.8 and Sonnet 4.6. One sentence says "`$CLAUDE_CONFIG_DIR/settings.json` is set", which seems to be missing an "if". Some variable names, such as the timeout and the 200K opt-out, didn't come through in the fetched text. Version numbers are as published on the capture date.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | `CLAUDE_CODE_USE_BEDROCK` | Env flag that routes Claude Code to Bedrock | Flipping the switch to the AWS kitchen |
| 2 | `/setup-bedrock` | Wizard for credentials, region and pins | A helper who fills in the forms |
| 3 | Use-case form | One-time per-account request for Anthropic model access | Asking permission once |
| 4 | `PutUseCaseForModelAccess` | Org-level API that submits for child accounts | A parent signs for all the kids |
| 5 | Default credential chain | AWS SDK's ordered credential lookup | Checking every pocket for the key |
| 6 | SSO profile | Temporary credentials through IAM Identity Center | A day pass from the front desk |
| 7 | `aws login` | Console-credential sign-in, up to 12 hours | Logging in with your website password |
| 8 | `AWS_BEARER_TOKEN_BEDROCK` | Bedrock-only API key | A key that opens only one door |
| 9 | Credential cache | Kept until 5 min before expiry, or 1 hour | Holding the key until it's about to melt |
| 10 | `awsAuthRefresh` | Command run when credentials expire | Fetching a new key when the old one stops working |
| 11 | `awsCredentialExport` | Command that prints JSON credentials at every load | A machine that hands you a key every time |
| 12 | Region resolution | `AWS_REGION` → `AWS_DEFAULT_REGION` → profile → us-east-1 | Which town to drive to |
| 13 | Model pinning | `ANTHROPIC_DEFAULT_*_MODEL` set to exact IDs | Always ordering the same flavor |
| 14 | Inference profile | Bedrock routing ID such as `us.anthropic…` | A delivery route for the model |
| 15 | Application inference profile ARN | Org-owned profile for tracking and control | Your company's own delivery truck |
| 16 | `ANTHROPIC_BEDROCK_REGION_PREFIX` | Preferred prefix for the built-in defaults | Picking which highway to try first |
| 17 | Small/fast model | Model for background tasks such as titles | The helper who does the small chores |
| 18 | `modelOverrides` | Version → ARN map for the `/model` picker | Labels saying which truck each flavor uses |
| 19 | Startup model check | Checks access at launch and offers pin updates | Checking the fridge before cooking |
| 20 | Session fallback | Moves to an earlier or lower model if the default is missing | Using vanilla when chocolate's gone |
| 21 | Remembered refusal | Caches "no access" for up to a day | Remembering the shop was closed |
| 22 | `enforceAvailableModels` | Limits checks and fallbacks to the allowlist | Only flavors on the approved menu |
| 23 | Cross-region prefix | `us.`/`eu.`/`apac.`/`global.`/`us-gov.` | Area codes for routes |
| 24 | IAM policy | Bedrock invoke, profile and marketplace actions | The permission slip |
| 25 | 1M context | Large window, default on newer models | A giant notebook |
| 26 | Service tier | `X-Amzn-Bedrock-Service-Tier` header, e.g. priority | Paying for the fast lane |
| 27 | Guardrails | Bedrock content filters passed through headers | A filter that blocks bad words |
| 28 | Mantle | Bedrock endpoint with the native Anthropic API | The same kitchen with a different menu language |
| 29 | `bedrock-mantle:CreateInference` | IAM action needed for Mantle | A separate permission slip for Mantle |
| 30 | `CLAUDE_CODE_SKIP_MANTLE_AUTH` | Skip client signing behind a gateway | Letting the doorman show the badge |
| 31 | Event-stream Content-Type | `application/vnd.amazon.eventstream` must be kept | Don't relabel the box |
| 32 | `/status` | Shows provider, region and source | "Where am I connected?" |

## Frameworks and mental models

**1. Setup path**
```
Need CI/scripted?  ── no ──> claude → 3rd-party platform → Bedrock wizard
        │ yes
        └─> Use-case form → credentials → CLAUDE_CODE_USE_BEDROCK=1 → pin models → IAM
```

**2. Choose a credential method**

| Situation | Method |
|---|---|
| Running on EC2/ECS | Nothing to do (chain) |
| IAM Identity Center | `aws sso login` + `AWS_PROFILE` |
| Root/IAM user/federated | `aws login` |
| Bedrock-only token | `AWS_BEARER_TOKEN_BEDROCK` |
| Quick test | `aws configure` / exported keys |

**3. Refresh vs export**

| | `awsAuthRefresh` | `awsCredentialExport` |
|---|---|---|
| When it runs | Only on expiry | At start and every reload |
| Output | Shown | Hidden |
| Use for | Changing `.aws` (SSO) | Returning credentials directly |

**4. Model resolution with discovery:** preferred-prefix profile → any matching profile → built-in ID + prefix.

**5. Region → prefix:** us-gov-* → us-gov. · us-* → us. · eu-* → eu. · ap-* → apac. · other → global.

**6. Invoke API vs Mantle**

| | Invoke API | Mantle |
|---|---|---|
| Flag | `CLAUDE_CODE_USE_BEDROCK` | `CLAUDE_CODE_USE_MANTLE` |
| API shape | Bedrock Invoke | Native Anthropic |
| IAM | `bedrock:*` | `bedrock-mantle:*` |
| Model ID | `us.anthropic.claude-…` | `anthropic.claude-…` |

**7. Error triage:** SSO loop → drop `awsAuthRefresh` · cert error → upgrade/CA bundle · on-demand error → use a profile ID · content-type error → fix the gateway · Mantle 403 → IAM or account access · Mantle 400 → wrong ID.

## Short quotes
1. "Access is granted immediately after submission." — *Sign in with Bedrock*
2. "if you don't pin a primary model, you're billed at the Opus rate" — *Pin model versions*
3. "The preferred prefix is a preference, not a guarantee" — *Cross-region inference profile prefixes*
4. "Create a dedicated AWS account for Claude Code to simplify cost tracking and access control." — *IAM configuration*
5. "A gateway that converts the stream to server-sent events is no longer serving the Amazon Bedrock API." — *Streaming errors*

## Q&A
1. **How do you open the wizard when already signed in?** Type `/setup-bedrock` in full.
2. **Where does the wizard save its settings?** In the `env` block of `~/.claude/settings.json`.
3. **How often is the use-case form needed?** Once per AWS account. Orgs can use `PutUseCaseForModelAccess`.
4. **When is `AWS_SESSION_TOKEN` needed?** Only with temporary credentials.
5. **How long is an `aws login` session valid?** Up to 12 hours.
6. **Which credential method isn't cached?** The Bedrock API key.
7. **Refresh vs export, in one line?** Refresh runs on expiry with visible output. Export runs every load with hidden JSON output.
8. **What is the region fallback order?** `AWS_REGION`, `AWS_DEFAULT_REGION`, profile, then `us-east-1`.
9. **Which features are unavailable on Bedrock?** `/logout` and WebSearch.
10. **Why pin models?** Defaults may lag or be unavailable, and unpinned sessions bill at the Opus rate.
11. **What model handles background tasks on Invoke?** The default Sonnet, unless you pick a primary model or set Haiku.
12. **Why use `modelOverrides`?** To map several versions to separate application profile ARNs.
13. **Which pins skip the startup check?** Managed-settings pins and ARN pins.
14. **How do you stop remembered refusals?** `CLAUDE_CODE_SKIP_MODEL_ACCESS_MEMORY=1`.
15. **Which prefix is used in GovCloud?** Always `us-gov.`.
16. **What does missing `GetInferenceProfile` cost you?** An extra retry for each new model.
17. **How are Guardrails applied?** Through `ANTHROPIC_CUSTOM_HEADERS` with the identifier and version headers.
18. **How do you use Mantle and Invoke together?** Set both `USE` flags. Routing follows the ID format.
19. **What does a Mantle 400 naming the model mean?** That ID isn't served on Mantle.
20. **What breaks streaming through a gateway?** Rewriting the event-stream `Content-Type`.

## Flashcards

| Front | Back |
|---|---|
| Enable Bedrock | `CLAUDE_CODE_USE_BEDROCK=1` |
| Wizard command | `/setup-bedrock` |
| Bedrock API key var | `AWS_BEARER_TOKEN_BEDROCK` |
| SSO sign-in | `aws sso login --profile=NAME` |
| `aws login` min CLI | 2.32.0 |
| Cred cache lifetime | Until 5 min before expiry / 1 h |
| Skip cred cache | `CLAUDE_CODE_SKIP_AWS_CRED_CACHE=1` |
| Resolve timeout | 60 seconds |
| Default region fallback | `us-east-1` |
| Custom endpoint | `ANTHROPIC_BEDROCK_BASE_URL` |
| Haiku region override | `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` |
| Prefix preference | `ANTHROPIC_BEDROCK_REGION_PREFIX` |
| ap-* prefix | `apac.` |
| 1-hour cache | `ENABLE_PROMPT_CACHING_1H=1` |
| Disable caching | `DISABLE_PROMPT_CACHING=1` |
| Allowlist enforcement | `enforceAvailableModels: true` (v2.1.287+) |
| Service tier var | `ANTHROPIC_BEDROCK_SERVICE_TIER` |
| Guardrail header | `X-Amzn-Bedrock-GuardrailIdentifier` |
| Enable Mantle | `CLAUDE_CODE_USE_MANTLE=1` |
| Mantle URL override | `ANTHROPIC_BEDROCK_MANTLE_BASE_URL` |
| Mantle IAM action | `bedrock-mantle:CreateInference` |
| Mantle model ID form | `anthropic.claude-haiku-4-5` |
| Stream content type | `application/vnd.amazon.eventstream` |
| `/context` zero fix | v2.1.196+ |
| Check profiles | `aws bedrock list-inference-profiles` |
