# Enterprise Deployment Overview (Third-Party Integrations) — Study Notes

> **Source:** [Enterprise deployment overview – Claude Code Docs](https://code.claude.com/docs/en/third-party-integrations)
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

### Purpose
Organizations can run Claude Code through Anthropic directly or through a cloud provider. This page helps you pick one. The options differ in **where model inference runs**. Running Claude Code itself on your own compute is covered on a different page.

### Compare deployment options
- **Claude for Teams / Enterprise (recommended for most):** one subscription covers Claude Code and Claude on the web. Billing is central and there's no infrastructure to set up. *Teams* is self-service, with SSO, admin tools and managed settings, and suits small teams. *Enterprise* adds domain capture, role-based permissions and the compliance API.
- **Anthropic Console:** for individual developers. Pay as you go (PAYG). You sign in with an API key or a Console login.
- **Amazon Bedrock:** AWS-native. PAYG through AWS, API key or AWS credentials, Cost Explorer, IAM and CloudTrail.
- **Claude Platform on AWS:** billed through AWS Marketplace, with Claude API features.
- **Google Cloud's Agent Platform (formerly Vertex AI):** GCP-native. GCP credentials, GCP Billing, IAM roles and Cloud Audit Logs.
- **Microsoft Foundry:** Azure-native. API key or Entra ID, Azure Cost Management, RBAC and Azure Monitor.
- Every option turns on prompt caching by default. Only Teams/Enterprise includes Claude on the web.
- Other setup routes: the **Claude apps gateway** (a self-hosted gateway that adds IdP sign-in in front of the cloud providers or the Anthropic API) and **Claude Models on Google Cloud (Anthropic managed)**.
- For Bedrock and Vertex, you can run `claude` and pick "3rd-party platform" to start a setup wizard.

### Proxies and gateways
You can use these two together:
- **Corporate proxy:** sends traffic through an HTTP(S) proxy for monitoring or policy. Set `HTTPS_PROXY` / `HTTP_PROXY`.
- **LLM gateway:** sits between Claude Code and the provider and handles auth, routing, usage tracking, rate limits and budgets. Set `ANTHROPIC_BASE_URL`, `ANTHROPIC_BEDROCK_BASE_URL`, `ANTHROPIC_AWS_BASE_URL`, `ANTHROPIC_VERTEX_BASE_URL` or `ANTHROPIC_FOUNDRY_BASE_URL`.
- `/status` shows the provider, base URL and proxy that the current session is using.
- Customer-managed encryption keys (CMEK) don't cover Claude Code's operational telemetry when traffic goes through a gateway or a custom base URL. To turn telemetry off for everyone, push `DISABLE_TELEMETRY` through managed settings.

### Best practices
- **Documentation and memory:** put CLAUDE.md files at several levels.
- **Simplify deployment:** a "one click" install helps adoption.
- **Guided start:** begin with codebase Q&A and small fixes, ask for plans first, give feedback, then allow more autonomy over time.
- **Pin model versions** on cloud providers with `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL` (and a Fable equivalent). Without pins, aliases use the built-in defaults, which may lag the newest release or not be enabled in your account.
- **Security policies:** use managed permissions. A managed setting can limit which providers a machine may use (for example, `["bedrock"]`; also add `"mantle"` if Mantle is used). This needs v2.1.285 or later. A Desktop Cowork session signed in to claude.ai counts as `"anthropic"`, so if you leave that out, those sessions are refused.
- **MCP:** have a central team configure MCP servers and commit `.mcp.json` to the repo.

### Next steps
Roll out the install and authentication → add a shared CLAUDE.md → set permissions.

> ⚠️ **Source inconsistencies:** in the fetched text the model-pinning variables run together with no separators ("ANTHROPIC_DEFAULT_FABLE_MODELANTHROPIC_DEFAULT_OPUS_MODEL…"), which looks like a rendering glitch. The name of the provider-allowlist setting is also missing from the text. The Google option uses three names: "Agent Platform", "Vertex AI" and "Google Vertex AI" at the login prompt.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Deployment option | Where model inference runs and how it's billed | Which kitchen cooks your food |
| 2 | Claude for Teams | Self-service subscription with SSO and admin tools | A family pass |
| 3 | Claude for Enterprise | Adds domain capture, RBAC and the compliance API | The big-company pass with guards |
| 4 | Anthropic Console | PAYG API access for individuals | Paying per snack |
| 5 | Amazon Bedrock | Claude served through AWS | Getting Claude from the AWS shop |
| 6 | Claude Platform on AWS | AWS Marketplace billing with Claude API features | Anthropic's shop inside the AWS mall |
| 7 | Agent Platform (Vertex AI) | Claude through Google Cloud | Getting Claude from Google's shop |
| 8 | Microsoft Foundry | Claude through Azure | Getting Claude from Microsoft's shop |
| 9 | PAYG | Pay-as-you-go billing | Pay only for what you eat |
| 10 | Prompt caching | Reusing prompt prefixes; on by default everywhere | Remembering the start of a story |
| 11 | Claude apps gateway | Self-hosted gateway that adds IdP sign-in | A doorman who checks badges |
| 12 | Setup wizard | "3rd-party platform" at login for Bedrock/Vertex | A guided tour that sets things up |
| 13 | Corporate proxy | HTTP(S) relay for outbound traffic | A checkpoint every car passes |
| 14 | `HTTPS_PROXY` | Env var that sets the proxy | The address of the checkpoint |
| 15 | LLM gateway | Middle service for auth, routing and budgets | A traffic cop for AI requests |
| 16 | `ANTHROPIC_BASE_URL` | Gateway URL for the Anthropic API | A new road to Claude |
| 17 | Provider base URLs | `ANTHROPIC_BEDROCK/AWS/VERTEX/FOUNDRY_BASE_URL` | Roads to each cloud shop |
| 18 | `/status` | Shows the active provider, URL and proxy | "Where am I connected?" |
| 19 | CMEK | Customer-managed encryption keys; skips gateway telemetry | Your own lock that doesn't fit every door |
| 20 | `DISABLE_TELEMETRY` | Turns off telemetry, via managed settings | Switching off the tracker |
| 21 | CLAUDE.md levels | Memory files at org, project and user levels | Notes on several fridges |
| 22 | One-click install | Easy internal installer | One button to get started |
| 23 | Guided usage | Start small, plan first, give feedback | Training wheels first |
| 24 | Model pinning | Fixing alias → model version | Always ordering the same flavor |
| 25 | Managed permissions | Admin-enforced allow/deny rules | House rules nobody can change |
| 26 | Provider allowlist | Managed list of allowed providers, e.g. `["bedrock"]` | Only these shops are allowed |
| 27 | `"anthropic"` entry | Covers direct and Cowork Desktop sessions | The home kitchen counts too |
| 28 | `.mcp.json` | Shared MCP server config in the repo | A shared toy box everyone can open |

## Frameworks and mental models

**1. Pick a deployment**

| Situation | Choose |
|---|---|
| Most orgs, want web + code, no infra | Teams / Enterprise |
| Solo developer | Console |
| Everything on AWS | Bedrock (or Claude Platform on AWS for Marketplace billing) |
| Everything on GCP | Agent Platform / Vertex |
| Everything on Azure | Foundry |

**2. Cost-tracking map:** Teams/Console → usage dashboard · AWS → Cost Explorer · GCP → Billing · Azure → Cost Management.

**3. Audit/governance map:** Teams/Ent → SSO + monitoring · AWS → IAM + CloudTrail · GCP → IAM + Audit Logs · Azure → RBAC + Monitor.

**4. Network layers**
```
Claude Code ─> [Corporate proxy: HTTPS_PROXY] ─> [LLM gateway: *_BASE_URL] ─> Provider
                      (security)                     (auth/budgets)
```

**5. Rollout ladder:** Pick option → one-click install → CLAUDE.md → permissions + provider allowlist → pin models → shared MCP → guided usage.

**6. Pin vs don't pin**

| Choice | Effect |
|---|---|
| Pinned | You decide when users move to a new model |
| Unpinned | Built-in default, which may lag or be unavailable |

## Short quotes
1. "For most organizations, Claude for Teams or Claude for Enterprise provides the best experience." — *Compare deployment options*
2. "creating a 'one click' way to install Claude Code is key to growing adoption" — *Simplify deployment*
3. "Pinning lets you control when your users move to a new model." — *Pin model versions*

## Q&A
1. **Which option is recommended for most orgs?** Claude for Teams or Enterprise.
2. **What does Enterprise add over Teams?** Domain capture, role-based permissions and compliance API access.
3. **Which option includes Claude on the web?** Only Teams/Enterprise.
4. **Who is the Console best for?** Individual developers.
5. **What is Claude Platform on AWS for?** AWS Marketplace billing with Claude API features.
6. **Is prompt caching on by default?** Yes, for every option.
7. **How do you launch a Bedrock/Vertex setup wizard?** Run `claude` and choose "3rd-party platform".
8. **Proxy vs gateway?** A proxy relays traffic for security. A gateway handles auth, routing and budgets.
9. **Which variable sets a Vertex gateway?** `ANTHROPIC_VERTEX_BASE_URL`.
10. **How do you check the active provider?** `/status`.
11. **Does CMEK cover telemetry through a gateway?** No. Disable it with `DISABLE_TELEMETRY` in managed settings.
12. **Why pin models?** Unpinned defaults can lag or be missing in your account.
13. **How do you allow only Bedrock?** Set the managed provider list to `["bedrock"]` (add `"mantle"` if needed), on v2.1.285 or later.
14. **What happens to Cowork sessions if `"anthropic"` is left out?** They are refused.
15. **How do you share MCP across a team?** Commit `.mcp.json` to the repo.
16. **What tasks are good for new users?** Codebase Q&A, small bug fixes and plan-first requests.

## Flashcards

| Front | Back |
|---|---|
| Recommended option | Teams / Enterprise |
| Teams extras | SSO, admin tools, managed settings |
| Enterprise extras | Domain capture, RBAC, compliance API |
| Console billing | PAYG |
| AWS audit | CloudTrail |
| GCP audit | Cloud Audit Logs |
| Azure auth | API key or Entra ID |
| Proxy env vars | `HTTPS_PROXY`, `HTTP_PROXY` |
| Anthropic gateway var | `ANTHROPIC_BASE_URL` |
| Bedrock gateway var | `ANTHROPIC_BEDROCK_BASE_URL` |
| Foundry gateway var | `ANTHROPIC_FOUNDRY_BASE_URL` |
| Check connection | `/status` |
| Kill telemetry org-wide | `DISABLE_TELEMETRY` via managed settings |
| Pin Opus | `ANTHROPIC_DEFAULT_OPUS_MODEL` |
| Pin Haiku | `ANTHROPIC_DEFAULT_HAIKU_MODEL` |
| Provider allowlist min version | v2.1.285 |
| Cowork Desktop counts as | `"anthropic"` |
| Shared MCP file | `.mcp.json` |
| Self-hosted IdP front door | Claude apps gateway |
