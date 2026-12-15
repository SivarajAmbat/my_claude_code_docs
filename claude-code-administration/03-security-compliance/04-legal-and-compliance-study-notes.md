# Legal and Compliance — Study Notes

> **Source:** [Legal and compliance – Claude Code Docs](https://code.claude.com/docs/en/legal-and-compliance)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page, and not legal advice. Read the source and the actual agreements for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### License
Which terms apply depends on the plan:
- **Commercial Terms of Service:** Team, Enterprise and Claude API users.
- **Consumer Terms of Service:** Free, Pro, Max and Ultra users.

### Commercial agreements
Your existing commercial agreement covers Claude Code by default. That holds for direct API use (1P) and for access through Amazon Bedrock or Google Cloud's Agent Platform (3P), unless both parties agreed otherwise.

### Offering Claude Code in your product
Preinstalling or running Claude Code inside your product, such as a hosted sandbox or agent platform, means accepting Anthropic's terms and two conditions:
1. **Don't modify the binary.** Ship it as published, and keep every built-in auth method, including Claude account login and the user's own API key.
2. **Don't resell or intermediate usage.** Each end user signs in with their own API key, subscription or 3P provider credential (Bedrock, Agent Platform, Foundry), and is billed directly.

**Name and logo:** you may say in plain text that your product includes or runs Claude Code. You may not put the Claude Code or Anthropic name or logo into your own product, feature, company name or logo, or suggest endorsement or partnership. Any other use falls under the Trademark Guidelines and needs written permission.

### Healthcare (BAA)
A signed BAA extends to Claude Code in two setups:
- **HIPAA configuration:** CLI or the Desktop Code tab on Enterprise, with HIPAA enabled and the config applied to Claude Code (local mode) and Cowork (local mode).
- **ZDR:** Claude Code with ZDR enabled for that org (not every org can get it).

Under the HIPAA configuration these are **not** covered: cloud sessions, Remote Control, Claude Code in the mobile app, and traffic routed through a third-party cloud or gateway.

### Usage policy
Use falls under the Anthropic Usage Policy. Advertised Pro/Max/Ultra limits assume ordinary individual use of Claude Code and the Agent SDK.

### Authentication and credentials
- **OAuth** is only for subscribers (Free through Enterprise), for ordinary use of Claude Code and Anthropic's own apps.
- **API keys** (Console or a cloud provider) are for developers building products, including Agent SDK products.
- Third parties may not offer Claude.ai login in their apps, route requests through consumer-plan credentials for their users, or collect, store or proxy Claude.ai credentials or session tokens. Sign-in must go through Anthropic's own flow.
- **Still allowed:** provisioning your own API keys (dev env, secrets manager, machine image) for your own authorized users, as long as usage bills to the key owner and isn't resold. An end user can also sign in to an unmodified hosted Claude Code with their own subscription.
- Anthropic may enforce these rules without notice.

### Security and trust
Trust info lives in Anthropic's Trust Center. Vulnerability reports go through **HackerOne**.

> ⚠️ **Source flags:** Some link text is missing in the captured page (for example the Trust Center reference and the "please contact…" sentence end abruptly). The two healthcare paths also overlap with the ZDR page, which describes HIPAA for the CLI and Code tab in the same way. They are consistent with each other.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Commercial Terms | Terms for Team, Enterprise, API | The grown-up business rulebook |
| 2 | Consumer Terms | Terms for Free/Pro/Max/Ultra | The rulebook for individuals |
| 3 | 1P access | Using the Claude API directly | Buying straight from the farm |
| 4 | 3P access | Through Bedrock or Agent Platform | Buying at the supermarket |
| 5 | Existing agreement applies | Your contract covers Claude Code by default | Your old ticket works on the new ride |
| 6 | Embedding Claude Code | Preinstalling or running it in your product | Putting Claude's toy in your toy box |
| 7 | Unmodified binary | Ship as published, no changes | Don't repaint the borrowed bike |
| 8 | Keep auth methods | Can't remove or restrict built-in logins | Leave all the doors working |
| 9 | No intermediation | Can't pay for or resell users' usage | Each kid buys their own candy |
| 10 | End-user credentials | Each user's own key, plan or 3P credential | Everyone uses their own library card |
| 11 | Direct billing | Usage billed to the end user's agreement | Bill goes to whoever ate |
| 12 | Plain-text attribution | You may say your product runs Claude Code | You can say "my friend helped" |
| 13 | Name/logo restriction | No Anthropic marks in your branding | Can't wear their team badge as yours |
| 14 | Trademark Guidelines | Govern other name/logo uses; need permission | Ask before using someone's picture |
| 15 | BAA | Healthcare data agreement | A pinky-promise for health secrets |
| 16 | HIPAA configuration | Local-mode setup covered by the BAA | The safe-mode path |
| 17 | ZDR path | BAA coverage through zero retention | The shredder path |
| 18 | HIPAA exclusions | Cloud sessions, Remote Control, mobile, 3P/gateway routing | Rides not on the ticket |
| 19 | Usage Policy | Anthropic's acceptable-use rules | Playground rules |
| 20 | Ordinary individual use | What plan limits assume | One kid, one swing |
| 21 | OAuth | Subscriber login for Anthropic's own apps | Your house key |
| 22 | API key auth | For developers building products | A work badge |
| 23 | No third-party Claude.ai login | Apps may not offer Claude.ai sign-in | Strangers can't hand out your house key |
| 24 | No credential collection | Can't store or proxy Claude.ai tokens | Never hold someone's password |
| 25 | Own key provisioning | Allowed for your own authorized users | You can lend your key to your family |
| 26 | Enforcement without notice | Anthropic may act right away | The referee can blow the whistle any time |
| 27 | HackerOne | Channel for security vulnerability reports | The tip line for finding holes |
| 28 | Trust Center | Anthropic's security and compliance info hub | The safety notice board |

## Frameworks and mental models

**1. Which terms apply?**

| Plan | Terms |
|---|---|
| Free / Pro / Max / Ultra | Consumer |
| Team / Enterprise / API | Commercial |

**2. Embedding test**
```
Binary unchanged? ── no ──> ❌
       │ yes
All auth methods intact? ── no ──> ❌
       │ yes
Each user brings own credential & is billed directly? ── no ──> ❌
       │ yes
Branding only in plain-text attribution? ── no ──> ❌ (needs permission)
       │ yes
✅ Allowed (with agreement to terms)
```

**3. Auth method by purpose**

| Who | Method |
|---|---|
| Subscriber using Claude Code / Anthropic apps | OAuth |
| Developer building a product / Agent SDK | API key (Console or cloud) |
| Org provisioning keys for own staff | API key, billed to owner |

**4. BAA coverage map**

| Covered | Not covered (HIPAA config) |
|---|---|
| CLI, Desktop Code tab (local mode) | Cloud sessions |
| ZDR-enabled orgs | Remote Control, mobile app, 3P/gateway routing |

**5. Allowed vs forbidden credential handling**
- ✅ Key in a secrets manager or machine image for your own users
- ✅ End user signs in to hosted, unmodified Claude Code with their own plan
- ❌ Offering "Log in with Claude.ai" in your app
- ❌ Pooling consumer-plan credentials for your users
- ❌ Storing users' Claude.ai session tokens

## Short quotes
1. "The Claude Code binary must not be modified." — *Can customers offer Claude Code in their products?*
2. "Customers may not pay for, resell, or intermediate Claude usage on their end users' behalf." — *Can customers offer Claude Code…*
3. "sign-in to a Claude account must complete through Anthropic's own flow." — *Authentication and credential use*
4. "Anthropic manages our security program through HackerOne." — *Security vulnerability reporting*

## Q&A
1. **Which terms apply to a Max subscriber?** The Consumer Terms of Service.
2. **Which terms apply to an API user?** The Commercial Terms of Service.
3. **Does a Bedrock contract cover Claude Code?** Yes. Your existing commercial agreement applies unless agreed otherwise.
4. **Can you patch the Claude Code binary before bundling it?** No. It must run as published.
5. **Can your platform pay for users' Claude usage?** No. Each user authenticates and is billed directly.
6. **Can you call your product "Claude Code Studio"?** No. The names can't be part of your product name.
7. **What can you say instead?** In plain text, that your product includes or runs Claude Code.
8. **What are the two BAA paths?** The HIPAA configuration, or ZDR.
9. **Is Remote Control covered under the HIPAA configuration?** No.
10. **Who is OAuth meant for?** Subscription plan purchasers, for ordinary use.
11. **What should Agent SDK product builders use?** API key auth through the Console or a cloud provider.
12. **Can you put an API key in a machine image for your team?** Yes, if usage bills to the owner and isn't resold.
13. **What do advertised plan limits assume?** Ordinary individual use.
14. **Where do you report a security vulnerability?** HackerOne.

## Flashcards

| Front | Back |
|---|---|
| Consumer Terms plans | Free, Pro, Max, Ultra |
| Commercial Terms plans | Team, Enterprise, API |
| 1P vs 3P | Direct API vs Bedrock/Agent Platform |
| Embedding rule #1 | Unmodified binary, all auth intact |
| Embedding rule #2 | No paying for, reselling or intermediating usage |
| Allowed branding | Plain-text "includes/runs Claude Code" |
| Other name/logo use | Trademark Guidelines + written permission |
| BAA path A | HIPAA configuration (local mode) |
| BAA path B | Zero Data Retention |
| Not covered under HIPAA config | Cloud sessions, Remote Control, mobile, 3P/gateway |
| Usage rules | Anthropic Usage Policy |
| OAuth is for | Subscribers' ordinary use |
| API keys are for | Product builders, Agent SDK |
| Forbidden | Offering Claude.ai login in third-party apps |
| Forbidden | Collecting Claude.ai tokens |
| Allowed | Own keys in secrets manager for own users |
| Enforcement | May happen without prior notice |
| Vuln reporting | HackerOne |
