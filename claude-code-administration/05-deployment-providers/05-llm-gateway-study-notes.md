# Other LLM Gateways — Study Notes

> **Source:** [Other LLM gateways – Claude Code Docs](https://code.claude.com/docs/en/llm-gateway)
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

### Scope and audiences
This is a hub page for using a **third-party gateway your organization already runs** (as opposed to Anthropic's own Claude apps gateway). It routes three audiences: developers connecting to an existing gateway, admins rolling one out, and operators configuring the gateway product (compatibility guide). Any gateway exposing a supported API format works. Anthropic does not endorse, maintain or audit these products, and routing Claude Code to non-Claude models is unsupported.

### What a gateway provides
One central place for: credentials (provider key stays server-side), usage tracking per developer/team, cost controls (budgets, rate limits), audit logging, and provider switching. Provider switching without touching developer machines only works if the gateway presents a single API format whatever the upstream; exposing a provider's native format ties clients to that provider. Trade-off: the gateway is now infrastructure you operate, and it must be kept current, since unforwarded new capabilities break features.

### Rolling out
1. Deploy the gateway with your provider credential.
2. Issue a gateway credential per developer (attribution; offboarding = revoke one credential).
3. Distribute base URL + credential via managed settings and secrets tooling — developers configure nothing. Without distribution, they self-configure.
4. Have each developer verify the config in Claude Code early.

**Lock to the gateway:** in managed settings, set `allowedProviders` to `["customEndpoint"]` and put the gateway's `ANTHROPIC_BASE_URL` in that file's `env` block. Claude Code then refuses other destinations (including Anthropic directly or personal proxies). For provider-specific endpoints like `ANTHROPIC_BEDROCK_BASE_URL`, the entry names which variable to pin. Needs v2.1.285+. With Desktop signed into claude.ai, a local Cowork session counts as `"anthropic"` — omit it and those sessions are refused; include it and direct-to-Anthropic sessions also pass.

### Subscriptions and gateways
When a gateway credential (e.g. via `apiKeyHelper`) is active, it replaces the claude.ai subscription login for those requests; subscription limits don't apply and usage is billed per token to the owner of the credential the gateway forwards (Console, Bedrock, Agent Platform, Foundry). Setting only `ANTHROPIC_BASE_URL` without a gateway credential does **not** replace the subscription — the saved login stays active, with its limits and billing. Gateways passing such traffic to Anthropic must forward `Authorization` and the OAuth capability in `anthropic-beta`.

### Dynamic workflows in gateway sessions
If an admin turns dynamic workflows off org-wide, developers can still run them in gateway sessions, because org policy isn't fetched with a custom base URL (`/status` shows "not fetched with a custom ANTHROPIC_BASE_URL"). The variable can come from a shell or even a repo's `.claude/settings.json`. Fixes in managed settings: `disableWorkflows: true`, or `allowedProviders: ["anthropic"]` to block gateways and cloud providers entirely (v2.1.285+). Set the key in every managed-settings source you use.

### Related pages
Gateway overview, Claude apps gateway, connect page, rollout checklist, gateway compatibility guide.

> ⚠️ **Source inconsistencies flagged:** The fetched text drops the key name before `["customEndpoint"]` (inferred as `allowedProviders` from context), and the subscriptions section starts with "While a apiKeyHelper is active" with words missing. Verify against the live page.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | LLM gateway | Proxy service between Claude Code and the model provider | A front desk all calls go through |
| 2 | Third-party gateway | A gateway product your org runs, not Anthropic's | A front desk you hired yourself |
| 3 | Claude apps gateway | Anthropic's self-hosted gateway with SSO and OTLP | Anthropic's own front desk kit |
| 4 | Supported API format | The request format a gateway must expose | Speaking the language Claude Code knows |
| 5 | No endorsement | Anthropic doesn't maintain/audit third-party gateways | You're on your own with that desk |
| 6 | Non-Claude models | Unsupported via any gateway | Can't swap the chef for a different one |
| 7 | Server-side credential | Provider key held only by the gateway | The master key stays in the office safe |
| 8 | Gateway credential | Per-developer key for the gateway | Each worker's own badge |
| 9 | Usage tracking | Attribution of usage by dev/team | A sign-in sheet for who used what |
| 10 | Cost controls | Budgets and rate limits at the gateway | An allowance limit |
| 11 | Audit logging | Logging every request for compliance | A diary of every call |
| 12 | Provider switching | Changing upstream in gateway config only | Changing suppliers without telling customers |
| 13 | Single API format | Same client format regardless of upstream | One plug fits every socket |
| 14 | Operational burden | Gateway must be maintained and updated | Someone has to keep the desk staffed |
| 15 | Feature pass-through | Forwarding new Claude Code capabilities | Passing along every new kind of message |
| 16 | Managed settings file | Admin-distributed config with top precedence | Rules from the principal's office |
| 17 | Secrets tooling | Systems that distribute credentials securely | A locked mailbox for keys |
| 18 | `ANTHROPIC_BASE_URL` | Variable pointing Claude Code at the gateway | The address of the front desk |
| 19 | `allowedProviders` | Managed key listing permitted destinations | A list of approved roads |
| 20 | `"customEndpoint"` | Value permitting only the pinned gateway URL | "Only this one front desk" |
| 21 | `"anthropic"` | Value permitting direct Anthropic (and Cowork) | "Straight to the source is OK" |
| 22 | `ANTHROPIC_BEDROCK_BASE_URL` | Provider-specific endpoint variable that can be pinned | A road sign just for the Bedrock route |
| 23 | Cowork session | Desktop session that counts as `anthropic` | A Desktop worker that uses the main road |
| 24 | `apiKeyHelper` | Script providing a credential dynamically | A helper that fetches the badge for you |
| 25 | Per-token billing | Charges to the credential owner, not subscription | Paying per bite rather than a buffet pass |
| 26 | Subscription login | claude.ai login with its own limits | Your buffet pass |
| 27 | `anthropic-beta` header | Carries OAuth capability; must be forwarded | A special note the desk must pass along |
| 28 | Dynamic workflows | Feature admins can disable org-wide | A power tool admins can lock away |
| 29 | Policy not fetched | Org policy skipped with custom base URL | The rulebook doesn't arrive at the side door |
| 30 | `disableWorkflows` | Managed key keeping workflows off | Lock on the power tool |

## Frameworks and mental models

**1. Request path**
```
Developer (gateway credential) → Gateway (provider key, logs, budgets) → Provider (Anthropic / Bedrock / Agent Platform / Foundry)
```

**2. Benefits vs costs**

| You gain | You pay |
|---|---|
| Central credentials, tracking, budgets, audit | Run and patch the gateway |
| Provider switching (if single format) | Keep forwarding new features |

**3. Four-step rollout**
```
Deploy+provider key → Per-dev credentials → Distribute via managed settings → Devs verify
```

**4. Who pays?**

| Config | Active credential | Billing |
|---|---|---|
| Gateway credential (e.g. apiKeyHelper) | Gateway key | Per token to forwarded account |
| Only `ANTHROPIC_BASE_URL` | claude.ai login | Subscription limits apply |

**5. Lockdown options (managed settings)**

| Goal | Setting |
|---|---|
| Gateway only | `allowedProviders: ["customEndpoint"]` + `env.ANTHROPIC_BASE_URL` |
| No gateways/cloud | `allowedProviders: ["anthropic"]` |
| Workflows off everywhere | `disableWorkflows: true` |

## Short quotes
1. "the gateway becomes infrastructure your organization operates" — *What a gateway provides*
2. "offboarding revokes one credential" — *Roll out a gateway*
3. "Setting only that variable, without a gateway credential, doesn't replace the subscription." — *Subscriptions and gateways*

## Q&A
1. **What gateways work with Claude Code?** Any that expose a supported API format.
2. **Does Anthropic support non-Claude models via gateways?** No.
3. **List five gateway benefits.** Central credentials, usage tracking, cost controls, audit logging, provider switching.
4. **When does provider switching avoid touching dev machines?** When the gateway exposes one format regardless of upstream.
5. **Main downside?** You must operate and update the gateway so new features keep working.
6. **Why per-developer credentials?** Usage attribution and single-credential offboarding.
7. **How do devs avoid manual setup?** Managed settings plus secrets tooling distribute URL and credential.
8. **How do you force all traffic through the gateway?** `allowedProviders: ["customEndpoint"]` with the URL in the managed `env` block.
9. **Minimum version for allowedProviders?** v2.1.285.
10. **What happens to Cowork sessions if `anthropic` isn't allowed?** They're refused.
11. **Does `ANTHROPIC_BASE_URL` alone bypass subscription limits?** No; the saved login stays active.
12. **What headers must a gateway forward to Anthropic for subscription traffic?** `Authorization` and the OAuth capability in `anthropic-beta`.
13. **Why can workflows run in gateway sessions despite being disabled?** Org policy isn't fetched with a custom base URL.
14. **Two fixes?** `disableWorkflows: true` or `allowedProviders: ["anthropic"]`.
15. **Where might a rogue base URL come from?** A shell export or a repo's `.claude/settings.json`.
16. **Multiple managed sources?** Set the same key in each.

## Flashcards

| Front | Back |
|---|---|
| Gateway pointer var | `ANTHROPIC_BASE_URL` |
| Gateway-only value | `["customEndpoint"]` |
| Block gateways value | `["anthropic"]` |
| Key for allowed destinations | `allowedProviders` |
| Min version | v2.1.285 |
| Workflow kill switch | `disableWorkflows: true` |
| Provider key lives | Server-side in the gateway |
| Offboarding | Revoke one credential |
| Dynamic credential helper | `apiKeyHelper` |
| Gateway credential billing | Per token to forwarded account |
| Base URL alone | Subscription still applies |
| Must forward | `Authorization`, `anthropic-beta` |
| /status policy line in gateway | "not fetched with a custom ANTHROPIC_BASE_URL" |
| Cowork counts as | `"anthropic"` |
| Anthropic's gateway | Claude apps gateway |
| Third-party gateway support | Not endorsed or audited |
| Non-Claude models | Unsupported |
| Rollout step 4 | Developers verify config |
| Provider-specific URL example | `ANTHROPIC_BEDROCK_BASE_URL` |
